# Filter Lists

Combined filter list auto-updated every day from trusted sources. Blocks ads, trackers, malware, phishing, crypto miners, and more. Single-URL subscription for uBlock Origin, Brave, and AdGuard.

## Subscribe

Add this **one URL** to your browser:

```
https://raw.githubusercontent.com/K-Ivy/Ultimate-Filter-List/refs/heads/main/filters.txt
```

### uBlock Origin (Desktop)
1. Dashboard → Filter lists → Import → paste the URL above
2. Click "Apply changes"

**One-time fix to prevent YouTube anti-adblock detection:**

uBlock Origin silently disables `trusted-*` scriptlets (the YouTube ad bypass mechanism) from external subscriptions by default. Fix it once:

1. Dashboard → **Settings** → check **"I am an advanced user"** → click the **⚙ gear icon**
2. Find `trustedListPrefixes` (default value: `ublock-`)
3. Change it to:
   ```
   ublock- https://raw.githubusercontent.com/K-Ivy/
   ```
4. Save

This tells uBlock Origin to trust this list, enabling trusted scriptlets that patch YouTube's ad detection behavior.

### Brave Shields (Desktop & Mobile)
1. `brave://adblock` → Custom filter lists → paste the URL above
2. Brave updates custom filter lists automatically.

### AdGuard
1. Preferences → Filters → Custom → Add custom filter → paste the URL above
2. AdGuard updates the custom filter list automatically.

## What's Included

| Category | Sources |
|----------|---------|
| Ad Blocking | EasyList, uBlock Origin, AdGuard Base, Yoyo, DandelionSprout |
| Privacy & Tracking | EasyPrivacy, AdGuard Tracking, uBO Privacy, yokoffing |
| Malware & Phishing | URLhaus, Phishing Filter, Spam404, Hagezi TIF |
| Annoyances | Click-to-load |
| Crypto Mining | NoCoin, uBO Resource Abuse |
| Security | Hagezi Fake, DoH/VPN/Proxy Bypass, IP Loggers, DandelionSprout Anti-Malware |
| Brave-Specific | Brave Unbreak, Firstparty, and Specific |
| Paywall Bypass | Antipaywall, BPC Paywall Filter |
| Custom | Popup networks, streaming scriptlets, fingerprinting, notification spam, site specific extras |

## Request a Filter

Filters/lists can be requested for consideration. Please [create an issue](https://github.com/K-Ivy/Ultimate-Filter-List/issues/new) with details about the filter/list you would like added.

- Combined Annoyance & Regional filter lists are not included by choice and should not be recommanded. It's better to be able to separately get/enable only the desired ones. Keeps this list purposeful.

---

## How It Works

A GitHub Action runs daily:
1. Downloads all sources from `sources.txt` (with a 90-second timeout per URL)
2. Resolves `!#include` directives recursively
3. Validates downloads
4. Strips comments and headers
5. Deduplicates the combined rules
6. Appends custom rules from `custom-rules.txt`
7. Commits updated `filters.txt` only when the content changes

## Customization

- **Add/remove sources**: Edit `sources.txt`
- **Add custom rules**: Edit `custom-rules.txt`
- **Force rebuild**: Actions → Update Filter List → Run workflow

## Legal Disclaimer

- **Personal use only** — maintained for the repository owner's personal browsing on personal devices.
- **No affiliation** — does not represent any employer, organization, or professional entity.
- **Third-party content** — filter rules originate from independent, publicly available open-source projects. Third-party rights remain with their respective authors.
- **No distribution or recommendation** — the owner does not encourage or recommend use by third parties.
- **No commercial use** — this project generates no revenue and serves no commercial purpose.
- **No warranty** — provided "as-is" without warranties.
- **Compliance** — users are responsible for compliance with applicable local laws.

See [LICENSE](LICENSE) for the complete terms.
