# Kraken AI — Strict Geo-Locked Registration Hub

Standalone mobile-first registration portal for **GitHub Pages** with **Strict Geo-Locking**: leads can never navigate to another country's offer, promo code, or bot.

## Routing Behavior
- **Direct Channel Links (`?geo=br|sy|ph|eg|cd|af-fr|af-en`):** Strictly locks the page to the specified GEO (`0ms` load, no country switcher, works even behind VPN).
- **Bare Root (`/`):** Automatically detects visitor country via GeoIP (`api.country.is` + `ipwho.is` fallback) and locks to their GEO. Non-supported countries see a clean `Region Not Supported` screen.
- **Admin Preview (`?preview=all`):** Internal preview mode to inspect all 7 locked GEO pages from any IP.

## Supported GEOs & Direct Links

| GEO | Offer | Promo Code | Direct Parameter | Bot |
|---|---|---|---|---|
| Brasil | 1WIN | `VLK888` | `?geo=br` | `@kraken_ai_predict_br_bot` |
| Syria | 1XBET | `KRAKEN888` | `?geo=sy` | `@AiPredictor2_bot` |
| Philippines | 1XBET | `M5CS` | `?geo=ph` | `@Lakan_Hack_bot` |
| Egypt | 1XBET | `EGPGOW` | `?geo=eg` | `@Mohamed_Yilmaz_bot` |
| RD Congo | 1XBET | `KNB777` | `?geo=cd` | `@Caleb_Hack_bot` |
| Afrique (FR/XOF) | BetAndYou | `XXOR` | `?geo=af-fr` | `@Jeffrey_Kraken_AI_bot` |
| Africa (EN) | BetAndYou | `XXOR` | `?geo=af-en` | `@Jeffrey_Kraken_bot` |
