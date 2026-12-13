# Building ValueFinder: Using the On-Device iOS AI Model

ValueFinder is a `.NET MAUI` iOS app (`com.logicloop18.valuefinder`) for cataloging and pricing collectibles—such as Snowbabies, Department 56 village pieces, and coins or coin albums—straight from photos. You snap items one after another (or pair a box photo with an item photo, or capture up to six pages of a coin folder). Each item queues immediately in the background, gets identified, and is matched against live marketplace listings without needing any cloud AI API or marketplace API keys.

I started building ValueFinder with **Cursor**—standing up the MAUI queue, the Swift/C# bridge to Apple Intelligence, and hidden `WKWebView` marketplace pricing—and later evolved it with **Grok Build** to handle real-world edge cases like multi-page coin folders, printed box numbers, and fact-checked collector notes.

Along the way, the project's most interesting architectural choice wasn't how AI helped write the code—it was **using the on-device iOS model exposed by Apple Intelligence (`SystemLanguageModel.default`)** instead of shipping photos to a massive hosted cloud API, and discovering what deterministic code and instructions you have to build around a small local system model to make it reliable.

---

## Architecture: C# Orchestrates the Model and Its Tools

A common mental model for AI apps is handing the model a prompt and letting it decide which tools to call in an open-ended loop. ValueFinder does the opposite. Because we are calling the small on-device system model that iOS exposes—with a tight context and latency budget—**deterministic C# code (`ValuationWorker`) owns the pipeline** and wraps Apple's `FoundationModels` (`SystemLanguageModel.default`) inside pre-processing tools, structured schemas, configurable instructions, and post-processing guardrails.

```mermaid
flowchart TD
    UI["ValueFinder UI (.NET MAUI)<br/>CapturePage · CollectionDetail · ItemDetail"] -->|"Enqueue photo(s) + Collection Hint"| Worker["ValuationWorker (C# Background Queue)"]

    subgraph PreTools["1. Pre-Model Deterministic Tools"]
        OCR["Apple Vision OCR<br/>(VNRecognizeTextRequest)"]
    end

    Worker -->|"Read text from box / item / pages"| OCR
    OCR -->|"Extracted text + image paths"| Guide["Instruction & Prompt Builder<br/>CollectionGuide + ItemIntelligence.swift"]
    Worker -->|"Collection hint + layout rules"| Guide

    subgraph OnDevice["2. Exposed iOS Model (Apple Intelligence / FoundationModels)"]
        Model["SystemLanguageModel.default<br/>• vf_identify_json → ItemIdentityPlan<br/>• vf_recommend_sources_json → SourcePlan<br/>• vf_coin_note_json → CoinNotePlan"]
    end

    Guide -->|"P/Invoke (@_cdecl) + @Generable schema"| Model

    subgraph PostTools["3. Post-Model Guardrails & Pricing Tools"]
        Refine["Identity & Number Tools<br/>IdentityDraft · ItemMatch · CoinHints"]
        CoinCheck["Coin Fact-Checker & Note Validator<br/>CoinAdvice (Keys, Silver Era, $ / Year Guard)"]
        Scraper["Hidden WKWebView Scraper<br/>SourcePlanner + WebPageReader + price-reader.js"]
        Pricing["Exact Matcher & Stats<br/>ItemMatch + PriceSummary (Tukey's Fence)"]
    end

    Model -->|"Typed JSON"| Refine
    Refine -->|"If coin collection"| CoinCheck
    CoinCheck -->|"Verified CoinFacts → 2nd model pass"| Model
    CoinCheck -->|"Validated collector note"| Store["CollectionStore (JSON + Images)"]
    Refine --> Scraper
    Scraper -->|"Live comps (eBay, Mercari sold, Etsy, etc.)"| Pricing
    Pricing -->|"Median, Low–High Range, Comps"| Store
    Store -->|"Updated event"| UI
```

---

## 1. Using the On-Device iOS Model

### How ValueFinder Calls Apple Intelligence

