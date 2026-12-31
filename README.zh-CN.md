# Visual Hierarchy · 创意方向与视觉层级

[English](README.md) · [核心指令](SKILL.md) · [交互示例](examples/night-voyage/demo.html)

一个用于 Codex 的中文设计 Skill。先找到值得记住的创意，让它参与构图、排版和交互，再决定哪些细节可以精简。适合图片、海报、网页和插件界面的创作、改稿与评审。

![《夜航》海报及收藏失败时仍保留票根和入场条件的插件弹窗](examples/night-voyage/preview.jpg)

## 为什么要留着票根？

在虚构的《夜航》露天放映活动中，虚线和半圆缺口让海报下方的场次信息看起来像一张电影票。到了 300 像素宽的插件弹窗，票根还能把入场条件与操作区分开。收藏失败时，错误提示出现在场次旁边，观众仍能读到「免费入场」和「雨天顺延」。

在 GitHub 上打开[交互示例](examples/night-voyage/demo.html)，点击 **Download raw file** 下载后用浏览器打开。也可以直接打开克隆到本机的 HTML 文件。切换到「首次失败」，点击「收藏场次」，再点「重试收藏」。切换到「长片名」和「300 px」可以查看窄屏排版。示例可离线运行，收藏操作仅在页面内模拟。

## 安装到 Codex

在 macOS 或 Linux 终端执行以下命令，然后开启新会话。若目标目录已存在，请先确认已有版本。

```sh
git clone https://github.com/Starryclc/visual-hierarchy.git "${CODEX_HOME:-$HOME/.codex}/skills/visual-hierarchy"
```

手动安装时，在技能目录下创建 `visual-hierarchy` 文件夹，放入 [SKILL.md](SKILL.md)、[agents/](agents/) 和 [references/](references/)，保留目录结构。无需安装其他 Skill 或依赖包。实际生成位图或运行浏览器测试时，需要当前环境具备相应工具。

## 可以直接使用的请求

**探索创意**

> 用 $visual-hierarchy 为码头露天电影设计一张竖版海报。探索几种将电影和航行联系起来的方式，只交付最合适的一版。在手机尺寸下检查片名、时间和地点。

**融合已有方案**

> 用 $visual-hierarchy 保留 A 版的票根、B 版的插画和片名排法，重新组织为 340 像素宽的插件弹窗。操作失败后仍要看得见入场条件。

**评审现有设计**

> 用 $visual-hierarchy 评审这张截图。先说哪些细节值得保留，再指出阅读顺序在哪里中断，以及改动最小的修正办法。只评审，不改代码。

## 工作方式

1. 方向开放时探索不同构思，改稿时保留用户已经选定的特征。
2. 用创意决定构图、信息分组或操作反馈。
3. 建立阅读顺序。删除一处细节前，先判断会失去什么。
4. 用实际尺寸检查成品。交互界面还要走一遍失败和恢复流程。

具体检查方法见[图像与海报](references/print-and-image.md)和[网页与插件](references/interfaces.md)。

## 灵感来源

设计思路最初受到 [tutu 的《到底什么才叫设计？什么才叫“AI 味”？》](https://x.com/tutuMochi/status/2137183809544319305) 启发。《夜航》是为验证海报与插件之间如何延续设计创意而制作的虚构案例。
