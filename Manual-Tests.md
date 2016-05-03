# Manual Tests Template

Copy this to a new issue on each release.

## About pages

1. [ ] Test that about:bookmarks loads bookmarks
2. [ ] Test that about:downloads loads downloads
3. [ ] Test that about:preferences changing a preference takes effect right away
4. [ ] Test that about:preferences language change takes effect on re-start
5. [ ] Test that about:passwords loads

## Site hacks

1. [ ] Test twitch.tv sub-page loads a video and you can play it

## Downloads

1. [ ] Test downloading a file works and that all actions on the download item works.

## Zoom

1. [ ] Test zoom in / out shortcut works
2. [ ] Test hamburger menu zooms.
3. [ ] Test zoom saved when you close the browser and restore on a single site.
3. [ ] Test zoom saved when you navigate within a single origin site.

## Bookmarks

1. [ ] Test that creating a bookmark on the bookmarks toolbar works
2. [ ] Test that creating a bookmark folder on the bookmarks toolbar works
3. [ ] Test that moving a bookmark into a folder by drag and drop on the bookmarks folder works


## Session storage

1. [ ] Temporarily move away your ~/Library/Application\ Support/Brave/session-store-1 and test that clean session storage works. (%appdata%\Brave in Windows, ./config/brave in Ubuntu)
2. [ ] Make sure that data from the last version appears in the new version OK.

## Bravery settings

1. [ ] Check that HTTPS Everywhere works by loading http://apple.com
2. [ ] Check that ad replacement works on http://slashdot.org
3. [ ] Check that toggling to blocking and allow ads works as expected.

## Per release specialty tests

1. [ ] Test each item in release notes for the release that's going out.

## Content tests

1. [ ] Load twitter and click on a tweet so the popup div shows.   Click to dismiss and repeat with another div. Make sure it shows.
2. [ ] Go to brianbondy.com and click on the twitter icon on the top right. Test that context menus work in the new twitter tab.
3. [ ] Go to http://www.bennish.net/web-notifications.html and test that clicking on 'Show' pops up a notification asking for permission. Make sure that clicking 'Deny' leads to no notifications being shown.
4. [ ] Go to https://trac.torproject.org/projects/tor/login and make sure that the password can be saved. Make sure the saved password shows up in `about:passwords`.

## Update tests

1. [ ] Test that updating on Windows 32-bit works before sending the update up by using BRAVE_UPDATE_VERSION
2. [ ] Test that updating on Windows 64-bit works before sending the update up by using BRAVE_UPDATE_VERSION
3. [ ] Test that updating on OS X works before sending the update up by using BRAVE_UPDATE_VERSION
4. [ ] Test that Ubuntu .deb installs and updates
5. [ ] Test that Fedora .rpm installs and updates

# Security

1. [ ] Test that clicking through a cert error in badssl.com works.
2. [ ] Test that Safe Browsing works (excellentmovies.net)