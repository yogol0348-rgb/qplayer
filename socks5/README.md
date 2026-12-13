# QPlayer + SOCKS5（Windows 自动构建）

这个 fork 的 `master` 分支跟随上游 [TIMER-err/qplayer](https://github.com/TIMER-err/qplayer)，额外只有两样东西：

- `socks5/patches/*.patch`：给 QPlayer 加 GitHub 专用的 SOCKS5 代理（设置 → 关于 → 网络 → SOCKS5 代理）。
- `.github/workflows/socks5-release.yml`：每 6 小时检查上游是否有新的正式发布；有的话在上游源码上打补丁、编译 Windows 版，并在本仓库发布 `<版本>-socks5`（安装包 + 便携 zip）。

编出来的程序会到**本仓库**检查更新（检查器的单元测试也随之改为断言本仓库地址），所以在应用里点"更新"装上的仍是带补丁的版本。

## SOCKS5 设置

- 写法：`127.0.0.1:7890`、`[::1]:1080`、`用户名:密码@主机:端口`，可带 `socks5://` / `socks5h://` 前缀；留空关闭。
- 只代理 GitHub（github.com、*.githubusercontent.com）：检查更新、下载更新、插件目录与安装。听歌等其他请求不经过它。
- 域名由代理解析；代理不可用时回退到内置的下载加速镜像。

## 维护

- 补丁基于上游 v3（Kotlin Multiplatform 版，`kmp/`）。v3.0.0 整体重写过一次，旧的 v1/v2 补丁已替换。
- 补丁打不上或编译失败时，工作流会在本仓库开一个 Issue 并附上失败日志。**需要在 Settings → General → Features 里勾选 Issues**，否则只能在 Actions 页面看到红色的失败记录。
- 构建失败时，失败原因（失败的测试、各步骤日志末尾）也会写成 Actions 运行页面上的注解（Annotations）。
- 手动重编：Actions → SOCKS5 Windows build → Run workflow（可指定上游标签、强制重建）。
- 修改 `socks5/` 下的文件并推送到 `master` 会自动重编当前版本。
