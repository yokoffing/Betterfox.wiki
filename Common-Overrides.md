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

* `☰` *→ Settings → Privacy & Security → Logins and Passwords → Ask to save logins and passwords for websites*

We recommend using [Bitwarden](https://addons.mozilla.org/en-US/firefox/addon/bitwarden-password-manager/) or [1Password](https://addons.mozilla.org/en-US/firefox/addon/1password-x-password-manager) to manage your credentials on multiple devices.
```javascript
// PREF: restore login manager
user_pref("signon.rememberSignons", true);

// PREF: restore address and credit card manager
user_pref("extensions.formautofill.addresses.enabled", true);
user_pref("extensions.formautofill.creditCards.enabled", true);
```

***

### Location requests
Location requests are blocked to minimize annoyances.

Manage your [site exceptions](https://support.mozilla.org/en-US/kb/does-firefox-share-my-location-websites#w_how-do-i-undo-a-permission-granted-to-a-site) to allow only for websites you want to ask for your location.
* `☰` *→ Settings → Privacy & Security → Permissions → Location*
```javascript
// PREF: allow websites to ask you for your location
user_pref("permissions.default.geo", 0);
```

***

### Site notifications
Site notifications are blocked to increase [security](https://www.reddit.com/r/MozillaFirefox/comments/1775z0v/what_are_these_popups_i_assume_malware/) and minimize annoyances.

Manage your [site exceptions](https://support.mozilla.org/en-US/kb/push-notifications-firefox#w_how-do-i-stop-firefox-asking-me-to-allow-notifications) to allow only for websites you want to send you notifications.

* `☰` *→ Settings → Privacy & Security → Permissions → Notifications*
```javascript
// PREF: allow websites to ask you to receive site notifications
user_pref("permissions.default.desktop-notification", 0);
```

***

### Top Sites
#### New tab shortcuts
Top sites (pinned site shortcuts) are removed for a clean new tab page.
* `☰` *→ Settings → Home → Firefox Home Content*

```javascript
// PREF: restore Top Sites on New Tab page
user_pref("browser.newtabpage.activity-stream.feeds.topsites", true); // Shortcuts
user_pref("browser.newtabpage.activity-stream.default.sites", ""); // clear default topsites

// PREF: remove sponsored content on New Tab page
user_pref("browser.newtabpage.activity-stream.showSponsoredTopSites", false); // Sponsored shortcuts 
user_pref("browser.newtabpage.activity-stream.feeds.section.topstories", false); // Recommended by Pocket
user_pref("browser.newtabpage.activity-stream.showSponsored", false); // Sponsored Stories
```

#### URL bar
Suggest your most visited sites when you click the address bar.
* `☰` *→ Settings → Privacy & Security → Address Bar → Shortcuts*

```javascript
// PREF: restore top sites dropdown suggestions with empty query
user_pref("browser.urlbar.suggest.topsites", true);
```

#### Alternatives
* [Bookmark keywords](https://felixcrux.com/blog/favourite-firefox-feature-keyword-search-bookmarks) provide a better experience ([YouTube example](https://youtu.be/bGTBH9yr8uw?si=FvQGmZqFz9n2JZT0&t=1080)).
* Learn how to [narrow down suggestions](https://support.mozilla.org/en-US/kb/address-bar-autocomplete-firefox#w_changing-results-on-the-fly) in the URL bar by a specific type of result (`*` for bookmarks, `^` for browser history, etc.).

***

### Search settings
#### Allow search engine suggestions
[Search suggestions](https://support.mozilla.org/en-US/kb/search-firefox-address-bar#w_search-suggestions) are disabled in the URL bar to keep everything you type from going to Google.

* `☰` *→ Settings → Search → Search Suggestions → Provide search suggestions*

```javascript
// PREF: restore search engine suggestions
user_pref("browser.search.suggest.enabled", true);
```

#### Change your default search engine
You can also [select a default search engine](https://support.mozilla.org/en-US/kb/change-your-default-search-settings-firefox#w_default-search-engine) just for [Private Browsing](https://support.mozilla.org/en-US/kb/private-browsing-use-firefox-without-history) windows. (This is an option after you apply the `user.js`.)

* `☰` *→ Settings → Search → Default Search Engine*

Change your default search engine to DuckDuckGo, or add a [premium](https://help.kagi.com/kagi/why-kagi/why-pay-for-search.html) search engine like [Kagi](https://kagi.com/).

***

### Containers

Enable [container tabs](https://support.mozilla.org/en-US/kb/containers) if you want to login to the same site under different accounts.

You'll also want to install [Multi-Account Containers](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/) for extra functionality ([YouTube example](https://youtu.be/bGTBH9yr8uw?si=byONfWdGHuggBkcm&t=1528)).

```javascript
// PREF: enable container tabs
user_pref("privacy.userContext.enabled", true);
```

***

### GPU-accelerated Canvas2D
Add this pref if you use a dedicated GPU on a Windows PC. (It's already enabled on macOS and Linux.)

:warning: May cause issues on some Windows machines using [integrated](https://github.com/yokoffing/Betterfox/issues/153) [GPUs](https://github.com/yokoffing/Betterfox/issues/198).

```javascript
// PREF: enable GPU-accelerated Canvas2D [WINDOWS]
user_pref("gfx.canvas.accelerated", true);
```

***

### Cache Adjustments
#### Memory and Media Cache
Depending on your workflow, you may can use these prefs if you have 16GB+ RAM:
```javascript
user_pref("browser.cache.memory.capacity", 256000); // default= -1 (32768)
user_pref("browser.cache.memory.max_entry_size", 10240); // default=5120 (5 MB)
user_pref("media.memory_cache_max_size", 131072); // default=8192; AF=65536
user_pref("media.memory_caches_combined_limit_kb", 1048576); // default=524288
user_pref("media.memory_caches_combined_limit_pc_sysmem", 10); // default=5
```

#### Increase Size of Disk Cache
Allows the disk cache 1 GB on storage.
```javascript
user_pref("browser.cache.disk.smart_size.enabled", false);
user_pref("browser.cache.disk.capacity", 1024000);
user_pref("browser.cache.disk.metadata_memory_limit", 1000); 
```

***

### Scrolling
Firefox's default scrolling [needs improvement](https://www.reddit.com/r/firefox/comments/y3wzwk/why_is_scrolling_so_janky_on_firefox/).

[Smoothfox](https://github.com/yokoffing/Betterfox/blob/main/Smoothfox.js) provides a far better scroll experience.