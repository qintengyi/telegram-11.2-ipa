# Telegram iOS 11.2 未签名 IPA（GitHub Actions 云编译）

基于官方仓库 `TelegramMessenger/Telegram-iOS` 的 **`release-11.2`** tag（2024-10 发布）构建，产出 arm64 真机用的未签名 `.ipa`，可用 Sideloadly / ESign / 爱思等自行重签安装。

官方 `versions.json` 对该版本的要求：Xcode 16.0、Bazel 7.3.1、macOS 15.0（工作流里已固定 Bazel 7.3.1，Xcode 自动挑 16.x，版本校验已绕过）。

## 怎么跑

1. 新建一个仓库（**建议公开**：公开仓库的 macOS runner 不计分钟；私有仓库 macOS 按 10 倍计费，一次构建约吃掉 600–1500 分钟额度）。
2. 把 `.github/workflows/build-telegram-11.2-unsigned.yml` 放进仓库的 `.github/workflows/` 目录并推送。
3. 仓库 → Actions → `Build Telegram iOS 11.2 (unsigned IPA)` → Run workflow。
4. 预计 60–150 分钟（3 核 runner 编译 Telegram 全量依赖比较慢），完成后在 Artifacts 下载 `Telegram-11.2-unsigned.ipa`。

## 工作流做了什么

- `git clone --recursive --branch release-11.2` 拉官方源码（含全部 submodule）。
- 用 bazelisk 安装 Bazel 7.3.1。
- 手写 `build_configuration` 外部仓库（`variables.bzl` + 空的 `provisioning/BUILD`），等价于 `Make.py` 生成的 `build-input/configuration-repository`。
- 直接调 bazel 构建 `//Telegram:Telegram`，关键开关：
  - `--//Telegram:disableProvisioningProfiles`：全部 target 不挂描述文件（这就是"不签名"的来源）
  - `--ios_multi_cpus=arm64`、`-c opt`：真机 release
  - `--define=telegramVersion=11.2`、`--define=buildNumber=112000`
- 把 `bazel-bin/Telegram/Telegram.app` 装进 `Payload/` 打包成 ipa，尝试 ad-hoc 签名（失败则保持完全无签名）。

## 可改的构建参数

| 项 | 默认 | 说明 |
|---|---|---|
| `telegram_api_id` / `telegram_api_hash` | `8` / `7245de8e...` | 官方 App 的 key，行为与官方版一致但属于未授权使用；合规做法是换成 my.telegram.org 自己申请的，登录照常能用，只是会显示为第三方客户端 |
| `telegram_bundle_id` | `ph.telegra.Telegraph` | 与 App Store 版相同，**不能共存**，装之前先卸载官方版 |
| `telegram_team_id` | `C67CF9S4VU` | 未签名构建下仅写进变量，不影响产物 |
| `buildNumber` | `112000` | 想共存可改这里 + bundle_id |

## 必须知道的限制（未签名/无描述文件的代价）

- **收不到 APNs 推送**：没有正式 App ID + 推送描述文件，Telegram 退到后台就收不到消息，只能打开 App 时拉取。想恢复推送必须用付费开发者账号的正规 App ID 重签。
- **App Group 缺失**：分享扩展、通知扩展、Widget 依赖 App Group，功能会残缺或直接不可用；重签时补 entitlement 也需要描述文件支持。
- **Siri / iCloud / Premium 内购**不可用。
- 代码是 2024 年的，若 GitHub 镜像里已没有 Xcode 16.x，会落到更新的 Xcode 上编译，可能出现 Swift 编译错误；此时把 `Select Xcode 16.x` 步骤固定到具体版本（如 `Xcode_16.4.app`）。

## 本地 Mac 等价做法（不想用 Actions 时）

```bash
git clone --recursive -j8 --branch release-11.2 https://github.com/TelegramMessenger/Telegram-iOS.git
cd Telegram-iOS
# 写好 build-input/configuration-repository（内容同工作流里的 variables.bzl）
bazel build //Telegram:Telegram -c opt --ios_multi_cpus=arm64 \
  --//Telegram:disableProvisioningProfiles \
  --override_repository=build_configuration=$PWD/build-input/configuration-repository \
  --define=buildNumber=112000 --define=telegramVersion=11.2

mkdir -p Payload && cp -R bazel-bin/Telegram/Telegram.app Payload/
zip -qry Telegram-11.2-unsigned.ipa Payload
```
