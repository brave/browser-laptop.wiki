# Current Status

Supported extensions can be enabled via `about:preferences#security`, or `about:preferences#extensions`.

If you'd like to request support for another password manager, you may do so by visiting https://community.brave.com.

## Fully Supported
- 1Password
- Dashlane
- LastPass

## In Progress

### LessPass

See [request Lesspass support](https://github.com/brave/browser-laptop/issues/7846).

### Enpass
See [remaining issues](https://github.com/brave/browser-laptop/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20in%3Atitle%20enpass).

### bitwarden
See [remaining issues](https://github.com/brave/browser-laptop/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20in%3Atitle%20bitwarden).

# Adding support for a new password manager
## Add support to [browser-laptop](https://github.com/brave/browser-laptop)
Here are some examples:
- [adding Enpass](https://github.com/brave/browser-laptop/pull/6493)
- [adding bitwarden](https://github.com/brave/browser-laptop/pull/6918)

## Add support to [Muon](https://github.com/brave/muon)
Here are some examples:
- [adding Enpass](https://github.com/brave/muon/commit/dc56987a36a027765221784463e77d8fe3767b90)
- [adding bitwarden](https://github.com/brave/muon/pull/153/commits/60d0f945a0720d70b29117d22c6e5218fc7313bd)

For information about how to generate the key, [please see this post](https://github.com/brave/muon/pull/153/commits/60d0f945a0720d70b29117d22c6e5218fc7313bd#r107314492) 

## Add support to [vault-updater](https://github.com/brave/vault-updater)
- Update `data/stable/extensions/extensionManifest.json`
  - add a blank entry for the extension
  - include the extension ID (ex: "aomjjhallfgjeglblehebfpbcfeobpgk") and the extension name (ex: "1Password")
- Run update extensions script for the current version of Chromium we are using in browser-laptop-bootstrap
  - `node tools/updateExtensions.js --chromium=56.0.2924.87 --upload`
  - if no credentials are present, the store won't be updated, only the manifest
  - if you did want to provide credentials (which will update the Brave extension store), you'll want to create a file `~/.aws/credentials` which has the following format:
```[default]
aws_access_key_id = <key here>
aws_secret_access_key = <key here>
```

Here are some examples:
- [adding Enpass](https://github.com/brave/vault-updater/commit/79c9cad11ced12b7b0cda14b5e970c2d5d745a84)
- [adding bitwarden](https://github.com/brave/vault-updater/commit/0525bea4d03516fc718d1b408fcafdaca5ff2375)


