## Goals

Like [Chrome](https://groups.google.com/a/chromium.org/forum/#!topic/chromium-dev/0wWoRRhTA_E%5B1-25%5D), our goal is to help move the web platform towards HTML5 instead of Flash as fast as possible. We tried not supporting Flash, but it turns out a lot of popular sites [don't work](https://github.com/brave/browser-laptop/wiki/Flash-and-Other-Non-Supported-Plugin-Sites-(Video-and-Non-Video)). In Brave 0.11, Flash content will be supported but only in click-to-play (CtP) mode.

## Proposal

### 1. Pretend Flash isn't installed in order to trigger HTML5 fallback.

Like Chrome plans to do, we will stub `navigator.plugins[]` and `navigator.mimeTypes[]` to pretend that Flash isn't installed so the site loads any available HTML5 fallback.

### 2. Click to play

All Flash content is click-to-play by default.

Visible Flash object elements above a certain size are replaced with a CtP placeholder in the DOM. When the placeholder is right-clicked, the user can choose either 'Allow this time' (allows Flash from the object's origin to run until the tab is closed or navigated to a different top-level origin) or 'Allow persistently' (allows Flash from the object's origin to run on the top-level origin every time - however, if you don't visit the top-level origin for at least a week, the permission expires and is reset).

If the user allows flash by CtP on a Flash object element, then all Flash objects from the same origin on the page are also whitelisted. Flash from other sources is still blocked. Ex: if someone visits www.yahoo.com and right clicks to allow a Flash object loaded from video-cdn.com, then a Flash ad on the page from ads.yahoo.com is still blocked but another video on www.yahoo.com from video-cdn.com will automatically be playable. The placeholder text would be something like, `Right-click to allow Flash from video-cdn.com to run on yahoo.com.`.

### 3. Handle Flash installer redirects

Some sites like Pandora will auto-redirect the user to the Flash installer page once they detect that Flash isn't installed, ex: via `'flash' in navigator.plugins`. For users who already have Flash installed, we can intercept the request to `get.adobe.com/flashplayer` and instead show a notification bar asking the user for permission to run Flash on Site X. Clicking `Allow` from the notification bar will whitelist *all* Flash on the site. 

### 4. Handle Non-visible Flash objects

Some sites use invisible or very-small Flash objects, ex: for copying to clipboard or audio. In this case, it is not practical to show a placeholder. We can either ignore these for now until there are sufficient support complaints or we can show a notification bar to allow all Flash on the site when there is at least 1 non-visible Flash object on the page.

### 5. Removing entries from the Flash whitelist

If someone wants to un-whitelist sites before the 1-week expiration period, they can do so via the Site Exceptions dialog in `about:preferences#privacy`. Removing an entry from the list will remove Flash permissions for *all* source origins on the site.

### 6. Have an about:preferences option to disable Flash entirely

There should be an option in `about:preferences#security` to disable Flash integration entirely (so `flash.init()` will not be called). Maybe this should be the default.