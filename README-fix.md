# iloader Apple ID 登录修复版（2026-11-20 GSA 故障）

本 fork 修复 2026-11-20 起 Apple 改动 GSA 接口导致的 Apple ID 登录失败（HTTP 503 / -22410 / -23782）。

## 问题根因

- 2026-11-20 起 `gsa.apple.com` 对 `X-Mme-Client-Info` 中含 `macOS;` 的请求返回 **HTTP 503**。
- iloader v2.4.2 把身份回滚为 `Mac OS X;10.12.6;16G29`，虽绕过 503，但被 Apple 账号层拒绝：**-22410 / -23782**（"A Mac with macOS version 10.13 or later is required"）。
- 参考：SideStore#1745、#1761，iloader#1205、#1210、#1297。

## 本 fork 的修改

`src-tauri/src/account.rs` 中，`login()` 里的 anisette client info override 由：

```
<MacBookPro13,3> <Mac OS X;10.12.6;16G29> <com.apple.AuthKit/1 (com.apple.akd/1.0)>
```

改为经过端到端验证的新身份：

```
<MacBookPro13,3> <Mac OS X;26.6;25F84> <com.apple.AuthKit/1 (com.apple.akd/1.0)>
```

User Agent 保持不变：`akd/1.0 CFNetwork/811.5.4 Darwin/16.7.0`。

其余代码、依赖、构建流程均与上游完全一致。

## 构建

fork 后 push 任意分支即触发仓库自带的 `.github/workflows/build.yml`，产出：

- Windows: `.msi` / `.exe`
- macOS: universal `.dmg`
- Linux: `.deb` / `.rpm` / `.appimage`（含 x86_64 与 arm64）

也可在 Actions 页手动 `Run workflow`（workflow_dispatch）。

构建完成后在对应 run 的 Artifacts 下载，或在 Releases 页（release 事件触发时）获取。

## 如果登录仍失败

新身份配套要求：先在 iloader 里点一次 **Settings → Reset Anisette State**，完全退出 iloader 再重开，然后登录。旧 anisette 身份缓存在 keyring（`service=iloader, username=anisette_state`），不重置可能仍带旧状态。

## 授权

沿用上游 iloader 的许可证。
