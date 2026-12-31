# Visual Hierarchy

[简体中文](README.zh-CN.md) · [Skill instructions](SKILL.md) · [Interactive example](examples/night-voyage/demo.html)

A design skill for Codex that helps you choose a visual idea, guide attention, and carry the idea from a poster into a working interface. The skill instructions and reference guides are written in Simplified Chinese.

![Night Voyage poster and a browser popup with a matching ticket stub and a retry action](examples/night-voyage/preview.jpg)

## Why keep the ticket stub?

In *Night Voyage*, the perforated edge makes the screening details feel like a real ticket. On a narrow browser popup, it separates the admission terms from the action. When saving fails, the retry message appears beside the screening details. The viewer can still see that admission is free and rain postpones the show.

[Download the demo](examples/night-voyage/demo.html) with GitHub’s **Download raw file** button or open it after cloning. It runs offline. Choose **首次失败** and press **收藏场次** twice to see the failure and recovery. Switch to **长片名** and **300 px** to check the long title. The demo simulates a browser extension and stores no bookmarks.

## Install in Codex

On macOS or Linux, clone into an unused skill directory and start a new session.

```sh
git clone https://github.com/Starryclc/visual-hierarchy.git "${CODEX_HOME:-$HOME/.codex}/skills/visual-hierarchy"
```

For a manual install, put [SKILL.md](SKILL.md), [agents/](agents/) and [references/](references/) together inside a directory called `visual-hierarchy` in your skills folder. No other skills or packages are required. Rendering an image or testing a live page requires the relevant tools in your environment.

## Try it

**Create a new direction**

> Use $visual-hierarchy to design a poster for an outdoor film at a ferry terminal. Explore different ways to connect cinema and travel. Deliver one poster with a clear title, screening time and venue. Check the design at phone size.

**Combine two drafts**

> Use $visual-hierarchy to keep the ticket stub from draft A and the illustration and title treatment from draft B. Adapt the composition to a 340 px popup. Keep admission details visible after an error.

**Review a design**

> Use $visual-hierarchy to review this screenshot. Tell me what to preserve, where the reading order breaks down, and the smallest changes that would help. Review only.

## How it works

1. Explore distinct ideas when the direction is open. Preserve the details the user has already chosen.
2. Let the concept shape the composition, grouping or interaction.
3. Establish the reading order. Before removing a detail, check what the design would lose.
4. Test the result at its intended size, including failure states for interactive work.

See [images and posters](references/print-and-image.md) and [web and plugin interfaces](references/interfaces.md) for medium-specific checks.

## Inspiration

The starting point was [tutu’s essay on design and AI aesthetics](https://x.com/tutuMochi/status/2137183809544319305). The fictional *Night Voyage* example explores how those ideas work across a poster and an interactive popup.
