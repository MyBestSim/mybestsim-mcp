# MyBestSim MCP server: tool reference

Reference for the seven tools of the hosted server at `https://mcp.mybestsim.com/mcp` (server version 1.5.1). Descriptions, inputs and output fields are copied from the server's own `tools/list` answer.

## Common behaviour

- **Classification**: all seven tools are Read. Each one is annotated `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`.
- **Sensitive actions**: none. No tool makes a purchase, sends a message or performs an irreversible action.
- **Permissions**: no permission, scope or account access is requested. No authentication.
- **Side effects**: none on user data or accounts. Each call updates a rate-limit counter and adds one line to the usage log described in the [privacy policy](https://mybestsim.com/en/privacy-policy/?utm_source=github&utm_medium=mcp-directory&utm_campaign=mybestsim-mcp#mybestsim-app-chatgpt-claude).
- **Status handling**: every call is synchronous and returns a final result. There is no pending, booked or cancelled state. Calls can be retried safely.
- **Transport**: Streamable HTTP, JSON-RPC 2.0 over POST, stateless (no session, no GET stream). Supported protocol versions: 2025-11-25, 2025-06-18, 2025-03-26, 2024-11-05.

## Errors

- **Tool errors** return a result with `isError: true` and a plain text message: unknown destination, missing or out-of-range argument, unknown provider or plan. If the catalogue cannot be read: "The eSIM catalogue is temporarily unavailable. Please try again in a moment."
- **Protocol errors**: JSON-RPC `-32700` (parse error), `-32600` (invalid request, more than 10 messages in a batch, HTTP 413 above 64 KB), `-32601` (method not found), `-32602` (unknown tool), `-32000` with HTTP 429 and a `Retry-After` header (rate limit), HTTP 405 for GET.

## Rate limits

Limits apply per calling address. A request above the limit gets HTTP 429 with a `Retry-After` header; other addresses are not affected. If automated tests reach them, open an issue in this repository.

## Tools

### `search_esim_plans`

**Compare travel eSIM plans**. Read. Sensitive: no. Side effects: none.

Searches the prepaid travel eSIM plans compared by MyBestSim for one country or region. Used when a traveller needs mobile data for a destination, e.g. "eSIM for Japan", "10 GB for two weeks in Europe", "unlimited data in the USA". Returns up to 10 plans, at most 2 per provider: data allowance, validity, price, 5G/hotspot/calls/SMS, and a link to the MyBestSim comparison page of the destination, opening on the plan. Selection and order depend only on the criteria of the request and on price, with the same rules for every provider. Without a trip length, 7 days are assumed; without a data need, standard use (0.7 GB/day) is assumed. Both are reported in "assumptions". Covers prepaid travel eSIMs, not home mobile contracts, physical SIM cards or roaming passes.

Inputs:

- `destination` (string, required): Destination: a country in English or another common language ("Japan", "Japon"), an ISO 3166-1 alpha-2 code ("JP"), a well-known city ("Tokyo"), or one of the regions Europe, Asia, Africa, North America, South America, World, Balkans.
- `language` (string: fr, en, de, es, it, nl, pt, ja, ko, sv, no, nn, da, fi, pl, cs, sk, sl, hu, ro, hr, bg, ru, uk, tr, optional): Language of the linked pages and of the destination names (ISO 639-1). English is used when a page does not exist in that language. Default "en".
- `currency` (string: USD, EUR, GBP, CAD, AUD, JPY, CNY, KRW, INR, THB, IDR, MYR, SGD, PHP, VND, PKR, BDT, LKR, AED, SAR, ILS, TRY, ZAR, KES, NGN, EGP, MAD, BRL, MXN, COP, CLP, PEN, NZD, CHF, SEK, NOK, DKK, PLN, CZK, HUF, RON, BGN, RUB, optional): Currency of the prices (ISO 4217, e.g. "EUR", "GBP", "USD"). Default: the currency of the MyBestSim page in the given language (EUR for fr, de, es, it, nl, pt…; USD for en).
- `dataGb` (number, optional): Minimum data for the trip, in GB. Unlimited plans qualify unless their known fair-use limit is below this amount.
- `dataNeed` (string: light, standard, heavy, optional): Data use without a figure: light = 0.3 GB/day, standard = 0.7 GB/day, heavy = 1.5 GB/day, multiplied by durationDays. Ignored when dataGb is set. Default standard.
- `durationDays` (integer, optional): Trip length in days. Plans valid for fewer days are excluded. Default 7.
- `unlimited` (boolean, optional): true = unlimited plans only; false = fixed-data plans only; omitted = both.
- `maxPriceUsd` (number, optional): Maximum total price in USD.
- `features` (array of: fiveG, hotspot, calls, sms, optional): Features that every returned plan includes.
- `sort` (string: value, cheapest, data, days, optional): value (default) = lowest price among the plans that cover the data need and the trip length; with unlimited=true and no figure, lowest price per GB of fair use; cheapest = lowest total price; data = most data; days = longest validity. The data need and the trip length filter every sort.
- `limit` (integer, optional): Number of plans to return (default 5).

Output fields (`structuredContent`): `destination`, `language`, `comparisonUrl`, `currency`, `currencySymbol`, `sort`, `minDataGb`, `minDurationDays`, `assumptions`, `matched`, `totalPlans`, `plans`.

### `plan_trip_esim`

**Plan eSIMs for a multi-country trip**. Read. Sensitive: no. Side effects: none.

Compares the ways to cover one trip through several countries or regions with prepaid travel eSIMs, e.g. "Japan then China", "two weeks in France, Italy and Spain". Returns, with the total price of each: one plan for every stage when one exists, one plan per stage, and combinations of the two; then a recommendation with its reason. Coverage is checked country by country in the MyBestSim catalogue. A plan is returned for a stage only if it covers the whole stage and its data need. The recommendation is the lowest total price, or an option with fewer eSIMs when it costs less than $2 more per eSIM avoided. A region stage (Europe, Asia…) matches only the plans recorded for that region; countries given as separate stages are checked one by one. Each plan links to a MyBestSim comparison page that opens on it. Without a trip length, 7 days are assumed; without a data need, standard use (0.7 GB/day) is assumed. Both are reported in "assumptions".

Inputs:

- `itinerary` (array of {destination, durationDays}, required): Stages of the trip in travel order (1 to 8). A stage is a country, a well-known city or a region (Europe, Asia…).
- `totalDurationDays` (integer, optional): Length of the whole trip in days, for stages without their own durationDays.
- `dataGb` (number, optional): Data for the whole trip in GB, spread over the stages by days. Unlimited plans qualify unless their known fair-use limit is below this amount.
- `dataNeed` (string: light, standard, heavy, optional): Data use without a figure: light = 0.3 GB/day, standard = 0.7 GB/day, heavy = 1.5 GB/day. Ignored when dataGb is set. Default standard.
- `unlimited` (boolean, optional): true = unlimited plans only; false = fixed-data plans only; omitted = both.
- `features` (array of: fiveG, hotspot, calls, sms, optional): Features that every returned plan includes.
- `language` (string: fr, en, de, es, it, nl, pt, ja, ko, sv, no, nn, da, fi, pl, cs, sk, sl, hu, ro, hr, bg, ru, uk, tr, optional): Language of the linked pages and of the destination names (ISO 639-1). English is used when a page does not exist in that language. Default "en".
- `currency` (string: USD, EUR, GBP, CAD, AUD, JPY, CNY, KRW, INR, THB, IDR, MYR, SGD, PHP, VND, PKR, BDT, LKR, AED, SAR, ILS, TRY, ZAR, KES, NGN, EGP, MAD, BRL, MXN, COP, CLP, PEN, NZD, CHF, SEK, NOK, DKK, PLN, CZK, HUF, RON, BGN, RUB, optional): Currency of the prices (ISO 4217, e.g. "EUR", "GBP", "USD"). Default: the currency of the MyBestSim page in the given language (EUR for fr, de, es, it, nl, pt…; USD for en).

Output fields (`structuredContent`): `kind`, `language`, `currency`, `currencySymbol`, `totalDays`, `dataGb`, `assumptions`, `stages`, `singlePlan`, `singlePlanAlternatives`, `plansCoveringAllStages`, `perStage`, `optionsByEsimCount`, `combination`, `recommendation`.

### `get_destination_overview`

**Travel eSIM prices for a destination**. Read. Sensitive: no. Side effects: none.

Gives price statistics for prepaid travel eSIMs in one country or region. Used for questions about what a travel eSIM costs there, the average or typical price, or how much choice exists. Returns the number of plans and providers compared, the median, lowest and highest price of six standard packages (1 GB/7 days; 5, 10 and 20 GB/30 days; unlimited 7 and 30 days), the median price per GB, the cheapest plan, the lowest price per GB, the cheapest unlimited plan, the available validities, and a link to the MyBestSim comparison page.

Inputs:

- `destination` (string, required): Destination: a country in English or another common language ("Japan", "Japon"), an ISO 3166-1 alpha-2 code ("JP"), a well-known city ("Tokyo"), or one of the regions Europe, Asia, Africa, North America, South America, World, Balkans.
- `language` (string: fr, en, de, es, it, nl, pt, ja, ko, sv, no, nn, da, fi, pl, cs, sk, sl, hu, ro, hr, bg, ru, uk, tr, optional): Language of the linked pages and of the destination names (ISO 639-1). English is used when a page does not exist in that language. Default "en".
- `currency` (string: USD, EUR, GBP, CAD, AUD, JPY, CNY, KRW, INR, THB, IDR, MYR, SGD, PHP, VND, PKR, BDT, LKR, AED, SAR, ILS, TRY, ZAR, KES, NGN, EGP, MAD, BRL, MXN, COP, CLP, PEN, NZD, CHF, SEK, NOK, DKK, PLN, CZK, HUF, RON, BGN, RUB, optional): Currency of the prices (ISO 4217, e.g. "EUR", "GBP", "USD"). Default: the currency of the MyBestSim page in the given language (EUR for fr, de, es, it, nl, pt…; USD for en).

Output fields (`structuredContent`): `destination`, `language`, `comparisonUrl`, `currency`, `currencySymbol`, `planCount`, `providerCount`, `typicalPrices`, `cheapest`, `bestPricePerGb`, `cheapestUnlimited`, `durationsDays`.

### `get_esim_plan`

**Travel eSIM plan detail**. Read. Sensitive: no. Side effects: none.

Gives the details of one prepaid travel eSIM plan compared by MyBestSim for a destination. Used for a question about a plan from an earlier result. Returns its coverage (number of countries, region), features, data allowance, validity, price, and a link to the MyBestSim comparison page of the destination, opening on the plan.

Inputs:

- `planId` (string, required): planId of the plan, as given in an earlier result for this destination.
- `destination` (string, required): Destination for which the planId was returned: country, ISO 3166-1 alpha-2 code, well-known city or region.
- `language` (string: fr, en, de, es, it, nl, pt, ja, ko, sv, no, nn, da, fi, pl, cs, sk, sl, hu, ro, hr, bg, ru, uk, tr, optional): Language of the linked pages and of the destination names (ISO 639-1). English is used when a page does not exist in that language. Default "en".
- `currency` (string: USD, EUR, GBP, CAD, AUD, JPY, CNY, KRW, INR, THB, IDR, MYR, SGD, PHP, VND, PKR, BDT, LKR, AED, SAR, ILS, TRY, ZAR, KES, NGN, EGP, MAD, BRL, MXN, COP, CLP, PEN, NZD, CHF, SEK, NOK, DKK, PLN, CZK, HUF, RON, BGN, RUB, optional): Currency of the prices (ISO 4217, e.g. "EUR", "GBP", "USD"). Default: the currency of the MyBestSim page in the given language (EUR for fr, de, es, it, nl, pt…; USD for en).

Output fields (`structuredContent`): `destination`, `language`, `comparisonUrl`, `currency`, `currencySymbol`, `plan`.

### `get_esim_provider`

**eSIM provider profile**. Read. Sensitive: no. Side effects: none.

Gives the MyBestSim profile of one eSIM provider, for a question about the provider itself: its reliability, what users say, its network speed, its support or its installation. Returns company facts, plan features, App Store and Google Play ratings, a few public reviews in their original wording (author names left out), and the results of the MyBestSim hands-on test when one has been validated: installation, network speed measurements, support response times and reliability, with the score of each criterion. For a provider not tested yet, test.tested is false. The full test detail is served to the AI platforms the server recognizes; other clients receive a summary: whether the provider was tested, its overall score and the test dates (test.detail). Contains no prices and no ranking.

Inputs:

- `providerSlug` (string, required): Provider identifier (providerSlug of a plan) or provider name, e.g. "Airalo".
- `language` (string: fr, en, de, es, it, nl, pt, ja, ko, sv, no, nn, da, fi, pl, cs, sk, sl, hu, ro, hr, bg, ru, uk, tr, optional): Language of the review page link (ISO 639-1). English is used when the page does not exist in that language. Default "en".

Output fields (`structuredContent`): `provider`, `language`, `reviewPageUrl`, `company`, `service`, `ratings`, `reviewExtracts`, `reviewExtractsCollectedOn`, `test`.

### `estimate_data_usage`

**Estimate travel data use**. Read. Sensitive: no. Side effects: none.

Estimates how much mobile data a trip needs from the traveller's daily habits, with the figures and rounding of the MyBestSim data calculator. Used for questions like "how many GB do I need for two weeks in Japan?" or "is 5 GB enough for 10 days?". Takes the trip length and either a usage profile (light, standard, heavy) or hours per day of each activity, photos sent and minutes of video sent; an activity given replaces the profile's. Returns GB per day, the total for the trip with a safety margin, rounded up to 0.5 GB, the smallest common plan size that covers it, the breakdown by activity, the assumptions used, and a link to the MyBestSim data calculator. nextSteps gives the dataGb and durationDays of the plan search, and the dataGb and totalDurationDays of the trip planner, ready to pass on. Only usage figures are taken; nothing about the person is stored.

Inputs:

- `durationDays` (integer, optional): Trip length in days. Default 7.
- `profile` (string: light, standard, heavy, optional): Typical day when the hours are not known: light = 0.3 GB/day before the margin, standard = 0.7 GB/day before the margin, heavy = 1.5 GB/day before the margin, the data needs the plan search assumes. Default standard when no activity is given.
- `webHours` (number, optional): Hours per day of web browsing (reading, shopping, search): 60 MB per hour.
- `mapsHours` (number, optional): Hours per day of maps and GPS navigation: 70 MB per hour.
- `socialHours` (number, optional): Hours per day on social networks (Instagram, TikTok…): 150 MB per hour.
- `videoHours` (number, optional): Hours per day of video streaming; the rate depends on videoQuality.
- `videoCallHours` (number, optional): Hours per day of video calls (WhatsApp, Meet, FaceTime, work meetings): 600 MB per hour.
- `musicHours` (number, optional): Hours per day of music streaming: 50 MB per hour.
- `messagingHours` (number, optional): Hours per day of emails and messaging: 5 MB per hour.
- `gamingHours` (number, optional): Hours per day of mobile or casual online gaming: 40 MB per hour.
- `laptopHotspotHours` (number, optional): Hours per day a laptop browses through the phone's hotspot: counted as web browsing (60 MB per hour), a minimum; its video calls go in videoCallHours.
- `remoteWorkHours` (number, optional): Hours per day of remote work on a laptop (documents, email, web apps), without video meetings: counted as web browsing (60 MB per hour), a minimum; meetings go in videoCallHours.
- `photosPerDay` (integer, optional): Photos sent or backed up per day: 3 MB per photo.
- `videoUploadMinutes` (number, optional): Minutes of video sent or posted per day: 20 MB per minute.
- `videoQuality` (string: sd, hd, optional): Quality of the streamed video: sd (700 MB per hour) or hd (1,500 MB per hour). Default hd.
- `margin` (string: none, light, comfort, large, optional): Safety margin added to the total: none = +0%, light = +15%, comfort = +25%, large = +30%. Default light.
- `language` (string: fr, en, de, es, it, nl, pt, ja, ko, sv, no, nn, da, fi, pl, cs, sk, sl, hu, ro, hr, bg, ru, uk, tr, optional): Language of the calculator page link (ISO 639-1). English is used when the page does not exist in that language. Default "en".

Output fields (`structuredContent`): `durationDays`, `profile`, `margin`, `dailyGbBeforeMargin`, `perDayGb`, `totalGb`, `suggestedPlan`, `breakdown`, `assumptions`, `warnings`, `calculatorUrl`, `language`, `nextSteps`.

### `check_phone_esim_compatibility`

**Phone eSIM compatibility**. Read. Sensitive: no. Side effects: none.

Checks whether a phone model supports eSIM, in the MyBestSim list of phones checked for eSIM support. Used for questions like "does the iPhone 15 support eSIM?" or "can I use an eSIM on a Galaxy S24?". Returns a verdict code, the matching phones with their eSIM support, the support by market of purchase when it differs (e.g. models sold in mainland China), the source and date of each check, how to check on the phone itself (an EID is shown only when the phone has an eSIM), and a link to the MyBestSim list of eSIM-compatible phones. A verdict is given only for a listed model with exactly that name or model number. Otherwise the verdict is not_found, and models whose name starts with the given name are returned apart in similarModels, each with its own support. The list covers the models checked so far: a phone missing from it (verdict not_found) is not reported as incompatible.

Inputs:

- `phone` (string, required): Phone model, with or without the brand, or its model number, e.g. "iPhone 15 Pro", "Galaxy S24 Ultra", "Pixel 8", "SM-S928B".
- `language` (string: fr, en, de, es, it, nl, pt, ja, ko, sv, no, nn, da, fi, pl, cs, sk, sl, hu, ro, hr, bg, ru, uk, tr, optional): Language of the linked page (ISO 639-1). English is used when the page does not exist in that language. Default "en".

Output fields (`structuredContent`): `query`, `language`, `verdict`, `matchType`, `devices`, `similarModels`, `selfCheck`, `listPageUrl`.
