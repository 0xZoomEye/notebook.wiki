经过 charles 抓包和 webview 调试挖掘出私钥导出流程，然后利用 chrome override content 实现自定义逻辑

1. [wallet export url](https://wallet-export.farcaster.xyz/)

2. 导出核心逻辑 [g(siwe)](https://wallet-export.farcaster.xyz/)

- 涉及到跨域使用了插件[Disable Content-Security-Policy]
