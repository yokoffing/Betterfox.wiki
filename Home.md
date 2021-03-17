## Welcome to the Better-Fox wiki!

## Extension Recommendations
While we believe these are the very best of the best, this can be subjective depending on your needs. We are also not saying you have to use all these extensions.

⚠️ Choose only **one** extension from each category to prevent breakage! <br>
⚠️ The first option is always the most recommended suggestion.

### Content Blocking
- uBlock Origin | [download](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/) | [info](https://github.com/yokoffing/Better-Fox/wiki/uBlock-Origin)
- Ghostery | [download](https://addons.mozilla.org/en-US/firefox/addon/ghostery) | [info](https://github.com/yokoffing/Better-Fox/wiki/Ghostery)

### Password Management
- Bitwarden | [download](https://addons.mozilla.org/en-US/firefox/addon/bitwarden-password-manager)

### Link Tracking
- Add [Legitimate URL Shortener Tool](https://github.com/DandelionSprout/adfilt/blob/master/LegitimateURLShortener.txt) filter list to uBlock Origin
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