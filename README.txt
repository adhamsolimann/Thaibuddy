# Baht Buddy – offline Thailand currency converter

Includes EUR ↔ THB conversion, editable saved exchange rate, quick THB amounts, and a tip/split calculator.

## Put it on your iPhone Home Screen
1. Upload the contents of this folder to a static HTTPS host (for example, a GitHub Pages site). A service worker/PWA needs HTTPS; opening the HTML directly from Files is not enough for reliable offline Home Screen installation.
2. Open the hosted URL in **Safari** on your iPhone while online.
3. Wait until the app says **Offline ready**, then tap Share → **Add to Home Screen**.
4. Open it once from the Home Screen while online. It will then cache the app files for offline use.

## Offline and exchange-rate notes
- Conversion and calculators work without a connection after the first successful load.
- The exchange rate is a starting reference (1 EUR = 35.942 THB, 1 Jan 2027), not a live quote. Edit it in the app; the chosen rate is saved on that device.
- The app does not fetch live rates or account for ATM, bank, or exchange-counter fees.
