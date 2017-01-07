# Goals

Brave should include an extra-hardened mode suitable for use with Tor, providing comparable security, anonymity, and privacy guarantees to Tor Browser. We may or may not bundle Tor itself. If not, users would be required to set Tor as their system proxy. https://github.com/brave/browser-laptop/issues/1185

## Blockers

1. Auto-updating on Linux (done)
2. Use system proxy for Windows auto-updater (https://github.com/brave/browser-laptop/issues/2103)
3. Renderer sandboxing on Linux (in progress)

## Non-blockers

These enhancements are needed to achieve feature parity with TBB.

1. https://github.com/brave/browser-laptop/issues/3826
2. improvements to fingerprinting defense (someone should go through trac.torproject.org and compile a list of fingerprinting bugs that affect us)
3. `new identity` button that clears all browser state and establishes a new circuit
4. a "security slider" for the user to pick their desired hardening level
4. prevent cross-origin identifier linkability (https://www.torproject.org/projects/torbrowser/design/#identifier-linkability)
5. go through https://trac.torproject.org/projects/tor/wiki/doc/ImportantGoogleChromeBugs and look for bugs that affect Brave. (most do not)