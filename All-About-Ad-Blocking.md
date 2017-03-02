# All About Ad Blocking
**Brave Shields** are used within the Brave Browser for blocking ads, offering tracking protection and other enhanced privacy features. Brave Shields are enabled by default when users install the Brave Browser, allowing for an ad-free experience with protection from 3rd party tracking. Users can also choose to use enhance or disable Brave Shield settings for individual sites, or for all sites in the browser.

* [How ads are blocked in Brave](https://github.com/brave/browser-laptop/wiki/All-About-Ad-Blocking#how-ads-are-blocked-in-brave)
* [Using Brave Shields for ad blocking and tracking protection in the Brave Browser](https://github.com/brave/browser-laptop/wiki/All-About-Ad-Blocking#using-brave-shields-for-ad-blocking-and-tracking-protection-in-the-brave-browser)
* [Reporting an ad that displays with Brave Shields enabled](https://github.com/brave/browser-laptop/wiki/All-About-Ad-Blocking#reporting-an-ad-that-displays-with-brave-shields-enabled) 
* [Suggestions if Brave Shields prevent content from displaying](https://github.com/brave/browser-laptop/wiki/All-About-Ad-Blocking#suggestions-if-ad-blocking-prevents-content-from-displaying) 
* [Why ads that were previously blocked are now displaying](https://github.com/brave/browser-laptop/wiki/All-About-Ad-Blocking#why-ads-that-were-previously-blocked-are-now-displaying)
* [Want to help Brave hunt and resolve ad issues?](https://github.com/brave/browser-laptop/wiki/All-About-Ad-Blocking#want-to-help-brave-hunt-and-resolve-ad-issues)

## How ads are blocked in Brave 
* Brave blocks 3rd party ads using filters from the AdBlock Easylist and uBlock Origin filter lists, using the `brave/adblock` blocking engine.
* The `brave/tracking-protection` engine uses the Disconnect.me tracking protection list. 
* Brave applies custom blocking rules and site hacks when needed.
* As a standard practice, Brave doesn't use CSS blocking rules to hide DOM elements.  

### Brave Shields in Github
[**brave/adblock-lists**](https://github.com/brave/adblock-lists)
* Maintains adblock lists that Brave uses.
* Additional blocking rules can be submitted and merged [here](https://github.com/brave/adblock-lists/blob/master/brave-unbreak.txt) using AdBlock EasyList filter syntax.
* Enter `about:adblock` into the URL bar in Brave to test custom filter rules.

[**brave/adblock**](https://github.com/brave/ad-block)
* Ad blocking engine used in the Brave browser for ABP filter syntax based lists like EasyList.

[**brave/tracking-protection**](https://github.com/brave/tracking-protection)
* Tracking protection engine used in the Brave browser for lists like disconnect.me.

[**siteHacks**](https://github.com/brave/browser-laptop/blob/master/js/data/siteHacks.js)
* Site-level blocking measures for issues that require custom blocking.
* Typically reserved for cases when standard blocking engines are unable to resolve. 

## Using Brave Shields for ad blocking and tracking protection in the Brave Browser
### Brave Shields are enabled by default.
* Brave users have ad blocking and 3rd party tracking protection enabled when Brave is installed. 
* There are no small check boxes to uncheck to disable "non-intrusive" or "acceptable" ads. 
* Users can choose the enhance or disable Brave Shield settings for individual sites, or for all sites in the browser. 

### Controlling Brave Shields settings for all sites
* Click to expand the main browser menu.
* Click to select the `Settings...` option. 
* This will open the General settings panel. Click to select the `Shields` settings option from the vertical menu on the left side of the window. 
* The Shields settings panel contains the controls that allow users to customize Brave Shields settings for all sites.  

### Controlling Brave Shields settings for individual websites
* Click on the Brave Lion icon to expand the Site Shields settings panel. 
* The Site shields settings panel also displays counts for ad blocking, trackers blocked and https upgrades.
* There is an Advanced settings option that can be expanded at the bottom of the Sites shields settings panel for enhanced Fingerprinting Protection, and options for blocking scripts, phishing/malware and controlling HTTPS Everywhere upgrades.  


## Reporting an ad that displays with Brave Shields enabled



## Suggestions if ad blocking prevents content from displaying 


## Why ads that were previously blocked are now displaying


## Want to help Brave hunt and resolve ad issues?