![HarmoSODA · 法学 × AI · 回到那一秒，翻到那一页。](assets/cover-zh.png)

**我有法学背景，刚开始做 AI 产品。** 我用 AI 做了两款 Android 播放器，也为法律写作开发了引注校对工具。

[imzimu@outlook.com](mailto:imzimu@outlook.com)　·　[English](README.en.md)

## Vibe Coding · 两款播放器

手机里的本地视频越来越难管理。我想按收藏夹的顺序看课，播完一节就自动接着播下一节。

于是我先做了通用播放器 **[HyperVideo](https://github.com/HarmoSODA/HyperVideo-release)**。播放队列试了几种方案，最后选了**按来源连续播放**。从哪个列表点开，就顺着哪个列表往下播。

后来我在小红书看到粉丝聊整理饭拍的烦恼。一场演唱会拍了几十段，第二天想练副歌的八拍，得先找对视频，再拖进度条找那几秒。

我在同一套播放架构上做了 **[心动帧 FrameCrush](https://github.com/HarmoSODA/FrameCrush-release)**。同一段饭拍可以按团体、场次或成员找到。点「心动一刻」能回看喜欢的表情，点「继续扒舞」能接着练上次保存的那八拍。

我独立负责需求、设计和验收，与 Codex 协作开发。  
**技术栈**　Kotlin · Jetpack Compose · Media3

<sub>两款应用都通过 GitHub Releases 提供安装包，在自用和内测中迭代，均未上架应用商店。</sub>

## 法学 × AI · 逐句核查

- **Legal Writing 知识库**　我用 Obsidian 整理课程材料，为写作规则标出教材章节、印刷页码和 PDF 页码。
- **法学引注 Skill**　按《法学引注手册》校验格式，另行核对出处。查不到页码就标 `[待补页码]`，不编造。
- **法律问答效果评估**　我设计评测题，逐条核查引用，区分出处不明、原文不支持结论、遗漏适用条件等错误。

## 我与 AI 如何协作

**先定验收标准，再动手。** 同一段视频换个入口打开，标记要跟着走。换成同名的另一段视频，标记就得分开。

遇到反复出现的错误，我优先修工具、补检查项，再考虑改提示词。**没有证据，就不写「验证通过」。**

[读心动帧复盘 · 两次点击，算一次收藏吗？](https://github.com/HarmoSODA/FrameCrush-release/blob/main/CASE-STUDY.md)

常用工具　Codex · Cursor · Antigravity · Muse · Obsidian