ValueFinder does not bundle or ship its own model weights. Instead, it calls the system model exposed by iOS through Apple's `FoundationModels` framework (`SystemLanguageModel.default`).

Because ValueFinder is written in C# with .NET MAUI while `FoundationModels` is Swift-only, [`ValueFinder.csproj`](https://github.com/bradyguyc/ValueFinder/blob/master/ValueFinder.csproj) compiles [`Platforms/iOS/Native/ItemIntelligence.swift`](https://github.com/bradyguyc/ValueFinder/blob/master/Platforms/iOS/Native/ItemIntelligence.swift) into a static library (`libItemIntelligence.a`) during the iOS build and links `FoundationModels`:

```xml
<Exec Command="env DEVELOPER_DIR=&quot;$(_VfDeveloperDir)&quot; xcrun --sdk $(_VfSdk) swiftc -target $(_VfTarget) -emit-library -static -module-name ItemIntelligence -O -o &quot;$(_VfLib)&quot; &quot;$(MSBuildProjectDirectory)/Platforms/iOS/Native/ItemIntelligence.swift&quot;" />
```

On the C# side, [`Services/ItemIdentifier.cs`](https://github.com/bradyguyc/ValueFinder/blob/master/Services/ItemIdentifier.cs) and [`Services/SourcePlanner.cs`](https://github.com/bradyguyc/ValueFinder/blob/master/Services/SourcePlanner.cs) call three C-ABI (`@_cdecl`) entry points via P/Invoke (`[DllImport("__Internal")]`) and free returned strings with `vf_free`:

1. `vf_identify_json` — Multimodal identification from attached photos + Vision OCR text.
2. `vf_recommend_sources_json` — First-time marketplace selection for a collection.
3. `vf_coin_note_json` — A second pass that turns verified coin facts into a short collector note.

Inside Swift, each call checks `SystemLanguageModel.default.isAvailable` (handling `.deviceNotEligible`, `.appleIntelligenceNotEnabled`, and `.modelNotReady`), opens a `LanguageModelSession`, and awaits `session.respond(...)` across a `DispatchSemaphore` bridge back to C#.

### Practical Implications of Relying on the System Model

- **Graceful fallback is mandatory:** Apple Intelligence does not run in the iOS Simulator and may be unavailable or turned off on a user's phone. Every model call in ValueFinder has an immediate deterministic fallback (`IdentityDraft.FromOcr`, `PriceSources.DefaultsFor`, `CoinAdvice.Fallback`) so photos are still saved, OCR'd, and searchable.
- **Multimodal input needs a hard cap:** `ItemPhotos.imageURLs` attaches the box photo first (when **Box + item** is enabled), followed by item or album pages, capped at 6 images (`Array(urls.prefix(6))` matching `CollectionGuide.MaxAlbumPages = 6`). If multimodal `respond` fails, `identifyOnDevice` automatically falls back to `identifyFromText` using the Vision OCR text alone.
- **Zero model weight bloat, no API keys, and photos stay on the phone:** The app stays lightweight because iOS provides the model, and no user photos or inventory leave the device—the only network traffic happens when `WebPageReader` loads public marketplace search pages in an invisible `WKWebView`.
- **Background survival matters on mobile:** `ValuationWorker` acquires an iOS background task lease (`BackgroundLease.Acquire()`, backed by `BeginBackgroundTask`) so queued identification and pricing finish if the user switches apps mid-batch.

---

## 2. Deterministic Tools Around the Model

Instead of asking the model to do everything from raw pixels in one shot, ValueFinder surrounds `SystemLanguageModel.default` with deterministic C# and platform tools:

