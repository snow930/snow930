# 你好，我是 snow930 👋

独立折腾者 · 硬件底层与 BIOS 定制玩家 · AI Agent / MCP 工具与效率插件开发者。

这里汇总了我的开源项目、工具插件与技术折腾记录；完整专栏文章、项目作品集与同好交流区（支持图文评论与附件分享）请访问个人技术门户：

👉 **Snow X99 门户 & 个人技术站**：[https://snow930.github.io](https://snow930.github.io)（[固件库](https://snow930.github.io/boards/) · [刷机教程](https://snow930.github.io/guides/) · [更新公告](https://snow930.github.io/changelog/)）  
💬 **同好交流社区（X99 实测打卡 / TVBoxNG / 工具交流）**：[前往 GitHub Discussions 交流与上传附件](https://github.com/snow930/snow930.github.io/discussions)

---

## 核心折腾方向

- **X99 硬件与 BIOS 定制（[SnowMod-X99BIOS](https://github.com/snow930/SnowMod-X99BIOS)）**：覆盖 10 大品牌 / 38 款主板 / 39 套方案（华南、精粤、昂迅、科脑、劲鲨等），主打全量双语 0 缺字、全动态鸡血与 IA/CLR/SA 调压、隐藏菜单解锁、原生 ReBAR 开箱即用及 `_DEF` 老卡兼容一键刷写套件
- **本地部署交流（本地大模型）**：X99 + AMD ROCm 10 异构双卡（RX 7900 XT + RX 6800 XT）本地大模型推理实测、Strata / `llama-server` 性能观测与 MCP 工具开发
- **TVBoxNG**：TV 端与多端影音播放折腾、配置经验整理与同好使用交流
- **效率与影音插件**：桌面音乐客户端扩展与日常实用小工具开发

---

## 精选项目导航

| 方向 | 项目 | 简介 |
| :--- | :--- | :--- |
| 硬件 / BIOS | [SnowMod-X99BIOS](https://github.com/snow930/SnowMod-X99BIOS) | Snow X99 定制 BIOS 系列（10 品牌 / 38 款主板 / 39 套方案）：中英双语 0 缺字、全动态鸡血 + IA/CLR/SA 调压、原生 ReBAR、一键刷写与 `_DEF` 老卡兼容 |
| 本地大模型 | [qwen3.8-flash-next-test](https://github.com/snow930/qwen3.8-flash-next-test) | X99 + AMD ROCm 10 异构双卡本地大模型极限评测（突破 80.2 tok/s）与原生 SVG 动画在线体验 |
| 影音插件 | [MoeKoeMusic-music-download-plugin](https://github.com/snow930/MoeKoeMusic-music-download-plugin) | MoeKoeMusic 一键下载当前播放音乐插件，支持多音质选择、流式进度、歌词与封面同步保存 |
| 本地部署工具 | [dsh-turn-metrics](https://github.com/snow930/dsh-turn-metrics) / [zcode-turn-metrics](https://github.com/snow930/zcode-turn-metrics) | 会话级 TTFT / Prefill / Decode 性能指标插件，支持关联本地 `llama-server` 硬件级吞吐与推测解码统计 |
| 本地部署工具 | [reasonix-vision-multi](https://github.com/snow930/reasonix-vision-multi) | 多模型 / 多供应商视觉识图 MCP Server，支持故障自动切换与状态持久化 |
| 技术门户 | [snow930.github.io](https://github.com/snow930/snow930.github.io) | 本人技术门户与同好交流站源码（Astro + Pagefind + Waline + GitHub Discussions） |

> 更多项目介绍（含 TVBoxNG 专题与非公开工程案例展示）请访问 [项目作品集 →](https://snow930.github.io/projects/)

---

## 最新技术文章

> 以下列表由 GitHub Actions 定时从 [个人门户 RSS](https://snow930.github.io/rss.xml) 自动同步：

<!-- BLOG-POST-LIST:START -->
- [[SnowMod] 昂迅 ANGXUN X99-A3 V1.2（X99A3004）· 双语全动态鸡血 + IA/CLR/SA 调压 + 原生 ReBAR（⚠️ 暂未实机测试）](https://snow930.github.io/changelog/#release-Angxun-X99-A3-V1.2)
- [[SnowMod] 科脑 KOENAO ZX-X99D3 V2.0（JX9D3205）· 双语全动态鸡血 + IA/CLR/SA 调压 + 原生 ReBAR（⚠️ 暂未实机测试）](https://snow930.github.io/changelog/#release-Koenao-ZX-X99D3-V2.0)
- [[SnowMod] 黑金刚 KINGBOX X99Ultra-D3（X9UD3001 · 仅 8MB BIOS 区）· 双语全动态鸡血 + IA/CLR/SA 调压 + 原生 ReBAR（⚠️ 暂未实机测试）](https://snow930.github.io/changelog/#release-Kingbox-X99-Ultra-D3/)
- [[SnowMod] 华南金牌 X99-TF V6.0（HN368001）· 双语全动态鸡血 + IA/CLR/SA 调压 + 原生 ReBAR（⚠️ 暂未实机测试）](https://snow930.github.io/changelog/#release-X99-TF-V6.0)
- [[SnowMod] 华南金牌 HUANANZHI X99-F8D V2.0 双路（X9F8D006）· 双语全动态鸡血 + 双路同步 + 移植原生 ReBAR（⚠️ 暂未实机测试）](https://snow930.github.io/changelog/#release-Huananzhi-X99-F8D-V2.0)
- [[SnowMod] 科脑 KOENAO ZX-99EV3 V2.0（99EV3408）· 中英对照全动态鸡血 + IA/CLR/SA 调压 + 原生 ReBAR（⚠️ 暂未实机测试）](https://snow930.github.io/changelog/#release-Koenao-X99-EV3-V2.0)
<!-- BLOG-POST-LIST:END -->

---

## 常用技术栈

`JavaScript / TypeScript` · `Node.js` · `Python` · `Kotlin` · `Astro` · `MCP` · `UEFI / AMI BIOS Modding`

---

## 同好交流

- 欢迎 X99 主板玩家、TVBoxNG 用户与插件开发者前往 [门户社区页](https://snow930.github.io/community/) 或直接进入 [GitHub Discussions](https://github.com/snow930/snow930.github.io/discussions) 交流踩坑经验。
- 需要分享跑分截图、BIOS 配置文件或日志压缩包（`.zip` / `.log` / `.txt`），可直接在 Discussions 发帖拖拽上传附件。
