# current status
Our status as of the last update of this document
## fully supported
- 1Password
- Dashlane
- LastPass

## partially supported
### Enpass
The following issues need to be resolved:
- [Enabling Enpass causes browser to hang](https://github.com/brave/browser-laptop/issues/6984)
- [Unhide the toggle of Enpass password manager](https://github.com/brave/browser-laptop/issues/7778)

### bitwarden
The following issues need to be resolved:
- [bitwarden: chrome.windows.onFocusChanged not supported](https://github.com/brave/browser-laptop/issues/7830)
- [Unhide bitwarden password manager](https://github.com/brave/browser-laptop/issues/7921)
- [App login screen only shown on newtab/aboutpages ?](https://github.com/brave/browser-laptop/issues/7914)

# adding support for a new password manager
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


