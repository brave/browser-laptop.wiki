**Warning:** enabling browser fingerprinting defense might break some sites.

## Intro

Brave includes best-effort defense against [browser fingerprinting](https://www.torproject.org/projects/torbrowser/design/#fingerprinting-linkability). Broadly speaking, browser fingerprinting is the detection of browser and operating system features that differ between users for the purpose of invisibly (and non-consensually) identifying users and tracking them across the web. Although fingerprinting attacks will always be possible, it is worthwhile for us to make these attacks as slow / costly / difficult as possible.

Because most browser fingerprinting defense requires disabling web features that are required for many sites to work properly, it is implemented as off-by-default for now (can be turned on in `about:preferences` globally, or on a per-site basis in the Bravery panel). We will consider turning it on-by-default when we have fingerprinting detection heuristics with a sufficiently-low false positive rate.

## Fingerprinting methods blocked in Fingerprinting Protection Mode

* [Canvas fingerprinting](https://www.browserleaks.com/canvas): it should report a fixed value on tests like panopticlick
* [WebGL fingerprinting](https://amiunique.org/faq): it should report as undefined on tests like panopticlick
* [AudioContext fingerprinting](https://audiofingerprint.openwpm.com/)
* [WebRTC IP leakage](https://github.com/brave/browser-laptop/issues/260)
* [Battery Status fingerprinting](https://github.com/brave/browser-laptop/issues/1885) (disabled in general, not just when FP mode is turned on)

## How to check that it's working

See https://github.com/brave/browser-laptop/wiki/End-User-FAQ#how-do-i-turn-on-browser-fingerprinting-protection-and-make-sure-that-its-working.

## TODO

* [Double-key HSTS/HPKP](https://trac.torproject.org/projects/tor/ticket/6458) (and cookies/localstorage)?
* Decrease JS timer resolution
* Differentiate between 3rd party and 1st party fingerprinting vectors. (We can be less strict about blocking 1st party fingerprinting for people who have 1st party cookies enabled anyway.)

## Further reading
* [W3C note in progress on browser fingerprinting](https://w3c.github.io/fingerprinting-guidance/)
* [Chromium security page on client-identification mechanisms](https://sites.google.com/a/chromium.org/dev/Home/chromium-security/client-identification-mechanisms)
* [Recent study on fingerprinting methods observed in the wild](http://randomwalker.info/publications/OpenWPM_1_million_site_tracking_measurement.pdf)