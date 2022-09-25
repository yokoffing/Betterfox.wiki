## Welcome to the BetterFox wiki!


## NextDNS Configuation
See https://github.com/yokoffing/NextDNS-Config

## Extension Recommendations
While we believe these are the very best of the best, this can be subjective depending on your needs. We are also not saying you have to use all these extensions.

### Content Blocking
⚠️ Choose only **one** extension to prevent breakage! <br>
- Ghostery | [download](https://addons.mozilla.org/en-US/firefox/addon/ghostery) | [more info page](https://github.com/yokoffing/Better-Fox/wiki/Ghostery)
- uBlock Origin | [download](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/) | [more info (WIP)](https://github.com/yokoffing/Better-Fox/wiki/uBlock-Origin)

#### Recommended Filters for uBlock Origin
See https://github.com/yokoffing/filterlists

### Password Management
- Bitwarden | [download](https://addons.mozilla.org/en-US/firefox/addon/bitwarden-password-manager)

### Link Tracking
- Skip Redirect | [download](https://addons.mozilla.org/en-US/firefox/addon/skip-redirect)

### Paywall Removers
- Bypass Paywalls Clean | [download](https://addons.mozilla.org/en-US/firefox/addon/bypass-paywalls-clean/)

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
- For a more thorough list, see https://github.com/arkenfox/user.js/wiki/4.1-Extensions#-dont-bother.