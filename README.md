# FreePi小金鱼

没学历 老电脑 使用ai 搞了一宿

macOS 上的中文 AI 对话应用，个人改造版。界面全中文，图标是一只金色小鲸鱼。

（ Intel版和M版通用版，个人改造版） 只有Intel版macOS 13.7.8 安装测试了

关于 FreePi：基于 DeepSeek Harness 构建

## 下载

最新版在 [Releases](../../releases) 里，通用包，Intel 与 Apple Silicon 都能用。

- 系统要求：macOS 13.0 或更高
- 下载 `FreePi小金鱼-x.x.x-macOS.dmg`，打开后把应用拖进「应用程序」
- 第一次打开：右键图标 → 打开（自签名、未公证，需要放行一次）
- 若提示「已损坏」：`xattr -dr com.apple.quarantine /Applications/FreePi小金鱼.app`

## 特点

- 界面全中文，右键菜单、文案、标题都中文化
- 金色小鲸鱼图标，Dock 与应用内外名称统一
- 输入框一圈赛博光环，鼠标移上去才旋转
- 通用二进制：x86_64 + arm64
- dmg 内附一份通用版工作记录本 `AGENTS.md`，可直接抄进自己的项目

## 说明

个人改造版，非官方发行，没有苹果公证，仅供自用与同好参考。
