*This entry is deprecated in favor of https://github.com/brave/qa-resources*

<!--
# Manual Tests Template

Copy this to a new issue on each release.
The tests should run for macOS, Windows x64, Windows ia32, and a Linux distro for each release. 

## Installer
1. [ ] Verify the installer size is close to the size of last release
2. [ ] Check setup signature 
    - [ ]  OS X: Run `spctl --assess --verbose /Applications/Brave.app/` in terminal and check if it returns `accepted`
    - [ ]  Windows : Right click on the setup file -> Properties -> Digital Signatures tab and double click on the signature.  Make sure it says "The digital signature is OK" in the popup window.
3. [ ] Verify muon version in about:brave matches with latest commit of muon -> https://github.com/brave/muon/commits/master (Check for the latest commit with contains `Bump vX.XX.X`)

# General Regression Test

## Data

1. [ ] Make sure that data from the last version appears in the new version OK
2. [ ] Test that the previous version's cookies are preserved in the next version

## About pages

1. [ ] Test that about:adblock loads
2. [ ] Test that about:autofill loads
3. [ ] Test that about:bookmarks loads bookmarks
4. [ ] Test that about:downloads loads downloads
5. [ ] Test that about:extensions loads
6. [ ] Test that about:history loads history
7. [ ] Test that about:passwords loads
8. [ ] Test that about:styles loads
9. [ ] Test that about:preferences changing a preference takes effect right away
10. [ ] Test that about:preferences language change takes effect on re-start
11. [ ] Test that about.com without the http protocol is loaded from URL bar

## Bookmarks

1. [ ] Test that creating a bookmark on the bookmarks toolbar works
2. [ ] Test that creating a bookmark folder on the bookmarks toolbar works
3. [ ] Test that moving a bookmark into a folder by drag and drop on the bookmarks folder works
4. [ ] Test that clicking a bookmark in the toolbar loads the bookmark.
5. [ ] Test that clicking a bookmark in a bookmark toolbar folder loads the bookmark.

## Right Click Context menus
1. [ ] Make sure right click menu items in the URL bar work
2. [ ] Make sure right click menu items on content work with no selected text
3. [ ] Make sure right click menu items on content work with selected text
4. [ ] Make sure right click menu items on content work inside an editable control on `about:styles` (input, textarea, or content-editable)

## Find on page

1. [ ] Ensure search box is shown with shortcut
2. [ ] Test successful find
3. [ ] Test forward and backward find navigation
4. [ ] Test failed find shows 0 results
5. [ ] Test match case find

## Geolocation

1. [ ] Verify user location is shown when `Show my location` button is clicked on https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/Using_geolocation 

## Site hacks

1. [ ] Test https://www.twitch.tv/adobe sub-page loads a video and you can play it

## Downloads

1. [ ] Test downloading a file works and that all actions(Cancel, Restart, Copy Download Link, Pause, Delete) on the download item works.

## Fullscreen

1. [ ] Test that entering full screen window works View -> Toggle Full Screen. And exit back (Not Esc).
2. [ ] Test that entering HTML5 full screen works. And Esc to go back. (youtube.com)

## Tabs and Pinning

1. [ ] Test that tabs are pinnable
2. [ ] Test that tabs are unpinnable
3. [ ] Test that tabs are draggable to within the same tabset(shown when tabs goes beyond 20 tabs)
4. [ ] Test that tabs are draggable into different tabset shown above the tabs bar

## Zoom

1. [ ] Test zoom in / out shortcut works
2. [ ] Verify the zoom buttons works fine on the kabob menu(three ellipses button on the far end of the tabs bar)
3. [ ] Verify changed zoomed level is retained for a website even when browser is closed and reopened
4. [ ] Visit a site and change zoom level, navigate to different links in the same site and verify zoom level is retained
5. [ ] Visit a site and change zoom level, open a new site in the same tab and verify the zoom is reset to default value for the new site

## Autofill tests
1. [ ] Verify autofill data is shown and populated on http://www.roboform.com/filling-test-all-fields

## Bravery settings

