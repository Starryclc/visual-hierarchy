# Visual Hierarchy

[English](README.md) · [简体中文](README.zh-CN.md)

**Help AI agents think through a design before they start making it.**

Visual Hierarchy is a design skill for AI agents that create, refine, and review images, posters, websites, mobile interfaces, plugins, and other digital products.

It brings concept development, visual storytelling, information hierarchy, typography, and user experience into one practical workflow. It helps agents make design choices they can explain and check, so the work has a distinctive voice and serves the people who use it.

## Why use this skill?

AI agents can produce polished images, complex websites, and working applications. A closer look often reveals familiar design problems.

- **Interchangeable designs.** Different subjects and brands end up with the same layouts, palettes, and visual language.
- **Little to remember.** Intricate details fill the frame, yet the work leaves no lasting impression.
- **Unclear priorities.** Headlines, body text, images, and buttons compete for attention. People have to guess where to look first.
- **Too much or too little.** Unnecessary elements crowd the design, or an aggressive cleanup removes the details that gave it character.
- **Friction in use.** A polished screenshot can hide hard-to-read text, awkward controls, or missing information.

These problems often come down to decisions made during the design process. Visual Hierarchy turns those decisions into questions an agent can answer and choices it can test.

## Design philosophy

### Start with understanding

Every design has a purpose, an audience, and a setting.

What should people learn, feel, or do? The answer shapes composition, typography, color, and interaction. The agent should understand the problem before choosing a visual style.

### Draw identity from the subject

A strong idea often comes from the content itself. The subject, its cultural context, the physical properties of an object, how people use it, and the stories or feelings it evokes can all suggest a visual direction.

When that idea shapes the composition, the organization of information, and the way an interface responds, the work develops a visual language of its own.

### Use hierarchy to guide attention

Attention is limited. Scale, position, color, contrast, proximity, space, and movement help people find a starting point, follow the information, and complete a task.

### Understand what each detail contributes

A single element can serve several purposes.

| Contribution | What it does |
|---|---|
| Information | Helps people find and understand content |
| Function | Helps people complete an action |
| Emotion | Sets the mood or evokes a feeling |
| Brand | Makes the work recognizable and memorable |
| Story | Expresses the theme and connects elements |

A detail with no direct function can still be the most recognizable feature of the work.

### Judge the work in use

The quality of a design depends on how people see, read, understand, and use it. Check the work at its intended size, in the expected reading environment, on relevant devices, and through the steps people will actually take.

## Design workflow

Visual Hierarchy organizes the design process into six stages.

~~~text
01  Understand the brief
        ↓
02  Explore concepts
        ↓
03  Tell the story visually
        ↓
04  Establish visual hierarchy
        ↓
05  Simplify selectively
        ↓
06  Test and refine
        ↺
~~~

| Stage | Key question | Design task |
|---|---|---|
| 01 Understand the brief | Who is this for, and why? | Identify the goal, audience, content, context, and constraints. |
| 02 Explore concepts | What should people remember? | Compare distinct ideas and ways to express them. |
| 03 Tell the story visually | How will people experience the idea? | Develop the composition, visual metaphor, style, and relationships between elements. |
| 04 Establish visual hierarchy | Where should people look first? | Use layout, type, and color to guide attention through the content. |
| 05 Simplify selectively | What should stay or change? | Reduce distractions and preserve the details that matter. |
| 06 Test and refine | How does the design hold up in use? | Check the visual effect, readability, and interactions. |

Adapt the workflow to the task. A new design may benefit from exploring several directions. When revising existing work, respect the established direction, preserve its strongest features, and focus on what needs improvement.

## Key design principles

### 01. Why explore ideas early?

Many AI design workflows begin with layouts, fonts, colors, and components. They apply a long list of restrictions to avoid a recognizable AI aesthetic. These rules can prevent common mistakes, but they can also narrow the possibilities too soon and produce tidy, predictable work.

Once the brief is clear, Visual Hierarchy encourages the agent to explore different directions.

