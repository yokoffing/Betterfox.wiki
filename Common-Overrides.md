## Instructions

1) Open the `user.js` in a text editor such as Notepad.
2) Add prefs from the options below.
3) Save and close the file.
4) Return to [Getting Started](https://github.com/yokoffing/Betterfox#getting-started).

***

## Options

A `user.js` applies prefs in the order they are written.

So, if a pref is listed a second time, then the second value (yours) would override the first (Betterfox's).

![my overrides section2](https://github.com/yokoffing/Betterfox/assets/11689349/62cdf231-3541-41df-81c6-26631d785a38)

To enable certain functions, `copy+paste` the appropriate prefs to the `MY OVERRIDES` section of your `user.js`.

***

### Firefox Sync & View
Firefox [Sync](https://support.mozilla.org/en-US/kb/how-do-i-set-sync-my-computer) and Firefox [View](https://support.mozilla.org/en-US/kb/how-set-tab-pickup-firefox-view) are disabled to minimize connections.

```javascript
// PREF: restore Firefox Sync
user_pref("identity.fxaccounts.enabled", true);

// PREF: restore Firefox View
user_pref("browser.tabs.firefox-view", true);
user_pref("browser.tabs.firefox-view-next", true); // [FF119+]
```

***

### Password, credit card, and address management
The built-in password manager is disabled for security.

We recommend using [Bitwarden](https://addons.mozilla.org/en-US/firefox/addon/bitwarden-password-manager/) or [1Password](https://addons.mozilla.org/en-US/firefox/addon/1password-x-password-manager) to manage your credentials on multiple devices.
```javascript
// PREF: restore login manager and autofill
user_pref("signon.rememberSignons", true);

// PREF: restore address and credit card manager
user_pref("extensions.formautofill.addresses.enabled", true);
user_pref("extensions.formautofill.creditCards.enabled", true);

// PREF: disable capturing credentials in private browsing windows
user_pref("signon.privateBrowsingCapture.enabled", false);
```

***

### Search settings
#### Allow search engine suggestions
[Search suggestions](https://support.mozilla.org/en-US/kb/search-firefox-address-bar#w_search-suggestions) are disabled in the URL bar to keep everything you type from going to Google.

You can still use [search shortcuts](https://support.mozilla.org/en-US/kb/search-firefox-address-bar#w_search-shortcuts) and custom [bookmark keywords](https://www-archive.mozilla.org/docs/end-user/keywords.html) ([YouTube example](https://youtu.be/bGTBH9yr8uw?t=968)). 
```javascript
// PREF: restore search engine suggestions
user_pref("browser.search.suggest.enabled", true);
```

#### Change your default search engine
You can also [select](https://support.mozilla.org/en-US/kb/change-your-default-search-settings-firefox#w_default-search-engine) a different search engine just for [Private Browsing](https://support.mozilla.org/en-US/kb/private-browsing-use-firefox-without-history) windows. (This is an option after you apply the `user.js`.)
  1) Go to `☰` *→ Settings → Search → Default Search Engine*
  2) Change your default search engine to DuckDuckGo, or [add](https://github.com/yokoffing/Betterfox/blob/04c3184359c83d7b58411c3b68f40f3e9d95c373/Securefox.js#L600-L604) a premium search engine like [Kagi](https://kagi.com/).

#### Adjust URL bar suggestions
`☰` *→ Settings → Privacy & Security → Address Bar*
```javascript
// PREF: disable URL bar top sites dropdown suggestions with empty query
user_pref("browser.urlbar.suggest.topsites", false); // Shortcuts (Top Sites)

// PREF: clean up URL bar suggestions
user_pref("browser.urlbar.suggest.history", false); // Browsing history
user_pref("browser.urlbar.suggest.bookmark", false); // Bookmarks
user_pref("browser.urlbar.suggest.openpage", false); // Open tabs
user_pref("browser.urlbar.suggest.engines", false); // Search engines; tab-to-search
```

***

### Pinned shortcuts on new tab page
Top sites (pinned site shortcuts) are removed for a clean new tab page.
```javascript
// PREF: restore Top Sites on New Tab page and remove sponsored content
user_pref("browser.newtabpage.activity-stream.feeds.topsites", true); // Shortcuts
user_pref("browser.newtabpage.activity-stream.showSponsoredTopSites", false); // Sponsored shortcuts 
user_pref("browser.newtabpage.activity-stream.feeds.section.topstories", false); // Recommended by Pocket
user_pref("browser.newtabpage.activity-stream.showSponsored", false); // Sponsored Stories
user_pref("browser.newtabpage.activity-stream.default.sites", ""); // clear default topsites
```

***

### Location requests
Location requests are blocked to minimize annoyances.
```javascript
// PREF: allow websites to ask you for your location
user_pref("permissions.default.geo", 0);
```

***

### Site notifications
Site notifications are blocked to minimize annoyances and [increase security](https://www.reddit.com/r/Safari/comments/164hew8/hi_i_keep_getting_this_obviously_fake/).
```javascript
// PREF: allow websites to ask you to receive site notifications
user_pref("permissions.default.desktop-notification", 0);
```

***

### Downloads

#### Download files directly without user permission.

(Less security, more convenience.)

```javascript
// PREF: download files directly without asking
// Do not ask where to download.
// Do not enforce user interaction for greater security.
// [SETTING] General>Downloads>Always ask you where to save files
// [DIALOGUE] "Ask whether to open or save files"
// true=direct download (default)
// false=the user is asked what to do
user_pref("browser.download.useDownloadDir", true);
```

#### Do not display the download panel after every download.

```javascript
// PREF: disable downloads panel opening on every download
// Control whether to open the downloads panel every time a download begins.
// The first download ever ran in a new profile will still open the panel.
user_pref("browser.download.alwaysOpenPanel", false);
```

#### Choose where your downloads save to by default.

```javascript
// PREF: choose download location
// [SETTING] To set your default "downloads": General>Downloads>Save files to...
// 0=desktop, 1=downloads (default), 2=last used
user_pref("browser.download.folderList", 1);
```

***

### Containers

Enable containers if you want to login to the same site under different accounts. For example, keeping work and personal browsing separate.

You may also want to install [Multi-Account Containers](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/) for extra functionality.

:bulb: Because of improvements to Firefox, there's no longer a privacy advantage in using containers; but if you still find it useful, feel free to enable them.

```javascript
// PREF: enable Container tabs
user_pref("privacy.userContext.enabled", true);

// PREF: set behavior on "+ Tab" button to display container menu on left click [FF74+]
// [NOTE] The menu is always shown on long press and right click.
// [SETTING] General>Tabs>Enable Container Tabs>Settings>Select a container for each new tab
user_pref("privacy.userContext.newTabContainerOnLeftClick.enabled", true);
```

***

### Public Key Pinning
:warning: Override if your antivirus software — or some other [source](https://github.com/yokoffing/Betterfox/issues/232#issuecomment-1732346856) — won't let you open websites ([example](https://www.reddit.com/r/firefox/comments/16mlv15/kaspersky_cant_scan_encrypted_connections_with/)).

[Public Key Pinning](https://wiki.mozilla.org/SecurityEngineering/Public_Key_Pinning) (PKP) is a tool that boosts the safety of [SSL certificates](https://www.cloudflare.com/learning/ssl/what-is-an-ssl-certificate/) by linking a website to its unique security key. This process ensures that the website you're visiting is real and not fake. PKP stops any attempts to trick your computer into connecting with a fraudulent website.

```javascript
// PREF: relax certificate pinning
// [ERROR] MOZILLA_PKIX_ERROR_KEY_PINNING_FAILURE
user_pref("security.cert_pinning.enforcement_level", 0);
```