# Wallpapers

从多个图库挑图换桌面壁纸的 Mac app。代码在 `Wallpapers/`,用 Xcode 打开 `Wallpapers.xcodeproj` 构建;还没有构建脚本,装到本机走 `.kit/install-app.sh <构建出来的 app>`。

本文件是各家 AI 共用的唯一一份规则。不要另建 `CLAUDE.md`:有了它,Claude Code 就不读本文件。
`.kit/` 由 `macos-playbook/kit` 生成,不在这里手改;本项目的差异写在 `kit.conf`。

## 必守

- 提交检查报错就修,不跳过;不提交密钥、`.env` 和个人邮箱。
- 不直接提交 `main`;推 `main`、发版、改写历史要用户明说。
- 签名只走 `.kit/sign.sh`,装机只走 `.kit/install-app.sh`。签名失败就停,不换成临时签名。
- 等待、重试一律有上限,到了上限说清停在哪一步;长命令用 `.kit/limit.sh` 套时限。
- 核心逻辑先写测试;界面和文案改动不写测试,交给用户看。编码时只跑相关测试。
- 改动交给没参与开发的 agent 评审后再合并。
- sudo、密码、证书增删、用户的密钥:停下来交还用户。

## 代码标准

写代码和评审都照 `.kit/CODING_STANDARDS.md`;本项目另有的标准写在下面。
