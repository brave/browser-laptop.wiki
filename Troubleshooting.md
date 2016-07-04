# Troubleshooting

This page has various notes on troubleshooting the installation process and then running the result when not installing from a pre-built package

## Node version

Brave does not work with node.js < 5.0. Please use Node 6.1 and node-gyp 3.3.1

## Npm issues

While running `npm install` you will likely see lines like the following which may be safely ignored

    npm WARN deprecated css-list@0.1.3: Deprecated.
    npm WARN install Couldn't install optional dependency: Unsupported

If this fails on Linux with an error related to `abp-filter-parser-cpp`, try updating to Node 5.5 and `node-gyp` 3.2.1 (see discussion at https://github.com/brave/browser-laptop/issues/214)

If installing on a new machine with little or no node.js previously installed this can take a long time, especially if you are outside the USA and/or have limited bandwidth. In such cases you may also get timeouts which result in failures due to ECONNRESET messages or similar. If this happens. you should simply rerun the `npm install` command until these stop

### Issues w/ npm install on Windows
If you're using Cygwin, npm currently has a known issue which is documented in https://github.com/npm/npm/issues/7357. Cygwin is not supported by npm, Inc but you can resolve this issue yourself by patching npm yourself using the fix in https://github.com/npm/npm/pull/12366. An alternative is to use the [GitHub for Windows shell](https://desktop.github.com/).

When building with any other shell (which uses Visual C++ to compile dependencies via node-gyp) you may run into issues. Visual Studio 2013 seems to work great but many folks have reported issues w/ 2015, especially on Windows 10. To resolve this, you're going to want to:
* Install Visual Studio 2015 (community edition works fine)
  * install everything under `Programming Languages > Visual C++`
  * Windows 10 SDK via `Universal Windows App Development Tools > Windows 10 SDK`
  * Windows 8.1 SDK via `Windows 8.1 and Windows Phone 8.0/8.1 Tools > Tools and Windows SDKs`
* Set the environment variable, GYP_MSVS_VERSION=2015
* Install Python 2.7
* Open a shell and run the following
  * npm config set python python2.7
  * npm config set msvs_version 2015 --global

If you've installed multiple versions of Visual Studio, you may also run into issues where the build process in node-gyp uses an older version of MSBuild (ex: VS2013) but passes parameters for the new version (ex: VS2015), causing an error. To resolve that issue, please see the workaround documented in https://github.com/nodejs/node-gyp/issues/679#issuecomment-211117703.

With newer versions of node-gyp and Visual Studio 2015 update 3, you might run into an error like `error C2373: '__pfnDliNotifyHook2': redefinition; different type modifiers`. You can try running `npm install -g node-gyp@3.4.0` and also following the work-around [detailed in the answer here](https://stackoverflow.com/questions/38149603/npm-install-fails-with-error-c2373-with-vs2015-update-3). 

# Running issues

Since brave has a client and server section, it is necessary to ensure that the two communicate on an unused port. Brave uses port 8080 to communicate between its client and server sides by default. If you are using port 8080 for something else (e.g. a web proxy) then you can set the environment variable `BRAVE_PORT` to make it use a different one.

e.g.
`BRAVE_PORT=9001 npm run watch`

`BRAVE_PORT=9001 npm start`

The server section started by run watch does NOT stop when the client quits. You should generally manually terminate the server side before updating to the latest build. There is currently no clean way to do this. One method that works is

```
kill `ps ax | grep browser-laptop | awk '{print }' | head -n 1`

```

or on Mac OS X:

```
pkill -f browser-laptop
```