| Responsibility | On-Device iOS Model (`ItemIntelligence.swift`) | Deterministic C# / Native Code |
| :--- | :--- | :--- |
| **Reading printed text** | Reads stylized, gold, or embossed print directly from attached images | `ApplePhotoReader` (`VNRecognizeTextRequest` Accurate OCR) extracts crisp text before the model runs |
| **Naming & item numbers** | Produces `title`, `maker`, `year`, `edition`, `searchQuery`, `notes` | `IdentityDraft.PieceTitle` strips generic brand words; `ItemMatch.PrintedNumber` / `PrintedYear` extract box codes (`7905-0`, `56.69706`), ignore store price stickers, and fix `#` misread as `8` |
| **Coin albums & key dates** | Identifies series/denomination across up to 6 pages; writes natural-language collector note | `CoinHints` catches Whitman catalog numbers (`No. 9031`); `CoinAdvice` checks OCR dates against a fixed 13-entry key-date list and rejects any model note containing `$`, `"melt"`, or unlisted years |
| **Choosing price sites** | Recommends `primary`, `alsoRead`, and `links` from `PriceSources.All` | `PriceSources.FromRecommendation` strips hallucinated IDs, guarantees `CanRead` sites for `primary`, and falls back to `DefaultsFor` if invalid |
| **Fetching & summarizing prices** | Generates the initial `searchQuery` | `WebPageReader` + `price-reader.js` scrapes live pages in an off-screen `WKWebView`; `ItemMatch` filters to exact matches; `PriceSummary` removes outliers via Tukey's fence (`Q3 + 1.5 * IQR`) and computes median & range |

### Case Study: Two-Pass Guardrails for Coins (`CoinAdvice`)

Coins are where a small local model can easily get you into trouble—hallucinating a rare mint mark, inventing a melt value, or naming an entire Whitman folder after a single coin slot's date.

ValueFinder splits the job:

1. **Pass 1 (`vf_identify_json`):** Vision OCR + the model read the album pages. Next, `CoinHints.Apply` checks if a Whitman catalog number (`No. 9031`) appears anywhere in the text—if so, it forces the search query to `Whitman 9031 <denomination> folder` rather than pricing a single coin.
2. **Fact Extraction (`CoinAdvice.Read`):** Deterministic C# extracts `VisibleDates`, matches them against the fixed `Keys` table (e.g., `1909-S` Lincoln cent, `1916-D` Mercury dime, `1932-D`/`1932-S` Washington quarter), checks whether dates fall in the silver era (`<= 1964`), and produces a fixed `Recommendation` (`CoinFacts`).
3. **Pass 2 (`vf_coin_note_json`):** Only those verified `CoinFacts` are sent to the model to write a readable 2–4 sentence note.
4. **Validation (`CoinAdvice.Compose`):** Before saving `ValuedItem.Advice`, C# inspects the model's text:
   - Rejects it if it contains `$`, `"melt"`, or exceeds 800 characters.
   - Rejects it if any detected key-date year/mint is missing.
   - Rejects it if `YearInNote` finds *any* 4-digit year not present in `facts.Dates`.
   - Appends `"Do not clean the coins."` if omitted.
   - Falls back to `CoinAdvice.Fallback(facts)` whenever a check fails.

---

## 3. Configuring the Model with Instructions

ValueFinder changes the model's behavior across collections and capture modes without changing the underlying system model—by composing instructions in four layers:

### 1. Base / Role Instructions
Every `LanguageModelSession` opens with a plain, single-purpose role in `ItemIntelligence.swift`:
- Identification: `"You identify one collectible so it can be priced."`
- Site selection: `"You choose which websites to check when pricing a collection of \(collection)."`
- Coin notes: `"You write a short note about one coin or one coin album for a collector."`

