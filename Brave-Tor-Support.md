# Goals

Brave should include an extra-hardened mode suitable for use with Tor, providing comparable security, anonymity, and privacy guarantees to Tor Browser. 

# Tor as a system proxy (done)

If the user has set Tor as their system proxy, Brave will generally use Tor for network connections. The only known proxy bypass is in the Windows auto-updater (https://github.com/brave/browser-laptop/issues/2103).

# Running Tor in tabs

We are considering adding "Tor Private Browsing (TPB) mode" which will use Tor on a per-tab basis. This is distinct from the existing private browsing mode in Brave. https://github.com/brave/browser-laptop/issues/1185 links to some related issues.

## Threat model

The main benefits of per-tab Tor browsing are (1) partial defense from local network surveillance, such as by ISPs and other people on your network and (2) hiding your true IP address from websites. If your threat model requires anonymity, you should use the Tor Browser Bundle.

## Tor Private Browsing tabs desired features

* All unencrypted (HTTP) connections are blocked by default, preventing attacks from malicious exit nodes.
* Javascript is disabled and fingerprinting protection is enabled by default.
* Each TPB tab uses a separate Tor circuit for requests originating from the webview in the tab. Requests originating from the main process related to TPB tabs (ex: URL bar search queries, favicon fetches, maybe websocket requests) should either go through a new Tor circuit or be blocked.
* No browsing data from TPB tabs should be written to disk.
* TPB tabs should not inherit state from regular tabs or vice-versa. This includes cookies, localStorage, cache, HSTS, etc.
* Browsing in regular tabs should not be affected, performance-wise.

# Feature parity with Tor Browser

These enhancements are needed to achieve feature parity with TBB.

1. https://github.com/brave/browser-laptop/issues/3826
2. improvements to fingerprinting defense (am working on compiling a list with TBB folks)
3. `new identity` button that clears all browser state and establishes a new circuit
4. a "security slider" for the user to pick their desired hardening level
4. prevent cross-origin identifier linkability (https://www.torproject.org/projects/torbrowser/design/#identifier-linkability)
5. go through https://trac.torproject.org/projects/tor/wiki/doc/ImportantGoogleChromeBugs and look for bugs that affect Brave. (most do not)