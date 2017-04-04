# Goals

Brave should include an extra-hardened mode suitable for use with Tor, providing comparable security, anonymity, and privacy guarantees to Tor Browser. 

# Tor as a system proxy (done)

If the user has set Tor as their system proxy, Brave will generally use Tor for network connections. The only known proxy bypass is in the Windows auto-updater (https://github.com/brave/browser-laptop/issues/2103).

# Running Tor in tabs

We are considering adding "Tor private browsing mode" which uses Tor on a per-tab basis. See https://github.com/brave/browser-laptop/issues/1185 for more details.

# Feature parity with Tor Browser

These enhancements are needed to achieve feature parity with TBB.

1. https://github.com/brave/browser-laptop/issues/3826
2. improvements to fingerprinting defense (someone should go through trac.torproject.org and compile a list of fingerprinting bugs that affect us)
3. `new identity` button that clears all browser state and establishes a new circuit
4. a "security slider" for the user to pick their desired hardening level
4. prevent cross-origin identifier linkability (https://www.torproject.org/projects/torbrowser/design/#identifier-linkability)
5. go through https://trac.torproject.org/projects/tor/wiki/doc/ImportantGoogleChromeBugs and look for bugs that affect Brave. (most do not)