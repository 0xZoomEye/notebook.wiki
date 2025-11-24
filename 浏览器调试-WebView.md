
- Frida Server

[Frida Server](https://github.com/frida/frida/releases/download/17.5.1/frida-server-17.5.1-android-arm.xz) 下载，安装，启动

```
adb push frida-server-17.5.1-android-arm64 /data/local/tmp/
adb shell
cd /data/local/tmp
chmod 755 frida-server-17.5.1-android-arm64
.frida-server-17.5.1-android-arm64
```

- Frida toolkit

```
pip install frida-tools # CLI tools
pip install frida       # Python bindings
npm install frida       # Node.js bindings
```

- 强制开启 webview debug 模式

[enable_webview_debug.js](https://gist.github.com/0xZoomEye/4d32839cc3643e59f97dd4bed780cfb4)

启动 app 并注入脚本
```
frida -U -l enable_webview_debug.js -f com.example.app
```

- 接口转发到 chrome

```
adb forward tcp:9222 localabstract:webview_devtools_remote

adb forward --list

adb forward --remove-all

```

- 调试

打开 [inspect](chrome://inspect/#devices)

当 webview 页面打开时才会显示出页面
