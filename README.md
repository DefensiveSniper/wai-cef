# wai-cef

为 WAI 内置浏览器从源码编译带 H.264 / AAC / HEVC 解码的 CEF（官方包不带，见 chromiumembedded/cef#3559）。

改编自 [KodeinKoders/BoCEFwPC](https://github.com/KodeinKoders/BoCEFwPC)（提交 42a8ca6，MIT，见 LICENSE），相对原版：

- 只编 macOS arm64，版本钉在 `CEF_VERSION`（与 mac-helper 的 `tools/fetch-cef.sh` 一致）
- Xcode 默认 26.5（Chromium 156 分支 8078）
- `automate-git.py` 按要编的 CEF 提交下载，不取分支最新版
- 删掉每晚自动升级（watch.yml）与 Release 发布（publish.yml、打标签）；产物只留在 Actions 的 artifact `cef-distrib-macosarm64`（30 天）

## 用法

Actions → Build CEF → Run workflow（默认参数即可）。整次约 12–21 小时，自动拆成多段 6 小时任务接力。

编完下载 artifact，里面有 `cef_binary_<版本>_macosarm64_minimal.tar.bz2`、它的 `.sha256` 和编译用的 `args.gn`。

H.264、AAC、HEVC 在很多国家受专利保护：分发这些二进制的人自行负责相应的专利授权。
