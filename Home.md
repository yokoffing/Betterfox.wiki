## Welcome to the Better-Fox wiki!

## Extension Recommendations
While we believe these are the very best of the best, this can be subjective depending on your needs. We are also not saying you have to use all these extensions.

⚠️ Choose only **one** extension from each category to prevent breakage! <br>
⚠️ The first option is always the most recommended suggestion.

### Content Blocking
- Ghostery | [download](https://addons.mozilla.org/en-US/firefox/addon/ghostery) | [info](https://github.com/yokoffing/Better-Fox/wiki/Ghostery)
- uBlock Origin | [download](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/) | [info](https://github.com/yokoffing/Better-Fox/wiki/uBlock-Origin)

#### Recommended Filters
- All the uBlock filters under "Built-in" (default)
- EasyList (default)
- EasyPrivacy (default)
- Annoyances:
  - AdGuard Annoyances
  - AdGuard Social Media
  - Fanboy's Annoyance
  - uBlock filters - Annoyances
- **Custom filters:**
  - Dandelion Sprout's Annoyances List | [add](https://github.com/DandelionSprout/adfilt/blob/master/AnnoyancesList)
    - includes [Legitimate URL Shortener Tool](https://raw.githubusercontent.com/DandelionSprout/adfilt/master/LegitimateURLShortener.txt) and [Browse websites without logging in](https://raw.githubusercontent.com/DandelionSprout/adfilt/master/BrowseWebsitesWithoutLoggingIn.txt), among other useful lists
  - OISD full | [add](https://oisd.nl/downloads)
    - full coverage of privacy and security, without a ton of needless breakage
  - yokoffing's Annoyance List | [add](https://github.com/yokoffing/filterlists/blob/main/AnnoyanceList)
    - captures nuisances that the major maintainers miss
  - Essential Privacy | [add](https://github.com/yokoffing/filterlists/blob/main/EssentialPrivacy.txt)
    - a little more hardening than EasyPrivacy provides
  - Anti-paywall filters | [add](https://raw.githubusercontent.com/llacb47/miscfilters/master/antipaywall.txt)

### Password Management
- Bitwarden | [download](https://addons.mozilla.org/en-US/firefox/addon/bitwarden-password-manager)

### Link Tracking
- Add [Legitimate URL Shortener Tool](https://raw.githubusercontent.com/DandelionSprout/adfilt/master/LegitimateURLShortener.txt) filter list to uBlock Origin
- Skip Redirect | [download](https://addons.mozilla.org/en-US/firefox/addon/skip-redirect)
- ClearURLs | [download](https://addons.mozilla.org/en-US/firefox/addon/clearurls/)

### Paywall Removers
- Bypass Paywalls Clean | [download](https://addons.mozilla.org/en-US/firefox/addon/bypass-paywalls-clean/)
- Add [Anti-paywall filter](https://github.com/llacb47/miscfilters/blob/master/antipaywall.txt) list to uBlock Origin


***

### Here's what you don't need:
- Decentraleyes, LocalCDN
  - Third parties are already isolated in BetterFox using [dFPI](https://github.com/yokoffing/Better-Fox/blob/fc3cede433f643a1c83527a91ee62f91268bed34/SecureFox.js#L22-L41).
  - Decentraleyes is practically abandonware with little to no impact and outdated resources.
- Privacy Badger
  - Easily detected.
  - Additional blocking via hueristics is redundant when using Ghostery/uBlock Origin and Firefox's Total Cookie Protection.
- Disconnect
  - Firefox's [ETP](https://github.com/yokoffing/Better-Fox/blob/fc3cede433f643a1c83527a91ee62f91268bed34/SecureFox.js#L53-L56) uses the Disconnect lists. We enforce these.
  - List of trackers is limited.