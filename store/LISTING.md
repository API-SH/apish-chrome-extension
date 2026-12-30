# Chrome Web Store listing: API.SH

Upload `api-sh-extension.zip` at https://chrome.google.com/webstore/devconsole → New item. Then fill in the tabs below.

## Store listing
- **Description:** (no site names: the Web Store rejects lists of brands as keyword spam, 28 Oct 2026)

  Turn the page you're on into clean JSON or CSV.

  API.SH gives you structured public data (profiles, posts, products, listings, reviews and search results) from hundreds of popular websites through one API key. Open the popup, pick an endpoint (on a supported site it picks the website for you), fill in a URL or username and click Get data.

  - Clean, consistent JSON with numbers parsed and full URLs
  - Copy the JSON, or download it as .json or .csv
  - The price of each call is shown before you run it; calls that fail on our side are free
  - Public data only: nothing behind a login

  You need an API.SH key. Get one free at https://api.sh, with free credits every month. The full list of supported websites is at https://api.sh/catalog.

  Docs: https://api.sh/docs · Status: https://status.api.sh · Support: support@api.sh
- **Category:** Developer Tools
- **Language:** English
- **Graphic assets:** store icon = the 128 px icon inside the zip, screenshots 1 to 3 (1280×800), small promo tile (440×280)
- **Official URL / homepage:** https://api.sh
- **Support URL:** https://api.sh/contact

## Privacy practices
- **Single purpose:** Fetch public web data from the API.SH API for the page or item the user chooses, and show it as JSON or CSV.
- **activeTab justification:** Reads the URL of the current tab when the user opens the popup, so the extension can suggest the matching platform and fill in the URL. It does not read page content.
- **storage justification:** Saves the user's API.SH key and last choices in Chrome storage (chrome.storage.sync, so they follow the user's own signed-in Chrome), and caches the public list of endpoints for an hour (chrome.storage.local).
- **Host permission (https://api.api.sh/*) justification:** The extension sends the user's requests to the API.SH API (and reads its public endpoint list and price list there) and nowhere else.
- **Remote code:** No, no remote code is used. The endpoint list is fetched as JSON data (names, prices, parameter names) and shown in the popup; it is never executed.
- **Data usage:** tick "Authentication information" (the API key, kept in Chrome storage and sent only to api.api.sh) and "Website content" is NOT collected. Certify the three statements (no selling, no unrelated use, no credit-worthiness use).
- **Privacy policy URL:** https://api.sh/legal/privacy

## Distribution
- Visibility: Public · Regions: all · Payments: free
