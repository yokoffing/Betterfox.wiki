## Instructions

1) Open the `user.js` in a text editor such as Notepad.
2) Add prefs from the options below to **MY OVERRIDES**.
3) Save and close the file.
4) Return to [Required Reading](https://github.com/yokoffing/Betterfox?tab=readme-ov-file#required-reading).

***

## Options

***

### Firefox Sync & View

Firefox [Sync](https://support.mozilla.org/en-US/kb/how-do-i-set-sync-my-computer) and Firefox [View](https://support.mozilla.org/en-US/kb/how-set-tab-pickup-firefox-view#w_what-is-firefox-view) may be disabled to minimize connections and remove unused UI.

As of Firefox 127 (June 2024), users are no longer able to disable Firefox View. To remove the icon from the tab bar, see [How do I remove Firefox View from the tabs bar?](https://support.mozilla.org/en-US/kb/how-set-tab-pickup-firefox-view#w_how-do-i-remove-firefox-view-from-the-tabs-bar).

```javascript
// PREF: disable Firefox Sync
user_pref("identity.fxaccounts.enabled", false);

// PREF: disable the Firefox View tour from popping up
user_pref("browser.firefox-view.feature-tour", "{\"screen\":\"\",\"complete\":true}");
```

***

### Password, credit card, and address management
The built-in password manager can be disabled for greater security.

* `☰` *→ Settings → Privacy & Security → Logins and Passwords → Ask to save logins and passwords for websites*

We recommend using [Bitwarden](https://addons.mozilla.org/en-US/firefox/addon/bitwarden-password-manager/) or [1Password](https://addons.mozilla.org/en-US/firefox/addon/1password-x-password-manager) to manage your credentials on multiple devices.
```javascript
// PREF: disable login manager
user_pref("signon.rememberSignons", false);

// PREF: disable address and credit card manager
user_pref("extensions.formautofill.addresses.enabled", false);
user_pref("extensions.formautofill.creditCards.enabled", false);

// PREF: disable passkeys
user_pref("security.webauth.webauthn", false);
```

***

### Secure DNS
Setup and enforce [DNS-over-HTTPS](https://support.mozilla.org/en-US/kb/firefox-dns-over-https) (DoH).

#### DoH Provider
Use the DoH address below to protect against security threats, ads, and trackers. [DNSwarden](https://dnswarden.com/) allows you to combine Hagezi's [Normal](https://github.com/hagezi/dns-blocklists?tab=readme-ov-file#normal) and [Threat Intelligence Feed](https://github.com/hagezi/dns-blocklists?tab=readme-ov-file#tif) lists (TIF) for free.

```javascript
// PREF: set DoH provider
user_pref("network.trr.uri", "https://dns.dnswarden.com/00000000000000000000028"); // Hagezi Normal + TIF
```

Alternatively, you can follow our Control D [configuration guide](https://github.com/yokoffing/Control-D-Config) for more advanced features.

#### Option 1: Increased Protection
[Increased Protection](https://support.mozilla.org/en-US/kb/dns-over-https#w_protection-levels-explained) will switch back to your local provider if there are any issues.

> [!TIP]
> Use this setting if your workplace or university causes issues with alternative DNS.

* `☰` *→ Settings → Privacy & Security → DNS over HTTPS → Enable DNS over HTTPS using: → Increased Protection*

```javascript
// PREF: enforce DNS-over-HTTPS (DoH)
user_pref("network.trr.mode", 2);
user_pref("network.trr.max-fails", 5);
```

#### Option 2: Max Protection
[Max Protection](https://support.mozilla.org/en-US/kb/dns-over-https#w_protection-levels-explained) displays user-friendly error pages with custom exceptions.

* `☰` *→ Settings → Privacy & Security → DNS over HTTPS → Enable DNS over HTTPS using: → Max Protection*

```javascript
// PREF: enforce DNS-over-HTTPS (DoH)
user_pref("network.trr.mode", 3);
```

***

### New tab shortcuts

#### Hide top sites
Remove top sites (pinned site shortcuts) for a clean new tab page.
* `☰` *→ Settings → Home → Firefox Home Content*

```javascript
// PREF: hide site shortcut thumbnails on New Tab page
user_pref("browser.newtabpage.activity-stream.feeds.topsites", false);

// PREF: hide weather on New Tab page
user_pref("browser.newtabpage.activity-stream.showWeather", false);

// PREF: hide dropdown suggestions when clicking on the address bar
user_pref("browser.urlbar.suggest.topsites", false);
```

#### Alternatives
* [Bookmark keywords](https://felixcrux.com/blog/favourite-firefox-feature-keyword-search-bookmarks) may improve your experience ([YouTube example](https://youtu.be/bGTBH9yr8uw?si=FvQGmZqFz9n2JZT0&t=1080)).
* Learn how to [narrow down suggestions](https://support.mozilla.org/en-US/kb/address-bar-autocomplete-firefox#w_changing-results-on-the-fly) in the URL bar by a specific type of result:
  * `*` for bookmarks
  * `^` for browser history
  * `?` for search suggestions
  * and [more](https://support.mozilla.org/en-US/kb/address-bar-autocomplete-firefox#w_changing-results-on-the-fly)

***

### Downloads

#### Always ask where to save files

Make Firefox ask you where to save every download.

* `☰` *→ Settings → General → Files and Applications → Downloads → Always ask you where to save files*

```javascript
// PREF: ask where to save every file
user_pref("browser.download.useDownloadDir", false);
```

#### Ask to open or save new file types

Firefox will ask you what to do with a download *only* if it is your first time encountering a file type.

* `☰` *→ Settings → General → Files and Applications → Applications → What should Firefox do with other files?*

```javascript
// PREF: ask whether to open or save new file types
user_pref("browser.download.always_ask_before_handling_new_types", true);
```

#### Display installation prompt for recommended extensions

When installing a [recommended extension](https://support.mozilla.org/en-US/kb/recommended-extensions-program), Firefox [bypasses](https://bugzilla.mozilla.org/buglist.cgi?bug_id=1659530,1681331) the 3rd-party site install panel. This pref forces Firefox to show the prompt.

> [!NOTE]
> Firefox still forces user interaction with a permissions prompt, regardless of this setting.

```javascript
// PREF: display the installation prompt for all extensions
user_pref("extensions.postDownloadThirdPartyPrompt", false);
```

***

### Public Key Pinning
[Public Key Pinning](https://wiki.mozilla.org/SecurityEngineering/Public_Key_Pinning) (PKP) is a tool that boosts the safety of [SSL certificates](https://www.cloudflare.com/learning/ssl/what-is-an-ssl-certificate/) by linking a website to its unique security key. This process ensures that the website you're visiting is real and not fake. PKP stops any attempts to trick your computer into connecting with a fraudulent website.

> [!WARNING]
> Sometimes antivirus software — or some other [source](https://github.com/yokoffing/Betterfox/issues/232#issuecomment-1732346856) — won't let you open websites ([example](https://www.reddit.com/r/firefox/comments/16mlv15/kaspersky_cant_scan_encrypted_connections_with/)). Set it to `1` if you run into issues.

```javascript
// PREF: enforce certificate pinning
// [ERROR] MOZILLA_PKIX_ERROR_KEY_PINNING_FAILURE
// 1 = allow user MiTM (such as your antivirus) (default)
// 2 = strict
user_pref("security.cert_pinning.enforcement_level", 2);
```

***

### Sanitize on close

These settings automatically clear your browsing data, such as browser history, cookies, and cache, every time you close the browser. Clearing browsing data helps maintain privacy by ensuring that no information is stored on your device after you end your session.

> [!NOTE]
> If you have [session restore](https://support.mozilla.org/en-US/kb/how-do-i-restore-my-tabs-last-time#w_restore-the-previous-session-every-time-you-open-firefox) enable, then you will need to use **Option 2** to restore previously opened tabs.

#### Option 1: Clear all browsing data on shutdown
* `☰` *→ Settings → Privacy & Security → History → Clear history when Firefox closes*

```javascript
// PREF: delete all browsing data on shutdown
user_pref("privacy.sanitize.sanitizeOnShutdown", true);
user_pref("privacy.clearOnShutdown_v2.cache", true);
user_pref("privacy.clearOnShutdown_v2.cookiesAndStorage", true);
user_pref("privacy.clearOnShutdown_v2.browsingHistoryAndDownloads", true);
user_pref("privacy.clearOnShutdown_v2.downloads", true); // [HIDDEN]
user_pref("privacy.clearOnShutdown_v2.formdata", true);

// PREF: after crashes or restarts, do not save extra session data
// such as form content, scrollbar positions, and POST data
user_pref("browser.sessionstore.privacy_level", 2);

// PREF: re-enable search and form history
// This is trivial if you're sanitizing after every session.
user_pref("browser.formfill.enable", true);
```

#### Option 2: Clear only cookies and cache on shutdown
This option allows you to *retain site history* and restore [previously opened tabs](https://support.mozilla.org/en-US/kb/how-do-i-restore-my-tabs-last-time#w_restore-the-previous-session-every-time-you-open-firefox) (optional).
* `☰` *→ Settings → Privacy & Security → Cookies and Site Data → Delete cookies and site data when Firefox is closed*
```javascript
// PREF: delete cookies, cache, and site data on shutdown
user_pref("privacy.sanitize.sanitizeOnShutdown", true);
user_pref("privacy.clearOnShutdown_v2.browsingHistoryAndDownloads", false); // Browsing & download history
user_pref("privacy.clearOnShutdown_v2.cookiesAndStorage", true); // Cookies and site data
user_pref("privacy.clearOnShutdown_v2.cache", true); // Temporary cached files and pages
user_pref("privacy.clearOnShutdown_v2.formdata", true); // Saved form info
```

#### Allow exceptions
For Option 2, you can create exceptions to stay logged in to some sites between sessions.
* `☰` *→ Settings → Privacy & Security → Cookies and Site Data → Manage Exceptions*

***

### Service Workers

> [!WARNING]
> Disabling service workers will breaks some sites, even outside of the functionality described below. We do not recommended disabling service workers on profiles where you do more than just casual browsing.

Service workers are JavaScript files that act as proxies between your browser and a website's server. Service workers cache a page's content so return visits load a few milliseconds faster. They also allow you to browse a site offline.

Service workers let sites send you [push notifications](https://support.mozilla.org/kb/push-notifications-firefox#w_how-do-i-stop-firefox-asking-me-to-allow-notifications) after you close the tab, which Betterfox [blocks](https://github.com/yokoffing/Betterfox/blob/392c62a03c0d63e323a9aae55bc9aff87454db16/Securefox.js#L1461-L1467) by default. They also keep running after you close the tab and stay in contact with the server. Reddit, for example, uses them to cache notifications and track how you interact with them. You can review your own at `about:serviceworkers`.

So why disable them? Service workers phone home to sites you've already closed, and once you close a tab you probably don't want that site pinging you anyway.

Service workers enhance a site rather than replace its core features, so if your browser doesn't support them, the site still works normally. On the very first visit to a web page that installs a new service worker, the initial visit to a page provides its baseline functionality while the service worker downloads. After a service worker is installed and activated, it controls the page to offer improved reliability and speed. (See [here](https://developer.chrome.com/docs/workbox/service-worker-overview/) and [here](https://firefox-source-docs.mozilla.org/devtools-user/application/service_workers/index.html)).

#### Option 1: Private Browsing only
There are cases where developers [want](https://bugzilla.mozilla.org/show_bug.cgi?id=1320796) the service workers API in private browsing windows.
```javascript
// PREF: disable service workers in Private Browsing windows
user_pref("dom.serviceWorkers.privateBrowsing.enabled", false);
```

#### Option 2: Normal and Private Browsing

```javascript
// PREF: disable service workers
// This will break push notifications (blocked in Betterfox by default).
user_pref("dom.serviceWorkers.enabled", false);
user_pref("dom.serviceWorkers.privateBrowsing.enabled", false);
```

#### Option 3: Adblock
You can use adblock rules to customize an allowlist and denylist with uBlock Origin.

```adblock
! Block service workers
*$csp=worker-src 'none'
! Exceptions (allowlist):
@@||outlook.office.com^$csp=worker-src 'none'
@@||cloud.microsoft^$csp=worker-src 'none'
! @@||github.com^$csp=worker-src 'none'
! @@||reddit.com^$csp=worker-src 'none'
! @@||tiktok.com^$csp=worker-src 'none'
```

***

### Storage Access Heuristics
For web compatibility reasons, Firefox will dynamically grant unpartitioned access to third-party cookies for 30 days in certain scenarios which require user interaction. For example, if you click a **Log in with SSO** button on a website (e.g., Log in with Facebook, Continue with Google), Firefox will grant the SSO provider storage access to the website you clicked that button on for 30 days.

#### Option 1
This option works well if you rarely use SSO logins and if Firefox grants websites access that they don't need.

```javascript
// PREF: restrict dynamic storage access
user_pref("privacy.restrict3rdpartystorage.heuristic.navigation", false);
user_pref("privacy.restrict3rdpartystorage.heuristic.opened_window_after_interaction", false);
```

#### Option 2
You can go even further by disabling web compatibility functionality entirely, which will disable the two dynamic heuristics above, [SmartBlock](https://blog.mozilla.org/security/2021/07/13/smartblock-v2/), and manual anti-tracking exceptions made by Mozilla for some websites, but we do not recommend doing so because this will cause significant website breakage with little privacy gain compared to Mozilla’s dynamic approach.

```javascript
// PREF: disable all web compat
user_pref("privacy.antitracking.enableWebcompat", false);
```

***

### JavaScript Optimization

> [!WARNING]
> You may experience site issues with the options below.

#### How compiler optimization works
Browsers use a tiered system to process JavaScript:

1. **Interpreter**: reads the code line-by-line. This method works safely but runs slowly.
2. **Baseline JIT (Just-In-Time)**: Compiles code that runs frequently into simple code.
3. **Optimizing Compiler**: Aggressively improves code performance, but creates a large area for attackers to exploit. [Nearly](https://microsoftedge.github.io/edgevr/posts/Super-Duper-Secure-Mode/#:~:text=roughly%2045%25%20of%20CVEs%20issued%20for%20V8%20were%20related%20to%20the%20JIT%20engine) [half](https://security.googleblog.com/2025/07/advancing-protection-in-chrome-on.html#:~:text=Of%20all%20the%20patched%20security%20bugs%20in%20V8%20with%20known%20exploitation%2C%20disabling%20the%20optimizers%20would%20have%20mitigated%20~50%25) of all patched bugs in the V8 engine stem from this [optimization tier](https://www.zellic.io/blog/pwning-v8ctf/#v8-and-just-in-time-compilation).

#### Option 1: Disable compiler optimization

Choosing this option is like disabling [JavaScript optimization](https://windowsreport.com/google-chrome-v8-security-setting/) in Chrome. Chrome turns off the optimizing compilers (Maglev and Turbofan) but keeps the interpreter (Ignition) and baseline compiler (Sparkplug). By doing this, you trade a small amount of speed to eliminate nearly [50%](https://microsoftedge.github.io/edgevr/posts/Super-Duper-Secure-Mode/#is-jit-worth-it) of V8 security bugs, and you will rarely notice a drop in real-world performance. Browser security improves without breaking most websites.

One downside to this approach is that browser benchmarks like Speedometer will show a performance hit with the optimizing compiler disabled. But remember: "Peak optimized code performance is not always correlated to [real-world performance](https://v8.dev/blog/real-world-performance), and in many situations embedders can maintain reasonable performance even in JIT-less mode" ([v8.dev](https://v8.dev/blog/jitless#:~:text=This,mode)).

The optimizing compiler is like driving a 500-horsepower (HP) sports car to work: the additional HP rarely shortens your daily commute. You're trading peak *theoretical* speed for a much smaller attack surface.

```javascript
// PREF: disable JIT optimization
// This removes most of the attack surface while keeping JIT compilation.
user_pref("javascript.options.ion", false);
user_pref("javascript.options.wasm_optimizingjit", false);
```

#### Option 2: Disable JIT
The prefs below are the equivalent to running Chrome with the `--jitless` flag and using [Enhanced Security](https://support.microsoft.com/microsoft-edge/enhance-your-security-on-the-web-with-microsoft-edge-b8199f13-b21b-4a08-a806-daed31a1929d) in Edge.

However, unlike Edge and Chrome, there are no per-site exceptions. It's all or nothing.

This option is the most secure of the two, but expect site issues.

```javascript
// PREF: disable JIT compliation
// WARNING: Some sites may malfunction.
user_pref("javascript.options.ion", false);
user_pref("javascript.options.baselinejit", false);
user_pref("javascript.options.wasm_optimizingjit", false);
```

***

### Disable DRM
Digital Rights Management (DRM) prevents users from copying, sharing, or changing content they bought, even for their own use. It also allows browsers to communicate to outside servers to check licenses and rights, which can share data about what users do and watch.

Privacy advocates often dislike DRM because it restricts what users can do with their devices and limits fair use rights.

> [!WARNING]
> Disabling DRM will prevent most popular streaming platforms from functioning properly. Spotify, Apple Music, Netflix, Amazon Prime, Hulu, HBO, Disney+, Showtime, Starz, DirectTV, and other streaming services will not work with DRM disabled.

You can confirm if Encrypted Media Extension (EME) is disabled by going [here](https://bitmovin.com/demos/drm).

```javascript
// PREF: disable all DRM content
user_pref("media.eme.enabled", false);

// PREF: hide the UI setting
// This also disables the DRM prompt while browsing.
user_pref("browser.eme.ui.enabled", false);
```

***

### Captive portal detection
Captive portals allow you to connect to public Wi-Fi by redirecting to login pages (think hotels, airports, etc.). You can safely disable Mozilla's [captive portal detection](https://support.mozilla.org/en-US/kb/captive-portal) on most **desktop** computers. 

If you disable captive portals on a **mobile** device, then you'll need a separate browser to connect to the internet on public Wi-Fi and some [company networks](https://github.com/yokoffing/Betterfox/discussions/377).

```javascript
// PREF: disable captive portal detection
// [WARNING] Do NOT use for mobile devices!
user_pref("captivedetect.canonicalURL", ""); 
user_pref("network.captive-portal-service.enabled", false); 
user_pref("network.connectivity-service.enabled", false); 
```

***

### Fingerprinting
Fingerprinting is a high [threat model](https://thenewoil.org/en/guides/prologue/threat-model/) issue that is only [addressed](https://github.com/arkenfox/user.js/wiki/3.3-Overrides-%5BTo-RFP-or-Not%5D#-fingerprinting) reasonably by Tor.<sup>[1](https://youtu.be/5NrbdO4yWek?t=4334)</sup> Please use the [Tor Browser](https://www.torproject.org) if your context calls for **anonymity** and not just reasonable **privacy**.<sup>^[*what's the difference?*](https://thenewoil.org/en/guides/prologue/secprivanon/)</sup>

Betterfox aims to mitigate real-world tracking rather than advanced fingerprinting, which only Tor Browser and Mullvad Browser can effectively counter. While Firefox's Fingerprinting Protection (FPP) feature helps randomize some fingerprinting vectors, users may still have unique fingerprints. (It doesn't matter if you change a few preferences because [you are already unique](https://github.com/arkenfox/user.js/wiki/3.3-Overrides-%5BTo-RFP-or-Not%5D#-fingerprinting).) And while Betterfox strives to provide a seamless browsing experience, occasional site glitches may occur due to Betterfox settings, Firefox itself, or adblock filters. In such cases, using a secondary browser is recommended.

Most of our security and privacy tweaks come from AF. Just like that project, Betterfox usually focuses on [state](https://developer.mozilla.org/en-US/docs/Web/Privacy/State_Partitioning) and other cross-origin linkability mechanisms like navigational tracking. **State** means client-side data stored on disk or memory, such as the items listed [here](https://privacycg.github.io/storage-partitioning/). We also encourage you to read AF's [explainer](https://github.com/arkenfox/user.js/wiki/3.3-Overrides-%5BTo-RFP-or-Not%5D#-fingerprinting) on RFP and fingerprinting.

By default, Firefox blocks [known fingerprinters](https://blog.mozilla.org/security/2020/01/07/firefox-72-fingerprinting/); and as of v.119, ETP Strict also blocks [suspected fingerprinters](https://support.mozilla.org/en-US/kb/firefox-protection-against-fingerprinting). Betterfox does not enable [additional protection](https://support.mozilla.org/en-US/kb/firefox-protection-against-fingerprinting) known as `privacy.resistFingerprinting` (RFP). You can read why [here](https://old.reddit.com/r/firefox/comments/wuqpgi/are_there_any_aboutconfig_tweaks_to_get_smooth/ile3whx/?context=3).