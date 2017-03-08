## Goals

Like [Chrome](https://groups.google.com/a/chromium.org/forum/#!topic/chromium-dev/0wWoRRhTA_E%5B1-25%5D), our goal is to help move the web platform towards HTML5 instead of Flash as fast as possible. We tried not supporting Flash, but it turns out a lot of popular sites [don't work](https://github.com/brave/browser-laptop/wiki/Flash-and-Other-Non-Supported-Plugin-Sites-(Video-and-Non-Video)). In Brave 0.11+, Flash content will be supported but only in click-to-play (CtP) mode and not bundled/installed by default.

## Proposal

### 1. Pretend Flash isn't installed in order to trigger HTML5 fallback. (MERGED)

Like Chrome plans to do, we will stub `navigator.plugins[]` and `navigator.mimeTypes[]` to pretend that Flash isn't installed so the site loads any available HTML5 fallback.

### 2. Click to play (MERGED)

All Flash content is click-to-play by default, and CtP approvals last for a maximum of 7 days before the user has to CtP again.

Visible Flash object elements above a certain size are replaced with a CtP placeholder in the DOM. When the placeholder is right-clicked, the user can choose either 'Allow this time' (allows Flash from the top-level origin to run until the tab is closed or navigated to a different top-level origin) or 'Allow persistently' (allows Flash on the top-level origin for the next week).

In the future we may allow Flash to be whitelisted on a per-object or a per-resource-origin level. 

### 3. Handle Flash installer redirects (MERGED)

Some sites like Pandora will auto-redirect the user to the Flash installer page once they detect that Flash isn't installed, ex: via `'flash' in navigator.plugins`. For users who already have Flash installed, we can intercept the request to `get.adobe.com/flashplayer` and instead show a notification bar asking the user for permission to run Flash on Site X. Clicking `Allow` from the notification bar will whitelist all Flash on the site temporarily. 

### 4. Handle Non-visible Flash objects (IMPLEMENTED)

Some sites use invisible or very-small Flash objects, ex: for copying to clipboard or audio. In this case, it is not practical to show a placeholder. We can either ignore these for now until there are sufficient support complaints or we can show a notification bar to allow all Flash on the site when there is at least 1 non-visible Flash object on the page.

Related issue: https://github.com/brave/browser-laptop/issues/2615
PR: https://github.com/brave/browser-laptop/pull/7528

### 5. Removing entries from the Flash whitelist (MERGED)

If someone wants to un-whitelist sites before the 1-week expiration period, they can do so via the Site Exceptions dialog in `about:preferences#security`. 

### 6. Have an about:preferences option to disable Flash entirely (MERGED)

There should be an option in `about:preferences#security` to disable Flash integration entirely (so `flash.init()` will not be called). Flash is currently default off.

## Troubleshooting Flash issues

If Flash isn't working on a site, check the following before opening an issue:

1. Did you go to https://get.adobe.com/flashplayer in Brave to install Flash? Even if Flash has been installed before, it may not be the version that is required for Brave.
2. Is Flash enabled in Preferences > Plugins (about:preferences#plugins) in Brave?
3. If a site still thinks Flash isn't installed and displays a link for you to install Flash, click the link. Brave should detect this and show a notification asking whether you want to run Flash on the site.
4. If all else fails, click the Brave icon in the top right and turn Shields off.

If Brave does not detect your Flash installation on Linux:

1. Create `/usr/lib/pepperflashplugin-nonfree/` if it doesn't already exist.
2. In it, copy `libpepflashplayer.so` and `manifest.json` from a working Chrome/chromium profile directory.

To check if Flash is installed and enabled:

1. Go to homestarrunner.com.
2. You should see a placeholder telling you to right-click to run Flash.