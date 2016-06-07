## Goals

Like [Chrome](https://groups.google.com/a/chromium.org/forum/#!topic/chromium-dev/0wWoRRhTA_E%5B1-25%5D), our goal is to help move the web platform towards HTML5 instead of Flash as fast as possible. We tried not supporting Flash, but it turns out a lot of popular sites [don't work](https://github.com/brave/browser-laptop/wiki/Flash-and-Other-Non-Supported-Plugin-Sites-(Video-and-Non-Video)). In Brave 0.11, Flash content will be supported but only in click-to-play (CtP) mode.

## Proposal
1. All Flash content is click-to-play by default.
2. Flash object elements are replaced with a CtP panel in the DOM. When the panel is right-clicked, the user can choose either 'Allow this time' (allows Flash from the object's origin to run until the tab is closed or navigated to a different top-level origin) or 'Allow for 1 week' (allows Flash from the object's origin to run on the top-level origin for 1 week). 
3. If the user allows flash by CtP on a Flash object element, then the whitelisting applies to all Flash objects from the same origin on the page. Flash from other sources is still blocked. Ex: if someone visits www.yahoo.com and right clicks to allow a Flash object loaded from video-cdn.com, then a Flash ad on the page from ads.yahoo.com is still blocked.