1. [ ] Check that HTTPS Everywhere works by loading http://www.apple.com
2. [ ] Turning HTTPS Everywhere off and shields off both disable the redirect to https://www.apple.com
3. [ ] Check that ad replacement works on http://slashdot.org
4. [ ] Check that disbabling adblock works as expected
5. [ ] Test that clicking through a cert error in https://badssl.com/ works
6. [ ] Test that Safe Browsing works (http://downloadme.org/)
7. [ ] Turning Safe Browsing off(Block phishing/malware switch) and shields off both disable safe browsing for http://downloadme.org/
8. [ ] Visit https://brianbondy.com/ and then turn on script blocking, page should load. Allow it from the script blocking UI in the URL bar and page should load
9. [ ] Test that about:preferences default Bravery settings take effect on pages with no site settings (Enable block script and visit https://brianbondy.com/ and page should not load)
10. [ ] Test that turning on fingerprinting protection in about:preferences shows 3 fingerprints blocked at https://jsfiddle.net/bkf50r8v/13/. Test that turning it off in the Bravery menu shows 0 fingerprints blocked
11. [ ] Test that 3rd party storage results are blank at https://jsfiddle.net/7ke9r14a/9/ when 3rd party cookies are blocked and not blank when 3rd party cookies are unblocked.
12. [ ] Test that audio fingerprint is blocked at https://audiofingerprint.openwpm.com/ when fingerprinting protection is on (Audio graph should not be shown under visualization and Canvas font detection should be empty)

## Content tests

1. [ ] Go to https://brianbondy.com/ and click on the twitter icon on the top right. Test that context menus work in the new twitter tab.
2. [ ] Load twitter and click on a tweet so the popup div shows.   Click to dismiss and repeat with another div. Make sure it shows.
3. [ ] Go to http://www.bennish.net/web-notifications.html and test that clicking on 'Show' pops up a notification asking for permission. Make sure that clicking 'Deny' leads to no notifications being shown.
4. [ ] Go to https://trac.torproject.org/projects/tor/login and make sure that the password can be saved. Make sure the saved password shows up in `about:passwords`. Then reload https://trac.torproject.org/projects/tor/login and make sure the password is autofilled.
5. [ ] Open a github issue and type some misspellings, make sure they are underlined.
6. [ ] Make sure that right clicking on a word with suggestions gives a suggestion and that clicking on the suggestion replaces the text.
7. [ ] Make sure that Command + Click (Control + Click on Windows, Control + Click on Linux) on a link opens a new tab but does NOT switch to it.  Click on it and make sure it is already loaded.
8. [ ] Open an email on http://mail.google.com/ or inbox.google.com and click on a link. Make sure it works.
9. [ ] Test that PDF is loaded at http://www.orimi.com/pdf-test.pdf
10. [ ] Test that https://mixed-script.badssl.com/ shows up as grey not red (no mixed content scripts are run)
    - [ ] Click on the padlock icon and click on `Load Unsafe Script` shows the page in red
    - [ ] Click on the padlock icon and click on `Stop Loading Unsafe Script` page should change back to grey 

## Flash tests
1. [ ] Turn on Flash in about:preferences#plugins. Test that clicking on 'Install Flash' banner on myspace.com shows a notification to allow Flash and that the banner disappears when 'Allow' is clicked.
2. [ ] Turn off flash in about:preferences#plugins, visit http://www.homestarrunner.com and check if the flash placeholder is seen. Right click on the placeholder should show `Enable flash in preferences` message
3. [ ] Turn on flash in about:preferences#plugins, visit http://www.homestarrunner.com, right click on placeholder should show `Allow once` and `Allow for 1 week` options

## Ledger 

##### Ledger files can be found in the following location
#####   - OS X  (`~/Library/Application\ Support/Brave/`)
#####   - Windows (`%appdata%/brave`)
#####   - Linux (`/.config/brave/`)
1. [ ] Use VPN to connect to US region, create a wallet with a value other than $5 selected in the monthly budget dropdown. Click on the 'Add Funds' button and verify the transaction fails
2. [ ] Enable payments and verify the following files are created 
    - `ledger-state.json` 
    - `ledger-synopsis.json` 
    - `ledgder-publishers.json` 
    - `ledger-scores.json` 
    - [ ] Close browser and delete all `ledger-*.json` files from the brave folder mentioned above. Reopen the browser and go to the Payments tab in about:preferences, enable payments, click on `create wallet`. Check that the `add funds` button appears after a wallet is created.
3. [ ] Click on `add funds` and verify that adding funds through Coinbase increases the account balance.
4. [ ] Repeat the step above but add funds by scanning the QR code in a mobile bitcoin app instead of through Coinbase.
5. [ ] Visit nytimes.com for a few seconds and make sure it shows up in the Payments table.
6. [ ] Enable payments in about:preferences#payments. Open a new tab and visit https://jsfiddle.net/LnwtLckc/5/ and click the register button. In the Payments tab, click `add funds`. Verify that the `transfer funds` button is visible and that clicking on `transfer funds` opens a jsfiddle URL in a new tab
7. [ ] Go to https://jsfiddle.net/LnwtLckc/5/ and click `unregister`. Verify that the `transfer funds` button no longer appears in the `add funds` modal
8. [ ] Check that disabling payments and enabling them again does not lose state.

## Sync
1. [ ] Verify you are able to sync two devices using the secret code
2. [ ] Visit a site on device 1 and change shield setting, ensure that the saved site preference is synced to device 2
3. [ ] Enable Browsing history sync on device 1, ensure the history is shown on device 2 
4. [ ] Import/Add bookmarks on device 1, ensure it is synced on device 2 
5. [ ] Ensure imported bookmark folder structure is maintained on device 2
6. [ ] Ensure bookmark favicons are shown after sync

## Session storage

Do not forget to make a backup of your entire `~/Library/Application\ Support/Brave` folder.

1. [ ] Temporarily move away your `~/Library/Application\ Support/Brave/session-store-1` and test that clean session storage works. (`%appdata%\Brave in Windows`, `./config/brave` in Ubuntu)
2. [ ] Test that windows and tabs restore when closed, including active tab.
3. [ ] Move away your entire `~/Library/Application\ Support/Brave` folder (`%appdata%\Brave in Windows`, `./config/brave` in Ubuntu)

## Cookie and Cache

1. [ ] Make a backup of your profile, turn on all clearing in preferences and shut down.  Make sure when you bring the browser back up everything is gone that is specified.
2. [ ] Go to http://samy.pl/evercookie/ and set an evercookie. Check that going to prefs, clearing site data and cache, and going back to the Evercookie site does not remember the old evercookie value.

## Update tests

1. [ ] Test that updating using `BRAVE_UPDATE_VERSION=0.8.3` env variable works correctly.
-->