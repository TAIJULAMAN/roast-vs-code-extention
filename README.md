<div align="center">

<!-- Hero Banner & Header Logo -->
<a href="https://github.com/TAIJULAMAN/roast-vs-code-extention">
  <img src="./roast-logo.png" alt="VS Roast Logo" width="140" />
</a>

<br />
<br />

<a id="overview"></a>

# VS Roast — A Linter That Hurts Your Feelings

**A real-time VS Code extension that injects brutally honest, humorous ghost-text "roasts" directly beside questionable coding anti-patterns, code smells, and procrastination habits — turning everyday code reviews into entertainment.**

<br />

<a id="tech-stack"></a>

<!-- Tech Stack Badges (for-the-badge style) -->

[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/MdShahAmanPatwary.vs-roast?style=for-the-badge&logo=visualstudiocode&logoColor=white&label=VS%20Marketplace&color=FF6B35)](https://marketplace.visualstudio.com/items?itemName=MdShahAmanPatwary.vs-roast)
[![TypeScript](https://img.shields.io/badge/TypeScript%205.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![VS Code API](https://img.shields.io/badge/VS%20Code%20API-%5E1.75.0-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/api)
[![ESLint](https://img.shields.io/badge/ESLint%209-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)](https://eslint.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](#license)

<br />

<a id="cta-links"></a>

<!-- Marketplace & CTA Links -->
<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=MdShahAmanPatwary.vs-roast"><b>Install Extension</b></a> &nbsp;•&nbsp;
  <a href="#architecture"><b>Architecture</b></a> &nbsp;•&nbsp;
  <a href="#core-features"><b>Core Features</b></a> &nbsp;•&nbsp;
  <a href="https://github.com/TAIJULAMAN/roast-vs-code-extention/issues"><b>Report Bug</b></a> &nbsp;•&nbsp;
  <a href="https://github.com/TAIJULAMAN/roast-vs-code-extention/issues"><b>Request Feature</b></a>
</p>

<br />

<!-- Hero Banner Graphic -->
<img src="./demo.png" alt="VS Roast Inline Ghost Text Demo" width="100%" />

</div>

---

## Table of Contents

- [ Title & Value Proposition](#overview)
- [ Tech Stack Badges](#tech-stack)
- [ Marketplace & CTA Links](#cta-links)
- [ Interface Preview & Code Examples](#interface-preview)
- [ Core Features & Roast Categories](#core-features)
  - [ Real-Time Inline Ghost Text & Diagnostics](#realtime-roasting)
  - [ What Gets Roasted](#roast-categories)
  - [ Achievement System & Statistics](#achievements)
  - [ Quick Fixes, Hover Insights & Git Blame](#actions-hovers)
- [ Installation & Configuration](#configuration)
- [ Engineering Highlights & Architecture](#architecture)
  - [ System Architecture Overview](#system-architecture)
  - [ Configurable Rules Matrix](#rules-matrix)
- [ Project Directory Structure](#project-structure)
- [ Developer Info & Socials](#developer-info)
- [ License](#license)

---

<a id="interface-preview"></a>

## Interface Preview & Code Examples

Write questionable JavaScript or TypeScript and watch witty roasts appear immediately as inline grey italic ghost text.

### Before VS Roast

```typescript
var x = 10;
console.log(x);

function test(data: any) {
  // TODO: Fix this later
  if (true) {
    if (true) {
      if (true) {
        console.log("Too deep!");
      }
    }
  }
}
```

### After VS Roast

```typescript
var x = 10; // << var? seriously? ok boomer.
console.log(x); // << classic debugger technique.

function test(data: any) { // << 'any'? just say you gave up.
  // TODO: Fix this later // << Ticket #NEVER-HAPPENING
  if (true) {
    if (true) {
      if (true) { // << You are building a pyramid, not a feature.
        console.log("Too deep!"); // << don't forget to delete this.
      }
    }
  }
}
```

---

<a id="core-features"></a>

## Core Features & Roast Categories

VS Roast pairs genuinely useful static checks with memorable humor to keep code quality top of mind.

<a id="realtime-roasting"></a>

### **Real-Time Inline Ghost Text & Diagnostics**

- **Live Inline Annotations**: Injects non-intrusive italic ghost text directly at the end of offending lines via `TextEditorDecorationType`.
- **VS Code Problems Integration**: Populates the native Problems panel with contextual roast diagnostics without slowing down typing.
- **Performance Guardrails**: Built-in debounce (`vsRoast.debounceDelay`) and file size cap (`vsRoast.maxFileSize`) prevent lag on large files.

<a id="roast-categories"></a>

### **What Gets Roasted**

- **Anti-Patterns**:
  - `var` keyword (`"What is this, 2015? Use let/const."`)
  - TypeScript `any` type (`"'any'? just say you gave up."`)
  - Loose equality `==` instead of `===` (`"Type coercion is not your friend."`)
  - `eval()` usage (`"eval() is evil."`)
  - `dangerouslySetInnerHTML` (`"Living life on the edge."`)
  - Array index as React `key` (`"Enjoy your weird re-renders."`)
- **Code Smells**:
  - `console.log` statements (`"don't forget to delete this."`)
  - Deep nesting (`"You are building a pyramid, not a feature."`)
  - Long functions exceeding 50 lines & magic numbers
  - Hardcoded passwords/secrets (`"I'm stealing this."`) & insecure `http://` URLs (`"Welcome to 1995. Use HTTPS."`)
- **Procrastination & Startup**:
  - `TODO` comments (`"You and I both know you won't do this."`)
  - **Roast of the Day**: Daily dose of developer humor on VS Code startup.

<a id="achievements"></a>

### **Achievement System & Statistics**

- **Session & Lifetime Tracking**: `RoastCounter` records total roasts triggered and ranks your most frequent violations.
- **Unlockable Milestones**:
  - 🥉 **Rookie Mistakes** (10 roasts)
  - 🥈 **Code Smell Collector** (50 roasts)
  - 🥇 **Anti-Pattern Enthusiast** (100 roasts)
  - 🔥 **Officially Dangerous** (500 roasts)
- **Shareable Stats**: Run `Roast: Show Statistics` to view your summary and copy formatted stats to your clipboard.

<a id="actions-hovers"></a>

### **Quick Fixes, Hover Insights & Git Blame**

- **Code Actions (`RoastActionProvider`)**: Provides quick-fix suggestions right from the editor lightbulb.
- **Rich Hover Tooltips (`RoastHoverProvider`)**: Hover over roasted lines for extra commentary and best-practice tips.
- **Git Blame Context (`gitUtils.ts`)**: Surfaces line attribution context and status bar toggle (`Roasts: X`).

---

<a id="configuration"></a>

## Installation & Configuration

### Install from VS Code Marketplace

1. Open **Visual Studio Code**.
2. Open the Extensions view (`Ctrl+Shift+X` / `Cmd+Shift+X`).
3. Search for **`VS Roast`** (`MdShahAmanPatwary.vs-roast`) and click **Install**.

### Commands

- **`Roast: Toggle Roast Mode`** (`vs-roast.toggleRoastMode`) — Enable or disable roasting via Command Palette (`Ctrl+Shift+P`) or click the Status Bar item (`Roasts: X`).
- **`Roast: Show Statistics`** (`vs-roast.showStats`) — View your roast breakdown and copy shareable stats.

### Settings (`settings.json`)

Access via **File > Preferences > Settings** (`Ctrl+,`) and search for `vsRoast`:

```json
{
  "vsRoast.enabled": true,
  "vsRoast.debounceDelay": 500,
  "vsRoast.maxFileSize": 100000,
  "vsRoast.rules": {
    "varUsage": true,
    "consoleLog": true,
    "anyType": true,
    "todoComments": true,
    "deepNesting": true,
    "longFunctions": true,
    "looseEquality": true,
    "magicNumbers": true,
    "dangerouslySetInnerHTML": true,
    "indexAsKey": true,
    "httpUsage": true,
    "hardcodedSecret": true
  }
}
```

---

<a id="architecture"></a>

## Engineering Highlights & Architecture

<a id="system-architecture"></a>

### System Architecture Overview

VS Roast decouples rule evaluation, inline decoration rendering, diagnostic reporting, and achievement tracking across focused TypeScript modules.

```
+-----------------------------------------------------------------------------------+
|                        VS Code Editor & Document Listeners                        |
|   Active Editor Switch | Document Change | Debounce Timer | Max File Size Check   |
+-----------------------------------------------------------------------------------+
                                          │
                                          ▼
+-----------------------------------------------------------------------------------+
|                         Rule Engine & Nesting Analyzer                            |
|   roastRules.ts (12 Configurable Rules) | checkDeepNesting | Language Filtering   |
+-----------------------------------------------------------------------------------+
                                          │
          ┌───────────────────────────────┼───────────────────────────────┐
          ▼                               ▼                               ▼
+-------------------+           +-------------------+           +-------------------+
| Ghost Decorations |           | Diagnostics & UI  |           | Counter & Actions |
| Inline Italic Text|           | Problems Panel &  |           | Stats, Milestones |
| After-Line Render |           | StatusBarManager  |           | Hovers & QuickFix |
+-------------------+           +-------------------+           +-------------------+
```

<a id="rules-matrix"></a>

### Configurable Rules Matrix

| Rule Setting Key | Target Pattern | Language Scope | Default |
| :--- | :--- | :---: | :---: |
| `vsRoast.rules.varUsage` | `var` declarations | JS / TS | `true` |
| `vsRoast.rules.consoleLog` | `console.log(...)` calls | JS / TS | `true` |
| `vsRoast.rules.anyType` | Explicit `any` annotations | TypeScript | `true` |
| `vsRoast.rules.todoComments` | `// TODO` comments | All Supported | `true` |
| `vsRoast.rules.deepNesting` | Deeply nested blocks | All Supported | `true` |
| `vsRoast.rules.longFunctions` | Functions over 50 lines | JS / TS | `true` |
| `vsRoast.rules.looseEquality` | Loose `==` / `!=` checks | JS / TS | `true` |
| `vsRoast.rules.magicNumbers` | Unexplained numeric literals | JS / TS | `true` |
| `vsRoast.rules.dangerouslySetInnerHTML` | Raw HTML injection in React | JSX / TSX | `true` |
| `vsRoast.rules.indexAsKey` | Array index used as React `key` | JSX / TSX | `true` |
| `vsRoast.rules.httpUsage` | Insecure `http://` URLs | All Supported | `true` |
| `vsRoast.rules.hardcodedSecret` | Hardcoded secrets & passwords | All Supported | `true` |

---

<a id="project-structure"></a>

## Project Directory Structure

```plaintext
roast-vs-code-extention/
├── src/                                # Extension TypeScript source
│   ├── test/                           # Automated extension integration tests
│   │   └── extension.test.ts           # Test suite for roast commands and rules
│   ├── extension.ts                    # Entry point, activation, commands & decoration loop
│   ├── gitUtils.ts                     # Git blame helper for line attribution
│   ├── roastActions.ts                 # CodeActionProvider for quick fixes
│   ├── roastCounter.ts                 # Roast counter, stats formatter & achievements
│   ├── roastHovers.ts                  # HoverProvider for contextual roast explanations
│   ├── roastRules.ts                   # Configurable rule definitions & nesting detector
│   └── statusBar.ts                    # Status bar item state and counter UI
├── CHANGELOG.md                        # Release history
├── demo.png                            # Inline ghost-text roast screenshot
├── eslint.config.mjs                   # ESLint 9 flat configuration
├── LICENSE.txt                         # MIT License
├── package.json                        # Extension manifest, rules, commands & scripts
├── README.md                           # Comprehensive documentation
├── roast-logo.png                      # Transparent README logo
├── roast.png                           # VS Roast extension icon
└── tsconfig.json                       # TypeScript configuration
```

---

<a id="developer-info"></a>

## Developer Info & Socials

VS Roast is created and maintained by:

- **Md Shah Aman Patwary** — _Creator & Lead Software Engineer_
  - 🌐 GitHub: [@TAIJULAMAN](https://github.com/TAIJULAMAN)
  - 💼 LinkedIn: [shahamanpatwary](https://www.linkedin.com/in/shahamanpatwary/)
  - 📧 Email: [mdshahamanpatwary@gmail.com](mailto:mdshahamanpatwary@gmail.com)

---

<a id="license"></a>

## License

This project is licensed under the [MIT License](./LICENSE.txt).

> **Remember**: VS Roast is meant to be fun and educational. If you're offended by your code being roasted, maybe it's time to refactor! 😄

<div align="center">
  <b>Made with 🔥 and ❤️ by developers, for developers</b>
</div>
