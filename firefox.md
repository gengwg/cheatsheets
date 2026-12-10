### Disable accidental `ctrl+q`

1. Go to `about:config`
2. Set `browser.showQuitWarning = true`

### Enable Backspace

1. Go to `about:config`
2. Search for `browser:backspace_action`. Set it to `0` (from `2`).


## Add-ons

* HTTPS Everywhere 
* uBlock Origin
* Privacy Badger
* FoxyProxy
* DarkReader

## Tips 

### Opening web browser tabs next to current

1. Go to `about:config`
2. Toggle the “browser.tabs.insertAfterCurrent” switch to “true” (default is “false”)
[stefanjudis](https://www.stefanjudis.com/notes/open-new-tabs-next-to-the-current-one-in-firefox/)
3. (Optional) Make sure `browser.tabs.insertRelatedAfterCurrent` is also **true** so links you open in a new tab (e.g., middle‑click) appear next to the current tab as well. [ghacks](https://www.ghacks.net/2018/05/10/open-tabs-in-firefox-to-the-right-of-the-current-tab/)
4. (Optional) `browser.tabs.insertAfterCurrentExceptPinned` to `false`, so it opens as the first tab on the right of pinned tabs.

If `browser.tabs.insertAfterCurrent` is missing in your Firefox version, you can add it manually as a new Boolean preference with that exact name and set it to true. [ghacks](https://www.ghacks.net/2018/05/10/open-tabs-in-firefox-to-the-right-of-the-current-tab/)

To quickly switch between current/previous tabs, `ctrl + tab`.

### disable Sponsored shortcuts altogether.

1. Click the `menu` Button and select `Settings`.
2. Select the `Home` Panel.
3. In the `Firefox Home Content` section, unselect `Sponsored shortcuts`.

### View Certificate Authorities' Certificates

'Settings' --> 'Privacy & Security' --> 'Security' --> 'View Certificates' --> 'Authorities'

![](images/firefox/ca.png)

### Only show Bookmarks Toolbar on new tab.

2. Click on the three horizontal lines (menu) in the top right corner.
3. Go to "Bookmarks" > "Show Bookmarks Toolbar". This will toggle the bookmarks bar to be always shown or hidden.
4. Right-click on the bookmarks bar.
5. Click on "Bookmarks Toolbar" is checked to keep it visible.
6. Check "Only show on new tab".

### Restore address bar automatically select the top URL suggestion

To restore Firefox's address bar behavior so it automatically selects the top URL suggestion without needing arrow keys, follow these steps:

- Type `about:config` in the address bar and press **Enter**.
- Search for `browser.urlbar.autoFill`.
 * Ensure its value is **`true`** (double-click to toggle if needed).
- Also verify these related settings:
 * `browser.urlbar.suggest.history` → **`true`**
 * `browser.urlbar.suggest.bookmarks` → **`true`**

### Web app stuck on the loading skeleton (e.g. Notion)

If a site loads fine in a private window but hangs on grey placeholder bars in a normal one, its stored site data (cache, IndexedDB, local file storage) is stale or corrupt.

1. Click the shield icon left of the URL > **Clear cookies and site data…**, or go to `about:preferences#privacy` > **Cookies and Site Data** > **Manage Data…**, search the domain, **Remove All Shown**.
2. Reload and log in again.

The site may switch back to its default language afterwards; reset it in the app's settings. If clearing data doesn't help, disable the ad blocker for that site.
