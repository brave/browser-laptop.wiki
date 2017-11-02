*Deprecated in favor of https://community.brave.com/t/how-to-backup-bookmarks-and-settings/625*

<!-- When testing a potentially unstable build of Brave, you may wish to keep a backup of your profile―something you can revert back to if things get a little messy.

There are a couple different types of backups you can perform:

- A heavy backup consists of backing-up localStorage data, saved passwords, and more.
- A light backup consists of backing-up your Brave state (individual window states, opened tabs, bookmarks, etc.).

We'll start by closing down all instances of the Brave browser. This will insure no LOCK files will prevent us from reading key files.

### Heavy Backup

For the heavy backup, you'll want to create a copy of the entire Brave directory. The location of this directory depends on your operating system:

**Windows**  
`%appdata%\brave\`

**macOS**  
`~/Library/Application Support/brave/`

**Linux**  
`~/.config/brave`

## Light Backup

For the light backup, you'll need to copy only a single file from the Brave directory:

**Windows**  
`%appdata%\brave\session-store-1`

**macOS**  
`~/Library/Application Support/brave/session-store-1`

**Linux**  
`~/.config/brave/session-store-1`

_You may also wish to backup your wallet_. If this is the case, you can do so by keeping a copy of `ledger-state.json`. If you're using a version of Brave prior to `0.19`, you will also want to keep a copy of `ledger-synopsis.json`.

Alternatively, you can backup and restore your wallet from within Brave itself by navigating to _about:preferences#payments_, and selecting the gear icon. From here, you can  _Backup your wallet_, and _Recover your wallet_.

-![Backup your wallet in Brave](https://i.imgur.com/3hGHWsB.png)

## Restoring State

When Brave starts up, it will look for the Brave directory. If the directory is not found, one will be created immediately. Furthermore, it will be occupied by a fresh `session-store-1` file.

If you find yourself in an unrecoverable state, you can simply close Brave and copy-over the entire directory, or the `session-store-1` file by itself. -->