(WORK IN PROGRESS)

## Installing the prerequisites
You'll need the following programs installed and configured before you can build and run Brave from source.

### Visual Studio 2015 with SP2 or newer
[Download link](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)

When the installer comes up, here are the items you need installed:
* **everything** under `Programming Languages > Visual C++`
* Windows 10 SDK via `Universal Windows App Development Tools > Windows 10 SDK`
* Windows 8.1 SDK via `Windows 8.1 and Windows Phone 8.0/8.1 Tools > Tools and Windows SDKs`

This install will take a while; kick it off, take a break, and come back later to see how it's going.

### OpenSSL
[Download link](https://slproweb.com/products/Win32OpenSSL.html)

It's very important that you:
- pick the correct version ([32-bit](https://slproweb.com/download/Win32OpenSSL-1_0_1t.exe) or [64-bit](https://slproweb.com/download/Win64OpenSSL-1_0_1t.exe), depending on your system)
- don't change the install path. It must be left as the default.

If you don't install this properly, you'll see an error like this when running `npm install`:

`LINK : fatal error LNK1181: cannot open input file 'C:\OpenSSL-Win64\lib\libeay32.lib' [C:\Users\brian\Documents\GitHub
\browser-laptop\node_modules\secp256k1\build\secp256k1.vcxproj]`

### Python 2.7
[Download link](https://www.python.org/downloads/)

Make sure to add the install path to your PATH environment variable (default path is `C:\Python27`). A system reboot is required if the path has been added manually.


### Environment variables
NEEDS CLEANUP
-Set the [environment variable](http://www.computerhope.com/issues/ch000549.htm), GYP_MSVS_VERSION=2015

-Make sure to add the install path to your PATH environment variable (default path is `C:\Python27`). A system reboot is required if the path has been added manually.
- channel=dev

### other
* npm config set python python2.7
* npm config set msvs_version 2015 --global

## Building

```
npm run win-fixnpm
npm run win-renpm
```

## Running
Normally, this is how you'd run Brave. You need to open two command line windows.
- Window 1
 - npm run watch
- Window 2
 - npm start

Unfortunately, there are issues at the moment ([see this link for more details](https://github.com/brave/browser-laptop/issues/3142)).