# ValueFinder Wiki

Welcome to the **ValueFinder** wiki!

ValueFinder is a `.NET MAUI` iOS app (`com.logicloop18.valuefinder`) for cataloging and pricing collectibles—such as Snowbabies, Department 56 village pieces, and coins or coin albums—directly from photos using the on-device iOS model exposed by Apple Intelligence (`FoundationModels`) and live marketplace reads without API keys.

## Featured Article

- **[Building ValueFinder: Using the On-Device iOS AI Model](https://github.com/bradyguyc/ValueFinder/wiki/Building-ValueFinder-Using-the-On-Device-iOS-Model)** — How ValueFinder calls `SystemLanguageModel.default` exposed by iOS, wraps it in deterministic C# tools and guardrails, configures behavior through layered instructions, and handles the real-world quirks of a small local system model.

## Key Code Locations

- [`Platforms/iOS/Native/ItemIntelligence.swift`](https://github.com/bradyguyc/ValueFinder/blob/master/Platforms/iOS/Native/ItemIntelligence.swift) — Swift `FoundationModels` integration (`@Generable` schemas, multimodal `Prompt` attachments, `@_cdecl` C-ABI exports)
- [`Services/ValuationWorker.cs`](https://github.com/bradyguyc/ValueFinder/blob/master/Services/ValuationWorker.cs) — Background queue orchestrating OCR, identification, coin advice, site selection, and pricing
- [`Services/CollectionGuide.cs`](https://github.com/bradyguyc/ValueFinder/blob/master/Services/CollectionGuide.cs) — Per-collection model instructions and capture guidance
- [`Services/ItemMatch.cs`](https://github.com/bradyguyc/ValueFinder/blob/master/Services/ItemMatch.cs) — Exact-item matching, printed box-number/year extraction, and store-sticker filtering
- [`Services/CoinAdvice.cs`](https://github.com/bradyguyc/ValueFinder/blob/master/Services/CoinAdvice.cs) & [`Services/CoinHints.cs`](https://github.com/bradyguyc/ValueFinder/blob/master/Services/CoinHints.cs) — Whitman album handling, key-date lookup, and collector-note guardrails
- [`Services/WebPageReader.cs`](https://github.com/bradyguyc/ValueFinder/blob/master/Services/WebPageReader.cs) & [`Resources/Raw/price-reader.js`](https://github.com/bradyguyc/ValueFinder/blob/master/Resources/Raw/price-reader.js) — Hidden `WKWebView` marketplace reader
- [`Services/PriceSummary.cs`](https://github.com/bradyguyc/ValueFinder/blob/master/Services/PriceSummary.cs) — Outlier filtering (Tukey's fence) and median/range calculation
