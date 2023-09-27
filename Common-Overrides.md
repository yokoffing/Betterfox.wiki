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

### Accessibility Service
Firefox Accessibility Service is disabled to improve resource utilization and security.

Enable it to allow external applications to use keyboard shortcuts, as well as allow screen readers and other assistive software.
```
// PREF: restore Accessibility Service
user_pref("accessibility.force_disabled", 0);
```

***

### Firefox Sync & View
Firefox [Sync](https://support.mozilla.org/en-US/kb/how-do-i-set-sync-my-computer) and Firefox [View](https://support.mozilla.org/en-US/kb/how-set-tab-pickup-firefox-view) are disabled to minimize connections.

```
// PREF: restore Firefox Sync
user_pref("identity.fxaccounts.enabled", true);

// PREF: restore Firefox View
user_pref("browser.tabs.firefox-view", true);
user_pref("browser.tabs.firefox-view-next", true); // [FF119+]
```

***

### Public Key Pinning
:warning: Override if your antivirus software — or some other [source](https://github.com/yokoffing/Betterfox/issues/232#issuecomment-1732346856) — won't let you open websites ([example](https://www.reddit.com/r/firefox/comments/16mlv15/kaspersky_cant_scan_encrypted_connections_with/)).

[Public Key Pinning](https://wiki.mozilla.org/SecurityEngineering/Public_Key_Pinning) (PKP) is a tool that boosts the safety of [SSL certificates](https://www.cloudflare.com/learning/ssl/what-is-an-ssl-certificate/) by linking a website to its unique security key. This process ensures that the website you're visiting is real and not fake. PKP stops any attempts to trick your computer into connecting with a fraudulent website.

```
// PREF: relax certificate pinning for antivirus software
// [ERROR] MOZILLA_PKIX_ERROR_KEY_PINNING_FAILURE
user_pref("security.cert_pinning.enforcement_level", 1);
```

***

### Password, credit card, and address management
The built-in **password manager** is disabled for security.

We recommend using [Bitwarden](https://addons.mozilla.org/en-US/firefox/addon/bitwarden-password-manager/) or [1Password](https://addons.mozilla.org/en-US/firefox/addon/1password-x-password-manager) to manage your credentials on multiple devices.
```
// PREF: restore login manager and autofill
user_pref("signon.rememberSignons", true);

// PREF: restore address and credit card manager
user_pref("extensions.formautofill.addresses.enabled", true);
user_pref("extensions.formautofill.creditCards.enabled", true);

// PREF: disable capturing credentials in private browsing windows
user_pref("signon.privateBrowsingCapture.enabled", false);
```

***

### Search engine suggestions
Search engine suggestions are disabled in the URL bar to keep everything you type from going to Google.

You can still use search buttons and bookmark [keywords](https://www-archive.mozilla.org/docs/end-user/keywords.html) ([video example](https://youtu.be/bGTBH9yr8uw?t=968)). 
```
// PREF: restore search engine suggestions
user_pref("browser.search.suggest.enabled", true);
```

Change your **default search engine**:
* Alternatively, [select](https://support.mozilla.org/en-US/kb/change-your-default-search-settings-firefox#w_default-search-engine) a different search engine just for [Private Browsing](https://support.mozilla.org/en-US/kb/private-browsing-use-firefox-without-history) windows. (This is an option after you apply the `user.js`.)
    1) Go to `☰` *→ Settings → Search → Default Search Engine*
    2) Change your default search engine to DuckDuckGo, or [add](https://github.com/yokoffing/Betterfox/blob/04c3184359c83d7b58411c3b68f40f3e9d95c373/Securefox.js#L600-L604) a premium search engine like [Kagi](https://kagi.com/).

***

### Pinned Shortcuts on New Tab page
Top sites (pinned site shortcuts) are removed for a clean new tab page.
```
// PREF: restore Top Sites on New Tab page and remove sponsored content
user_pref("browser.newtabpage.activity-stream.feeds.topsites", true); // Shortcuts
user_pref("browser.newtabpage.activity-stream.showSponsoredTopSites", false); // Sponsored shortcuts 
user_pref("browser.newtabpage.activity-stream.feeds.section.topstories", false); // Recommended by Pocket
user_pref("browser.newtabpage.activity-stream.showSponsored", false); // Sponsored Stories
```

***

### Bookmarks behavior

#### Open bookmarks in the current tab
Force bookmark links to open in the same tab you have open (and not a new tab). 
```
// PREF: force bookmarks to open in the current tab
user_pref("browser.tabs.loadBookmarksInTabs", false); 
```

#### Close Bookmarks Menu after selecting a link
Close the Bookmarks Menu open after clicking on a bookmark link.
```
// PREF: close Bookmarks Menu after selecting a site
user_pref("browser.bookmarks.openInTabClosesMenu", true);
```

***

### Location requests
Location requests are blocked to minimize annoyances.
```
// PREF: allow websites to ask you for your location
user_pref("permissions.default.geo", 0);
```

***

### Site notifications
Site notifications are blocked to minimize annoyances and [increase security](https://www.reddit.com/r/Safari/comments/164hew8/hi_i_keep_getting_this_obviously_fake/).
```
// PREF: allow websites to ask you to receive site notifications
user_pref("permissions.default.desktop-notification", 0);
```

***

### XOriginTrimmingPolicy

:warning: Override if you have downloads that won't initiate ([example](https://www.reddit.com/r/waterfox/comments/16px8yq/comment/k29r6bu/?context=3)).

```
// PREF: control the amount of cross-origin information to send
// 0=send full URI (default), 1=scheme+host+port+path, 2=scheme+host+port
user_pref("network.http.referer.XOriginTrimmingPolicy", 0);
```