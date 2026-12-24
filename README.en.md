![HarmoSODA · Law × AI · Back to the frame, back to the source.](assets/cover-en.png)

**My background is in law, and I’m just getting started in AI product development.** I’ve used AI to build two Android video players and a tool for checking legal citations.

[imzimu@outlook.com](mailto:imzimu@outlook.com) · [简体中文](README.md)

## Vibe coding · Two video players

Keeping videos organized on my phone was a hassle. I wanted to start a lecture from my favorites and have the next one play automatically.

So I built **[HyperVideo](https://github.com/HarmoSODA/HyperVideo-release)**, a general-purpose local video player. After trying a few queue designs, I settled on **playing through the list you started from**.

Then I saw fans on Xiaohongshu discussing how to organize concert footage. To practice eight counts of choreography the next day, they had to find the right clip among dozens and scrub back to those few seconds.

I adapted the same playback architecture to build **[FrameCrush 心动帧](https://github.com/HarmoSODA/FrameCrush-release)**. You can find a clip by group, show, or performer, bookmark a fleeting expression, or jump back into the eight counts you saved for practice.

I defined the requirements, designed both apps, and handled acceptance testing. I worked with Codex to build them.  
**Stack** · Kotlin · Jetpack Compose · Media3

<sub>Both APKs are available through GitHub Releases. I’m iterating on both apps through personal use and private testing. Neither app is on an app store.</sub>

## Law × AI · Checking claims

- **Legal Writing knowledge base** · I organize course materials, cases, and textbooks in Obsidian. I trace writing rules back to the chapter and record both the printed page and the PDF page.
- **Chinese legal citation skill** · I built a tool that checks citation format against 《法学引注手册》. I verify sources separately. When I can’t confirm a page number, I leave `[待补页码]` (page needed) instead of guessing.
- **Legal Q&A evaluation** · I write test questions and check each citation. Then I classify errors, such as untraceable sources, unsupported claims, and missing conditions.

## How I work with AI

**I define acceptance criteria first.** For example, a bookmark should follow a video wherever I open it. Two different videos with the same filename should keep their bookmarks separate.

When a mistake recurs, I fix the tools and add checks before revising the prompt. **I only mark a check as passed when I have evidence.**

[FrameCrush case study · Should two taps save one moment or two? (in Chinese)](https://github.com/HarmoSODA/FrameCrush-release/blob/main/CASE-STUDY.md)

Tools I use · Codex · Cursor · Antigravity · Muse · Obsidian
