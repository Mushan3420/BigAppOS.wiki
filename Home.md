# BigAppOS 文档

这里记录一些无法直接统一同步到源码中的 MOD

## 1. 软件下载二维码

原本是指向游族的，可以用以下方法改成自己的。

/source/plugin/bigapp/mobile.inc.php

72行  

`$tplVars["androidurl"] = $latest_pkgurl;`

假设自己的APK文件命名为 android.apk，路径在论坛根目录，则这一行应该改为

`$tplVars["androidurl"] = rtrim($_G['siteurl'], '/').'/android.apk';`

apk文件路径可以更改，比如，若apk文件放在 /app/ 文件夹中，则这一行应该改为

`$tplVars["androidurl"] = rtrim($_G['siteurl'], '/').'/app/android.apk';`