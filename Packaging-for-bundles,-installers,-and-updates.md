In order do run any build commands, you'll need an environment variable set for `CHANNEL` (set to `'dev'`, `'beta'`, or `'stable'`).

For more information, see [docs/buildingReleases.md](https://github.com/brave/browser-laptop/blob/master/docs/buildingReleases.md) which has a more detailed overview of our release process.

### macOS:

From within brave-browser you can create a .app file for distribution:

    CHANNEL=dev npm run build-package

After the .app file is built you can create a dmg and update zip with:

    IDENTIFIER=XYZ npm run build-installer

Where XYZ is your signing identifier.

### Windows 7,8,10 x64:

You'll also need to set the `CERT` and `CERT_PASSWORD` environment variables with your [authenticode signing cert and password](https://blogs.msdn.microsoft.com/ieinternals/2011/03/22/everything-you-need-to-know-about-authenticode-code-signing/) if you want to build an installer.

To set these values, you can either set the environment on a per-session basis (`$env:CHANNEL="dev"`) or update your [system/user environment variables](http://www.computerhope.com/issues/ch000549.htm).

You must also have NSIS 3.0rc2 or later installed and `makensis`'s folder must be in your PATH.

To create a folder with the app .exe and all dependencies you can run:

    CHANNEL=dev npm run build-package

After the above folder is created, you can create a setup (exe, msi, RELEASES file and update nupkg) with:

    npm run build-installer

### Linux:

To create a package:

    CHANNEL=dev npm run build-package

To create a dev package:

    CHANNEL=dev npm run build-package

Finally run:

    npm run build-installer

You will see a .deb and .rpm files in dist/