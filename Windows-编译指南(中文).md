1. 安装visual studio 2015或2017，安装时需勾选Visual C++语言，勾选Windows 10 SDK组件(如果是win10)；
2. 安装python 2.7.x，[点击下载](https://www.python.org/ftp/python/2.7.15/python-2.7.15.amd64.msi)；
3. 增加系统环境变量，
    * 追加python路径到path变量中，如默认路劲“C:\Python27”；
    * 增加变量CHANNEL，值为`dev`；
    * 增加变量GYP_MSVS_VERSION，值为`2015`或`2017`，需与安装的visual studio 版本一致。
4. 安装openssl，[点击下载](https://s3.amazonaws.com/brave-deps/OpenSSL/Win64OpenSSL-1_0_2j.zip)；
5. 安装nodejs 8.11.x(LTS)，[点击下载](https://nodejs.org/dist/v8.11.2/node-v8.11.2-x64.msi)，安装过程默认会将nodejs目录增加到系统环境变量path中，如果没有手动增加一下，安装完毕后新打开一个dos/power shell窗口，如果执行`node -v`能看到版本信息说明已增加到系统环境变量中;
6. 安装yarn最新版，[点击下载](https://yarnpkg.com/latest.msi)，安装过程会自动将yarn目录增加到系统环境变量path中，如果没有手动增加一下；
7. 配置 nodejs 环境变量，在dos/ps中执行：
```
yarn config set python python2.7
yarn msvs_version 2015 --global
```
`注意：“上边的vs版本”需和安装的visual studio 版本一致，如果安装的为2017，则填“2017”`  

8. 安装nodejs c++扩展编译组件node-gyp，执行以下命令：
```
yarn global add node-gyp
```
9. 通过git下载brave源码，执行git clone命令：
```
git clone https://github.com/brave/browser-laptop
```  
10. 打开dos/power shell窗口，进入browser-laptop目录，执行`yarn`命令安装依赖包，最后如果出现下列错误可忽略；
```
gyp ERR! stack     at emitTwo (events.js:126:13)
gyp ERR! stack     at ChildProcess.emit (events.js:214:7)
gyp ERR! stack     at Process.ChildProcess._handle.onexit (internal/child_process.js:198:12)
gyp ERR! System Windows_NT 10.0.16299
gyp ERR! command \"C:\\\\Program Files\\\\nodejs\\\\node.exe\" \"C:\\\\Program Files\\\\nodejs\\\\node_modules\\\\npm\\\\node_modules\\\\node-gyp\\\\bin\\\\node-gyp.js\" \"rebuild\"
gyp ERR! cwd D:\\Work\\AliGit\\browser-laptop\\node_modules\\bufferutil
gyp ERR! node -v v8.11.2
gyp ERR! node-gyp -v v3.6.2
gyp ERR! not ok"
info This module is OPTIONAL, you can safely ignore this error
```
11. 在dos/power shell窗口中执行`yarn run watch`；
12. 新打开一个dos/power shell窗口，执行`yarn start`；
13. 如果顺利，brave已经起来了。

**想知道如何build成安装包吗？ 扫码，打钱！还想知道什么吗？扫码，打钱！**
<div>
<img src="https://zenglo.github.io/share/donate/weixin.jpg" width="300" />
<img src="https://zenglo.github.io/share/donate/zhifubao.jpg" width="300" />
</div>
