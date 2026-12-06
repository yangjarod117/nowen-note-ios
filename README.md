# nowen-note-ios

用 GitHub Actions 把 [cropflre/nowen-note](https://github.com/cropflre/nowen-note) 的官方 iOS 工程编译成未签名 IPA，发布在本仓库的 Releases。

- 每天检查一次官方最新 Release，有新版本自动编译；也可以在 Actions 里手动运行，指定 tag。
- IPA 未签名，下载后用自己的证书签名安装。
- 源码来自官方仓库对应 tag，遵循 GPL-3.0，每个 Release 都附有对应源码链接。
