# Goals

Brave should include an extra-hardened mode suitable for use with Tor, providing comparable security, anonymity, and privacy guarantees to Tor Browser. 

This work is being tracked in https://github.com/orgs/brave/projects/7, so this document may be out-of-date. Unfortunately the project board is only visible to Brave employees right now.

# Running Tor as a system proxy (done)

If the user has set Tor as their system proxy, Brave will generally use Tor for network connections. The only known proxy bypass is in the Windows auto-updater (https://github.com/brave/browser-laptop/issues/2103).

# Running Tor in tabs

We are considering adding "Tor Private Browsing (TPB) mode" which will use Tor on a per-tab basis. This is distinct from the existing private browsing mode in Brave. https://github.com/brave/browser-laptop/issues/1185 links to some related issues.

## Threat model

The main benefits of per-tab Tor browsing are (1) partial defense from local network surveillance, such as by ISPs and other people on your network and (2) hiding your true IP address from websites. If your threat model requires anonymity, you should use the Tor Browser Bundle.

## Tor Private Browsing tabs desired features

* [[#13734](https://github.com/brave/browser-laptop/issues/13734)] All unencrypted (HTTP) connections are blocked by default, preventing attacks from malicious exit nodes.
* [[#13735](https://github.com/brave/browser-laptop/issues/13735)] Javascript is disabled and fingerprinting protection is enabled by default.
* [[muon#464](https://github.com/brave/muon/issues/464), [muon#473](https://github.com/brave/muon/pull/473)] Each TPB tab uses a separate Tor circuit for requests originating from the webview in the tab. Requests originating from the main process related to TPB tabs (ex: URL bar search queries, favicon fetches, maybe websocket requests) should either go through a new Tor circuit or be blocked.
* [same as private tabs] No browsing data from TPB tabs should be written to disk.
* [private tabs in a separate partition] TPB tabs should not inherit state from regular tabs or vice-versa. This includes cookies, localStorage, cache, HSTS, etc.
* Browsing in regular tabs should not be affected, performance-wise.
* [[#13736](https://github.com/brave/browser-laptop/issues/13736)] Plugins, extensions, and Brave Sync will not be runnable.

## Tor installation

[[#12934](https://github.com/brave/browser-laptop/issues/12934), [#12932](https://github.com/brave/browser-laptop/issues/12932)]
We have no plans to bundle Tor for all Brave users; therefore we need to either use an existing Tor installation or download the Tor client on-the-fly when TPB mode is first enabled.

1. Check if Tor is installed already.
2. If so, start the Tor process with a custom torrc file (so as to not interfere with existing Tor configurations).
3. Otherwise download a prebuilt Tor client binary and start it as a child process.

## Implementation notes

* Electron/Muon supports SOCKS proxy settings via this API: https://github.com/electron/electron/blob/master/docs/api/session.md#sessetproxyconfig-callback.
* [[muon#520](https://github.com/brave/muon/issues/520)] On Windows and Mac OS, Chromium uses the system TLS stack, which can lead to unexpected leaks: https://bugs.chromium.org/p/chromium/issues/detail?id=80722. On Mac, `SecTrustSetNetworkFetchAllowed` may be useful if it can be enabled on a per-process level, not so much if we have to do it for the entire Brave application.

# Feature parity with Tor Browser

These enhancements are needed to achieve feature parity with TBB.

1. https://github.com/brave/browser-laptop/issues/3826
2. improvements to fingerprinting defense (am working on compiling a list with TBB folks)
3. [[#12997](https://github.com/brave/browser-laptop/issues/12997), [#13658](https://github.com/brave/browser-laptop/issues/13658), [#13662](https://github.com/brave/browser-laptop/issues/13662)] `new identity` button that clears all browser state and establishes a new circuit
4. [this is shields?] a "security slider" for the user to pick their desired hardening level
4. [[muon#468](https://github.com/brave/muon/issues/468), [muon#473](https://github.com/brave/muon/pull/473)] prevent cross-origin identifier linkability (https://www.torproject.org/projects/torbrowser/design/#identifier-linkability)
5. [[#2103](https://github.com/brave/browser-laptop/issues/2103)] go through https://trac.torproject.org/projects/tor/wiki/doc/ImportantGoogleChromeBugs and look for bugs that affect Brave. (most do not)

# Tor FAQ

## What is Tor Private Tabs?

Brave always works to protect your privacy by blocking most of the ways you can be tracked on the Web. Private Tabs take that a step further. Brave never saves your browsing history (or cookies or other traces) in Private Tabs — much like private browsing modes in other browsers. Unlike other browsers, Brave also works to protect you _from your ISP or the sites you're visiting_. With Tor, Private Tabs ensures that someone who's watching your Internet connection (like an employer, ISP, or coffee-shop owner) can't see which sites you're visiting. Sites don't learn your IP address or location — combined with Brave's existing defenses against tracking, this makes it very difficult for a site to guess who you might be, or even tell you apart from other people using Tor Private Tabs in Brave.

Private Tabs in Brave do not provide the same degree of protection that the [Tor Browser](https://www.torproject.org/download/download-easy.html) from the Tor Project does. Brave tries to ensure that the Web stays usable when you use Tor in Private Tabs. The Tor Browser tries to ensure that there's absolutely no way for a site to piece together your activity or identity — even if that breaks a lot of sites. **If your safety or others' depends on staying anonymous online, use Tor Browser, not Brave's Tor Private Tabs.**

## What is Tor?

Tor is a system which enables anonymous communication online. Normally when you browse the web, your computer sends requests directly to the computer operating the website you're visiting, which replies straight back to you. With Tor, connections are instead sent through three intermediaries from among the thousands of relays in the Tor network. You connect to one relay, which connects to another, which connects to a third, which connects to the site you're visiting. Replies from the site are sent back along this chain.

Anyone monitoring your Internet connection no longer sees messages heading towards the sites you're visiting. Instead, they see encrypted connections to a few of the relays in the Tor network. Likewise, the sites you visit no longer see connections directly from your computer. Instead, they see a connection from one of the relays in the Tor network.

Because each relay sends and receives connections from lots of different people, even someone watching a relay wouldn't be able to tell which incoming connections and outgoing connections line up. By the time your connection has been through three Tor relays, it's hopelessly muddled, and it would be quite a feat to guess whose connections are which.
 
## Are there any down-sides to using Tor?

Because Tor connections have to go through several relays between you and the site, they're normally a little bit slower than a direct connection to the website.

Because Tor makes it really difficult to tell different people apart, some sites treat people connecting over Tor differently from people who make direct connections. These differences vary from site to site. A lot of sites will ask you to prove that you're human more often when you're using Tor. Wikipedia restricts anonymously editing articles over Tor. Some sites which are used to giving different content to people in different countries don't know what to do with Tor because there's no way to be sure where someone's coming from. Sometimes, the way that anonymous Tor users are treated can make a site very difficult to use indeed.

## Are Tor Private Tabs perfectly private?

There are some things that Tor and Private Tabs can't hide. A site always knows that _someone_ has connected; they just don't know exactly who — only that you're using Tor. But that doesn't stop you from telling a site more about yourself. If you search for a bunch of local landmarks, a site might be able to guess that you're nearby — or planning a trip. If you log in or tell a site your name then they'll know who you are, but Tor will still hide where your computer is and on what network.

Of course, Private Tabs forget your browsing history, cookies, and other info whenever you close Brave. When you open Brave again, the site won't have any cookies to tell them that you're the same person who logged in over Tor earlier. However, they'll still know that there's a Tor user and they'll probably be able to guess that you're using Brave. So if you're the only person who uses Brave's Tor Private Tabs to log into a site, they'll probably be able to guess that you're the same person even if you only log in some of the time.

Brave's Tor Private Tabs are designed to give you the best possible browsing experience while working very hard to protect your privacy. We could make it even harder for sites to track you in Tor Private Tabs, but those changes would break most websites. If most websites were broken, you probably wouldn't use Tor in Private Tabs at all. We think it's better to have a tool which still lets you browse the Web pretty normally. But if your or others' depends on staying anonymous online, you should use [Tor Browser](https://www.torproject.org/download/download-easy.html), not Brave's Tor Private Tabs.

## Can I use Private Tabs without Tor?

You can always turn Tor on or off in Private Tabs. Just click the radio button on the new tab page of a Private Tab. If you're not using Tor, anyone watching your Internet connection can tell which sites you're visiting, and sites will learn your public IP address — just like normal Web browsing.

## Why do Tor Private Tabs use DuckDuckGo for search?

Google is one of those sites which treat anonymous users differently. If you're using Tor then Google will show a lot of challenges asking you to prove that you're a human, and that makes the site much less pleasant to use. DuckDuckGo is happy to welcome anonymous users without additional challenges, and we think that's a better experience. That's the default, but you can always change this setting yourself.

## What is the Tor Browser and why would I use that instead of Brave?

The [Tor Browser](https://www.torproject.org/download/download-easy.html) is developed by the Tor Project themselves — the same people who make the Tor software and oversee the network. It is an *extremely* anonymous way to browse the Web. They make that strong anonymity guarantee by disabling all the Web technologies which can enable tracking or allow a site to circumvent the anonymity which Tor provides. The problem is that those Web technologies aren't just used for tracking. Many sites use those disabled technologies for their intended purposes, so those sites don't work right in the Tor Browser.

Tor Browser provides a much stronger promise of anonymity than Tor Private Tabs in Brave, but at the cost of making the web harder to use. But if your safety or others' depends on staying anonymous online, use Tor Browser, not Brave's Tor Private Tabs.

## What does the "New Tor circuit for this site" button do?

The "New Tor circuit for this site" button picks a new selection of Tor relays between your computer and the site you're trying to visit. You might want to push this button if your connection seems especially slow or otherwise wonky — perhaps one of the relays you're using isn't working right. 