- Look for visual metaphors in the subject and content.
- Compare concepts that evoke different moods or tell different stories.
- Try an unfamiliar composition or way of organizing information.
- Identify a visual feature that could make the brand memorable.
- Weigh each concept against the goals of the brief.

The chosen idea then guides the detailed visual design and implementation.

### 02. Keep the choice of style open

Minimalism can convey restraint and order. Elaborate ornament can create a rich atmosphere. Bold colors and unexpected compositions can make a powerful first impression.

The subject, audience, and purpose guide the choice of visual language. Gradients, shadows, physical textures, saturated colors, and complex compositions are all available when they suit the work.

### 03. Build the idea into the structure

An idea can shape every layer of a design.

- The spatial relationship between the subject and the background
- The way the shapes of headline letters fit the composition
- Borders and dividers that carry meaning from the subject
- The arrangement, grouping, and presentation of information
- The shape of controls and the feedback they provide
- Motion, transitions, and changes of state

When the idea shapes the structure, the same detail can express the theme and help someone use the design.

### 04. Simplify once the idea takes shape

Before removing a detail, ask one question.

> What would the work lose without it?

If the detail carries information, supports an action, sets a mood, identifies the brand, or tells part of the story, look for a way to preserve its contribution.

If it draws too much attention, try changing its size, position, color, contrast, or timing. Remove distractions and repetition that add no value.

### 05. Keep the design recognizable across formats

The same brand or product may appear in [images and posters](references/print-and-image.md) and across [websites, apps, and plugins](references/interfaces.md).

Identify the features that make the work recognizable. Carry the central idea and brand language into each format, adapting the layout to the available space, information density, and interaction needs.

### 06. Test in realistic conditions

Choose checks that match the deliverable.

| Area | What to check |
|---|---|
| Focal point | Can people identify the main subject at preview size? |
| Creative direction | Does the central idea still come through? |
| Information hierarchy | Is the reading order clear and natural? |
| Typography | Check typefaces, sizes, letter spacing, line height, alignment, and line breaks. |
| Color and contrast | Can people read the text and distinguish important information? |
| Responsive layout | Look for overlap, overflow, and misalignment at different sizes. |
| Interaction | Check controls, feedback, error recovery, and keyboard navigation. |
| Consistency | Do pages, components, and formats share a recognizable visual language? |

When a check reveals a problem, revisit the stage that shaped it. Check the central idea again after each revision.

## Where to use it

| Design task | Focus |
|---|---|
| Images and illustrations | Concept, mood, subject, composition, lighting, and materials |
| Posters and covers | Visual impact, the relationship between text and imagery, lettering, and clarity |
| Brand identity | Visual language, recognition, and adaptation across formats |
| Websites and landing pages | Visual storytelling, content organization, and conversion |
| Blogs and content sites | Reading, finding information, and presenting content |
| Applications and tools | Information density, efficient workflows, and feedback |
| Browser extensions | Limited space, primary actions, and state changes |
| Design reviews | Identifying issues, preserving strengths, and recommending improvements |
| Image generation prompts | Translating aesthetic goals into concrete visual directions |

## Compatibility

Visual Hierarchy follows the [Agent Skills open standard](https://agentskills.io/specification). It is designed for agents that support this format, including [Google Antigravity](https://antigravity.google/docs/skills/), [Claude Code](https://code.claude.com/docs/en/skills), and [OpenAI Codex](https://developers.openai.com/codex/skills/).

The [core instructions](SKILL.md) and [reference guides](references/) are in Simplified Chinese. The skill works independently or alongside skills for frontend development, UI/UX design, image generation, and design systems.

The design instructions require no particular model, framework, or third-party tool. Installation paths and invocation methods vary by platform. Image generation, code editing, and interaction testing depend on the tools available to the agent.

## Inspiration

This project began with [tutu’s essay on design and AI aesthetics](https://x.com/tutuMochi/status/2137183809544319305) and evolved through design work and side-by-side comparisons.
