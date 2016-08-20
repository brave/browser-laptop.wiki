Building Brave on Windows requires that you have Visual Studio installed. There are some extra hoops you'll need to jump through to make sure [node-gyp](https://github.com/nodejs/node-gyp/) is configured properly.

1) Install Visual Studio 2015 (community edition works fine)
* install everything under `Programming Languages > Visual C++`
* Windows 10 SDK via `Universal Windows App Development Tools > Windows 10 SDK`
* Windows 8.1 SDK via `Windows 8.1 and Windows Phone 8.0/8.1 Tools > Tools and Windows SDKs`

2) Set the [environment variable](http://www.computerhope.com/issues/ch000549.htm), GYP_MSVS_VERSION=2015

3) Install [Python 2.7](https://www.python.org/downloads/). Make sure to add the install path to your PATH environment variable (default path is `C:\Python27`). A system reboot is required if the path has been added manually.

4) Open a shell and run the following
* npm config set python python2.7
* npm config set msvs_version 2015 --global

If you've installed multiple versions of Visual Studio (even if you uninstalled the older ones), you may also run into issues where the build process in node-gyp uses an older version of MSBuild (ex: VS2013) but passes parameters for the new version (ex: VS2015), causing an error. To resolve that issue, please see the workaround documented in https://github.com/nodejs/node-gyp/issues/679#issuecomment-211117703.

Note: If the setup fails with message `Error: Can't find "msbuild.exe"` , you will have to add the path `C:\Program Files (x86)\MSBuild\14.0\Bin` manually to the PATH environment variable. A system reboot requires for the changes to take effect. 

## Visual Studio 2015 update 3

With newer versions of node-gyp and Visual Studio 2015 update 3, you might run into an error like `error C2373: '__pfnDliNotifyHook2': redefinition; different type modifiers` **(NOTE: in order to see this error, you'd have to scroll way back in your logs- it'll be in red)**. The error which shows at the end of the failed npm install will look something like this:
```
npm ERR! abp-filter-cpp@1.1.14 preinstall: `npm install bloom-filter-cpp && npm install hashset-cpp`
npm ERR! Exit status 1
```

You can try running `npm install -g node-gyp@3.4.0` and also [(following the work-around courtesy of stack overflow)](https://stackoverflow.com/questions/38149603/npm-install-fails-with-error-c2373-with-vs2015-update-3).


1) Go to your folder where npm is installed
(ex: `C:\Program Files\nodejs\node_modules\npm`)

2) Open `package.json` with notepad (elevated as admin)

2a) Bump version number to `~3.4.0` for node-gyp under `dependencies`

2b) Remove entry for `node-gyp` in `bundleDependencies`

3) After those changes are done, open an admin prompt to the same location
(ex: `C:\Program Files\nodejs\node_modules\npm`)

4) Run `npm install` here to force the dependencies to update. If you get a complaint about "rimraf", run `npm install -g rimraf` and then retry the `npm install`.