### 2. Collection-Specific Task Instructions (`CollectionGuide.ModelInstruction`)
[`Services/CollectionGuide.cs`](https://github.com/bradyguyc/ValueFinder/blob/master/Services/CollectionGuide.cs) passes domain rules tailored to each collection `Hint` (`"snowbaby"`, `"coin"`, `"department56"`, or `"collectible"`):

```swift
// Example injected for "snowbaby":
The item is a Department 56 Snowbabies figurine. The title is the piece name printed
on the box, such as A hug'll Make It Better. Do not use Snowbabies or Snowbabies
figurine as the title.
The maker is Department 56. Collectors search by item number, so put the Department 56
item number, such as 7905-0, in the edition and the search query when it is visible.
The year is the copyright year printed with that number.
Do not invent a name from the pose when the box text names the piece.
Do not invent a year or item number.
```

### 3. Photo-Layout & Tool-Input Instructions (`boxRules` and `pageRules`)
When the user turns on **Box + item** or photographs multi-page **Album pages**, `identifyOnDevice` dynamically appends instructions telling the model how to interpret the ordered image attachments and OCR text:

- **Box + item (`boxRules`):**
  > *"There are two photos of the same item. Photo 1 is the box it came in. Photo 2 is the item itself. Printed box text is the most reliable source for the exact name, series, item number, and year. Prefer it. Ignore store price stickers. Their numbers are store codes and prices, not the item number... Text read from gold or embossed print is often wrong, so read the item number and year from the box photo yourself."*
- **Multi-page album (`pageRules`):**
  > *"There are N photos of the same item, in order starting at photo 1. Each photo is another page. Read a catalog number and a series from a cover or a page header. A date in one slot is a coin in the album, not the name of the item."*

### 4. Structured Output Instructions (`@Generable` + `@Guide`)
Instead of parsing free-form prose, `ItemIntelligence.swift` uses FoundationModels `@Generable` structs (`ItemIdentityPlan`, `SourcePlan`, `CoinNotePlan`) where `@Guide` attributes constrain every field at generation time:

```swift
@Generable
private struct ItemIdentityPlan {
    @Guide(description: "The piece's own printed name, such as A hug'll Make It Better or Colonial Church. Not the brand, the collection, or the word figurine. Use an empty string if no name is visible.")
    var title: String

    @Guide(description: "Short marketplace search a collector would type. Include maker, name, and year when known. Do not include the words photo or image.")
    var searchQuery: String
    // ... maker, year, edition, notes
}
```

---

## 4. What I Learned Using a Small Local System Model

Building ValueFinder around `SystemLanguageModel.default` highlighted several practical differences compared to calling a massive hosted cloud model:

1. **Small models still fall back to generic labels without guardrails.**
   Even with explicit instructions, a small model will sometimes return `"Snowbabies figurine"` as the title. `IdentityDraft.PieceTitle` and `StripLeadingBrand` exist because stripping boilerplate deterministically—and recovering the printed piece name from OCR lines—turned unreliable titles into exact marketplace queries.
2. **Vision OCR + multimodal images cover each other's blind spots.**
   Apple's `VNRecognizeTextRequest` reads crisp box labels cleanly, while the model sees layout and embossed/gold box numbers that OCR garbles (such as OCR reading `#7945-6` as `87943-6`, which `ItemMatch.DashNumber` also handles). Passing **both** the photos and the labeled OCR text gives the small model far higher accuracy than images alone.
3. **Dense multi-item photos confuse small models ("slot date vs. folder").**
   In a Whitman coin folder with dozens of dated slots, the model easily latches onto one visible coin date (`1946-S`) instead of the album (`No. 9031`). Combining explicit `pageRules` instructions with `CoinHints.Apply` as a deterministic override solved what prompting alone couldn't guarantee 100% of the time.
4. **Separate fact-finding from prose generation.**
   Letting a small local model estimate coin values or recall rare key dates from memory invites plausible-sounding mistakes. Computing `CoinFacts` deterministically in C#, asking the model only to write the summary from those facts (`vf_coin_note_json`), and validating the returned text (`CoinAdvice.Compose`) gives you natural language *and* zero hallucinated numbers.
5. **You don't need a massive cloud model when the application does its share of the work.**
   When the app pairs the built-in iOS model with typed `@Generable` outputs, domain-specific instructions, OCR, regex/catalog extractors, and live WebView pricing, the local model only has to solve the fuzzy semantic parts—and the whole pipeline stays fast, private, and free to run.
