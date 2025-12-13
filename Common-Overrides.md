## Instructions

1) Open the `user.js` in a text editor such as Notepad.
2) Add prefs from the options below.
3) Save and close the file.
4) Return to [Required Reading](https://github.com/yokoffing/Betterfox?tab=readme-ov-file#required-reading).

***

## Options

A `user.js` applies prefs in the order they are written.

So, if a pref is listed a second time, then the second value (yours) would override the first (Betterfox's).

![my overrides section2](https://github.com/yokoffing/Betterfox/assets/11689349/62cdf231-3541-41df-81c6-26631d785a38)

To enable certain functions, `copy+paste` the appropriate prefs to the `MY OVERRIDES` section of your `user.js`.

***
### Standard Tracking Protection

> [!IMPORTANT]
> If a site doesn't work, temporarily [disable ETP](https://support.mozilla.org/en-US/kb/enhanced-tracking-protection-firefox-desktop#w_what-to-do-if-a-site-seems-broken) for that page. This should resolve most issues.

Most problems stem from Firefox running in [Strict mode](https://support.mozilla.org/en-US/kb/enhanced-tracking-protection-firefox-desktop#w_strict-enhanced-tracking-protection). Switch back to [Standard protection](https://support.mozilla.org/en-US/kb/enhanced-tracking-protection-firefox-desktop#w_standard-enhanced-tracking-protection) to fix them.

```javascript
// PREF: revert back to Standard ETP
user_pref("browser.contentblocking.category", "standard");
```

Alternatively, you can adjust how aggressive Strict ETP is. You can change one or both prefs:
* `lvl2` to `-lvl2` uses a less aggressive [Disconnect](https://disconnect.me/trackerprotection) tracking protection ([lvl 1 list)](https://github.com/mozilla-services/shavar-prod-lists/blob/master/disconnect-blacklist.json)
* `fpp` to `-fpp` disables [additional fingerprinting protection](https://support.mozilla.org/en-US/kb/firefox-protection-against-fingerprinting#w_suspected-fingerprinters) (FPP) in Normal Browsing windows
* `fppPrivate` to `-fppPrivate` disables FPP in Private Browsing windows (not recommended)

#### Example
In the string below, I've disabled the `lvl2` tracking list but left FPP enabled.

If you were to add a `-` to `fpp`, it would disable the protection in Normal Browsing windows.

```javascript
// PREF: make Strict ETP less aggressive
user_pref("browser.contentblocking.features.strict", "tp,tpPrivate,cookieBehavior5,cookieBehaviorPBM5,cm,fp,stp,emailTP,emailTPPrivate,-lvl2,rp,rpTop,ocsp,qps,qpsPBM,fpp,fppPrivate,3pcd,btp");
```

In theory, sites should break less often. These changes shouldn't be an issue if you're using uBlock Origin.

***

### Allow embedded tweets

> [!NOTE]
> This behavior is not as consistent as of Firefox 144+.

With [Strict ETP](https://support.mozilla.org/en-US/kb/enhanced-tracking-protection-firefox-desktop#w_strict-enhanced-tracking-protection), Firefox's [SmartBlock](https://support.mozilla.org/en-US/kb/smartblock-enhanced-tracking-protection) feature lets you enable embedded content from sites like Instagram and TikTok. When you visit a website with supported embeds, Firefox shows a [placeholder](https://support.mozilla.org/en-US/kb/smartblock-enhanced-tracking-protection#w_enabling-embedded-content) instead of the blocked content.

Mozilla has not yet added this function for Twitter (X) or Reddit third-party embeds. You can add exception rules to permit these embeds in the meantime.

```javascript
// PREF: allow embedded tweets and reddit posts [recently updated FF146+]
user_pref("urlclassifier.trackingSkipURLs", "*://embed.reddit.com/*,*://*.twitter.com/*,*://*.twimg.com/*"); // MANUAL [FF136+]
user_pref("urlclassifier.features.socialtracking.skipURLs", "*://*.twitter.com/*,*://*.twimg.com/*"); // MANUAL [FF136+]
```

***

### Font improvement
Firefox's text rendering on Windows is awful. These settings make it better.

```javascript
// PREF: improve font rendering by using DirectWrite everywhere like Chrome [WINDOWS]
user_pref("gfx.font_rendering.cleartype_params.rendering_mode", 5);
user_pref("gfx.font_rendering.cleartype_params.cleartype_level", 100);
user_pref("gfx.font_rendering.directwrite.use_gdi_table_loading", false);
//user_pref("gfx.font_rendering.cleartype_params.enhanced_contrast", 50); // 50-100 [OPTIONAL]
```

***

### Password, credit card, and address management
The built-in password manager is disabled for security.

* `☰` *→ Settings → Privacy & Security → Logins and Passwords → Ask to save logins and passwords for websites*

We recommend using [Bitwarden](https://addons.mozilla.org/en-US/firefox/addon/bitwarden-password-manager/) or [1Password](https://addons.mozilla.org/en-US/firefox/addon/1password-x-password-manager) to manage your credentials on multiple devices.
```javascript
// PREF: restore login manager
user_pref("signon.rememberSignons", true);

// PREF: pop-up to save logins for a new site
user_pref("signon.formlessCapture.enabled", true);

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

### New tab shortcuts

#### Restore top sites
Top sites (pinned site shortcuts) are removed for a clean new tab page, but you can re-enable them.
* `☰` *→ Settings → Home → Firefox Home Content*

```javascript
// PREF: restore Top Sites on New Tab page
user_pref("browser.newtabpage.activity-stream.feeds.topsites", true);

// PREF: remove default Top Sites (Facebook, Twitter, etc.)
// This does not block you from adding your own.
user_pref("browser.newtabpage.activity-stream.default.sites", "");

// PREF: remove sponsored content on New Tab page
user_pref("browser.newtabpage.activity-stream.showSponsoredTopSites", false); // Sponsored shortcuts 
user_pref("browser.newtabpage.activity-stream.feeds.section.topstories", false); // Recommended by Pocket
user_pref("browser.newtabpage.activity-stream.showSponsored", false); // Sponsored Stories
```

#### Alternatives
* [Bookmark keywords](https://felixcrux.com/blog/favourite-firefox-feature-keyword-search-bookmarks) may improve your experience ([YouTube example](https://youtu.be/bGTBH9yr8uw?si=FvQGmZqFz9n2JZT0&t=1080)).
* Learn how to [narrow down suggestions](https://support.mozilla.org/en-US/kb/address-bar-autocomplete-firefox#w_changing-results-on-the-fly) in the URL bar by a specific type of result:
  * `*` for bookmarks
  * `^` for browser history
  * `?` for search suggestions
  * and [more](https://support.mozilla.org/en-US/kb/address-bar-autocomplete-firefox#w_changing-results-on-the-fly)

### Weather widget

Firefox v.130 and later have the option to show Weather on the new tab page.

```javascript
// PREF: show weather on New Tab page
user_pref("browser.newtabpage.activity-stream.showWeather", true);
```

***

### AI features
These are the main prefs responsible for AI features built into Firefox. Betterfox disables them, but you can re-enable them.

```javascript
// PREF: restore AI features
user_pref("browser.ml.enable", true);

// PREF: restore AI chat
user_pref("browser.ml.chat.enabled", true);

// PREF: AI chatbot option in right click menu
user_pref("browser.ml.chat.menu", true);

// PREF: smart tab groups
user_pref("browser.tabs.groups.smart.enabled", true);

// PREF: restore link previews
user_pref("browser.ml.linkPreview.enabled", true);
```

***

### Search settings
#### Allow search engine suggestions
[Search suggestions](https://support.mozilla.org/en-US/kb/search-firefox-address-bar#w_search-suggestions) from the URL bar are disabled in Betterfox to keep everything you type from going to Google.

* `☰` *→ Settings → Search → Search Suggestions → Provide search suggestions*

```javascript
// PREF: restore search engine suggestions
user_pref("browser.search.suggest.enabled", true);
```

#### Add a search engine

#### 1) Address bar

Add a search engine [from the address bar](https://support.mozilla.org/en-US/kb/add-or-remove-search-engine-firefox#w_add-a-search-engine-from-the-address-bar) to use a custom search engine like [Brave Search](https://search.brave.com/) or [Kagi](https://kagi.com/welcome).

#### 2) Manually
Once you've added the `user.js` to your Profiles folder and restarted Firefox, you'll see some new buttons in the Search settings.

* `☰` *→ Settings → Search → Search Shortcuts → Add*

Click on **Add** to manually enter a custom search engine.

#### Google (Web)
Consider adding the [good search version of Google](https://youtu.be/qGlNb2ZPZdc?si=1WKarthvkP66nYCs&t=207) to see uncluttered web results. The `udm=14` parameter directs Google to its less bloated Web mode, and `num=50` requests 50 results per page. For the **Search engine name** box, I usually call this one `Google (No AI)`.

```
https://www.google.com/search?udm=14&q=%s
```

However, even this cleaner view cannot rescue you from Google's [SEO slop](https://doctorow.medium.com/https-pluralistic-net-2024-04-04-teach-me-how-to-shruggie-kagi-caaa88c221f2#:~:text=It%20is%20a%20cesspool%20of%20botshit%2C%20spam%2C%20scams%2C%20and%20nonsense%2E) :upside_down_face:

For that, you'll need Kagi.

#### Kagi
[Kagi](https://kagi.com/welcome) is a [premium](https://help.kagi.com/kagi/why-kagi/why-pay-for-search.html) privacy search engine. If you want search suggestions in the URL bar, make sure to follow the first steps in their [Firefox tutorial](https://help.kagi.com/kagi/getting-started/setting-default.html#firefox_browsers). Then, use the latter steps to setup Kagi for Private Browsing using your [private session link](https://help.kagi.com/kagi/getting-started/setting-default.html#private_session).

If you don't want search suggestions, then use the private session link both as your default and private search engine.

#### Change your default search engine
* `☰` *→ Settings → Search → Default Search Engine*

#### Change your default search engine for Private Browsing
You can also select a [default search engine](https://support.mozilla.org/en-US/kb/change-your-default-search-settings-firefox#w_default-search-engine) just for [Private Browsing](https://support.mozilla.org/en-US/kb/private-browsing-use-firefox-without-history) windows. (This is an option after you apply the `user.js` and restart.)

#### Disable unified search button
Firefox v.137 adds a button to the address bar to switch search engines and search modes.

```javascript
// PREF: disable unified search button
user_pref("browser.urlbar.scotchBonnet.enableOverride", false);
```


***

### Containers

Enable [container tabs](https://support.mozilla.org/en-US/kb/containers) if you want to login to the same site under different accounts.

You'll also want to install [Multi-Account Containers](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/) for extra functionality ([YouTube example](https://youtu.be/bGTBH9yr8uw?si=byONfWdGHuggBkcm&t=1528)).

```javascript
// PREF: enable container tabs
user_pref("privacy.userContext.enabled", true);
```

***

### Scrolling
Firefox's default scrolling could be better. [Smoothfox](https://github.com/yokoffing/Betterfox/blob/main/Smoothfox.js) provides options for a better scroll experience.

> [!IMPORTANT]
> Use only one option at a time! Reset prefs if you decide to use different option.