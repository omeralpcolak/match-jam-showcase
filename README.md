<div align="center">

# Match Jam

A 3D physics-based Match-3 puzzle game built with Unity (URP), featuring tactile item collection, strategic power-ups, progressive hazards, a 3D interactive showcase, and a Plushie Gacha system.

![Unity](https://img.shields.io/badge/Unity-6000.3.8f1-111111?style=flat&logo=unity&logoColor=white)
![URP](https://img.shields.io/badge/URP-17.3-2E6BE6?style=flat)
![C#](https://img.shields.io/badge/C%23-Scripting-239120?style=flat)
![DOTween](https://img.shields.io/badge/DOTween-Animation-E05D44?style=flat)
![AI-Assisted](https://img.shields.io/badge/Workflow-AI--Assisted-7C3AED?style=flat)
![Status](https://img.shields.io/badge/Status-Closed_Testing-F59E0B?style=flat)

[Core Mechanic](#core-mechanic) · [Power-Ups](#power-ups) · [Features & Hazards](#gameplay-features--hazards) · [Main Menu & Shop](#main-menu--shop) · [Gacha](#gacha--plushie-collection) · [Architecture](#architecture-overview) · [AI Workflow](#ai-supported-development-workflow)

<br />

<!-- Replace with your 4-8s hero highlight clip (< 10 MB .mp4) -->

</div>

> **Closed Testing:** **Match Jam** is currently in closed testing — interested in trying a build, sharing feedback, or getting in touch? Contact [omer.alp.colak@gmail.com](mailto:omer.alp.colak@gmail.com).

---

## Core Mechanic

Players tap 3D physics-simulated items scattered across the board to launch them into a **Dock-Slots**.

- **Auto-Sorting & Match-3** — Identical items automatically group in the dock; collecting **3 of a kind** triggers a converge-and-clear sequence with pitch-escalating combo audio.
- **Overflow Protection** — Smart slot prediction prevents race conditions during rapid taps. Filling all slots without a valid match triggers level failure.
- **Tactile Feedback** — Jump-arc trajectories, selection outlines, particle bursts, centralized audio routing, and preference-gated haptics.

<table>
  <tr>
    <td align="center" width="33%">



https://github.com/user-attachments/assets/6a7b4148-f51c-488b-9aba-a70643a4301d




<sub><b>Item Collection</b> — Tap & dock flight</sub>
    </td>
    <td align="center" width="33%">




https://github.com/user-attachments/assets/f4c4d98b-381a-4c51-ab12-45cee41400fb



<sub><b>Auto-Sort & Match-3</b> — Combo clear</sub>
    </td>
    <td align="center" width="33%">



https://github.com/user-attachments/assets/3f921649-be12-41ba-a236-9ef992fb0ba7



<sub><b>Overflow / Fail</b> — Full dock state</sub>
    </td>
  </tr>
</table>

---

## Power-Ups

Five strategic tools designed to recover from crowded boards and tight timers:

| Power-Up | Effect |
| :--- | :--- |
| **Freeze Time** | Pauses the level countdown timer with a screen-edge frost vignette and a draining duration bar. |
| **Hint Spotlight** | Highlights the optimal matchable triplet (prioritizing partial dock sets) with pulsing outlines and scale hops. |
| **Shuffle Fan** | Launches all physics items upward with randomized swirl and torque to uncover buried pieces. |
| **Magnet** | Automatically pulls matching items from the board into the dock with staggered flight VFX to complete a 3-match. |
| **Clear Dock** | Returns all seated dock items back onto the board in a staggered arc, restoring their physics state. |

<table>
  <tr>
    <td align="center" width="33%">


https://github.com/user-attachments/assets/12b8f219-44fc-408f-8e50-190367f512fd



<sub><b>Freeze & Hint</b> — Timer pause & spotlight</sub>
    </td>
    <td align="center" width="33%">



https://github.com/user-attachments/assets/7ab40819-c48b-4fb8-abfd-42efcdf98b0a



<sub><b>Shuffle Fan</b> — Board scatter</sub>
    </td>
    <td align="center" width="33%">




https://github.com/user-attachments/assets/a23f1045-db16-4d95-b943-3f5a9181e866



<sub><b>Magnet & Clear Dock</b> — Pull & reset</sub>
    </td>
  </tr>
</table>

---

## Gameplay Features & Hazards

Progressively introduced mechanics that evolve the puzzle challenge across levels:

| Feature | Gameplay Impact |
| :--- | :--- |
| **Timed Levels** | Level-specific countdown pressure with dynamic urgency feedback. |
| **Mystery Items** | Concealed items that reveal their true identity with particle effects upon interaction. |
| **Bombs** | Hazard items that trigger an explosion, camera shake, and instant fail if 3 bombs match in the dock. |
| **Frozen Items** | Iced items requiring extra interaction before they can be collected freely. |

<table>
  <tr>
    <td align="center" width="33%">



https://github.com/user-attachments/assets/f886461b-d93d-4597-99a6-fdb4bea25dfe



<sub><b>Mystery Items</b> — Reveal VFX</sub>
    </td>
    <td align="center" width="33%">



https://github.com/user-attachments/assets/4c862a8a-72c3-4633-a3e5-a6cc597aacd3



<sub><b>Frozen Items</b> — Ice break</sub>
    </td>
    <td align="center" width="33%">



https://github.com/user-attachments/assets/dfc21913-e6bf-4d58-a338-05d98e9e642a



<sub><b>Bomb Hazard</b> — Dock explosion</sub>
    </td>
  </tr>
</table>

---

## Main Menu & Shop

A 3-tab navigation flow (**Shop · Home · Gacha**) anchored around a live 3D scene:

- **3D Level Showcase** — A central wooden crate bursts open on load, hovering the upcoming level's items in a two-row formation over difficulty-coded pedestal VFX (*Normal*, *Hard*, *Very Hard*). Pressing **Play** swoops the items back inside, seals the lid, and transitions into gameplay.
- **In-Game Shop** — Coin packs, Power-up bundles, Starter Bundle, and No-Ads integration via Unity Purchasing, paired with fly-to-target reward animations.
- **Life & Economy Systems** — Regenerating life timer, persistent save state, and deferred coin reward animations after level wins.

<table>
  <tr>
    <td align="center" width="33%">




https://github.com/user-attachments/assets/b9e2b7e2-4a72-48b0-9632-57e86d60554a





<sub><b>3D Crate Showcase</b> — Open & Play</sub>
    </td>
    <td align="center" width="33%">




https://github.com/user-attachments/assets/e7ba1afe-9630-4a65-b81b-2eebfab95364



<sub><b>Tab Navigation</b> — Shop / Home / Gacha</sub>
   
  </tr>
</table>

---

## Gacha & Plushie Collection

Unlocks at a progression milestone (Level 10+) on a dedicated 3D stage:

- **Pull & Pity Economy** — Supports single and 5x multi-pulls with a configurable **pity threshold** (guaranteed plushie on the 5th pull) plus weighted non-plushie rewards (power-ups, coins).
- **Tier Merge Progression** — Duplicate plushies merge upward with bonus coin rewards:
  - `3 × Common` → `1 × Rare`
  - `2 × Rare` → `1 × Legendary`
  - **Legendary** plushies are removed from drop pool!
- **3D Collection Viewer** — Interactive collection grid with 3D model inspection and guided first-time onboarding.

<table>
  <tr>
    <td align="center" width="33%">


https://github.com/user-attachments/assets/2481c718-642f-456d-a84c-deccdaf785d1



<sub><b>Gacha Pull</b> — 1x / 5x convene</sub>
    </td>
    <td align="center" width="33%">



https://github.com/user-attachments/assets/85f5cafc-5154-4aa1-a55e-1d0e40421865



<sub><b>Tier Merge</b> — Common → Rare → Legendary</sub>
  </tr>
</table>

---

## Architecture Overview

- **Top-Down Deterministic Initialization** — Persistent core services bootstrap first, while the scene orchestrator explicitly initializes gameplay subsystems in a predictable order instead of relying on scattered lifecycle hooks.
- **Ref-Counted Pause Stack** — Popups and tutorials push/pop pause ownership onto a stack so overlapping UI flows never desync gameplay state.
- **Event-Driven Decoupling** — Cross-system communication uses C# events with strict teardown cleanup, keeping UI reactive and decoupled from core gameplay.
- **Data-Driven Configuration** — Power-ups, gacha drop tables, feature introductions, shop catalogs, and level progression are configured via ScriptableObjects and hybrid JSON/prefab level data.
- **Custom Editor Tooling** — Dedicated editor windows for level generation, plushie asset/thumbnail setup, scene switching, and save-state testing.

---

## AI-Supported Development Workflow

This project leverages a structured **AI-assisted development workflow** backed by **Unity CLI** and **Blender CLI** automation to accelerate iteration while preserving production-grade engineering discipline:

> [!TIP]
> Engineering rules and coding standards are enforced directly in-repo so every AI-generated change follows the same architectural bar as manual code.

- **Enforced Engineering Standards** — Repository-level agent rules enforce SOLID design, strict English-only codebase conventions, deterministic lifecycle management, and tween/listener cleanup.
- **Unity CLI & Editor Automation** — Repetitive Unity tasks (building shop panels, popups, splash layouts, compilation checks, and Play Mode control) are driven headlessly or live via Unity CLI and reusable editor scripts.
- **Blender CLI Asset Pipeline** — 3D asset adjustments, mesh cleanup, formatting, and batch exports are scripted through **Blender CLI** for fast, reproducible asset iteration.
- **Live Verification & Screenshot Inspection** — Changes are compiled, executed in Play Mode, and visually verified via automated screenshot captures before finalization.
- **Explicit Editor Handover** — Required Inspector bindings, prefab updates, or scene wiring are documented in step-by-step checklists after every task.

---

## Tech Stack

| Category | Technology |
| :--- | :--- |
| **Engine** | Unity `6000.3.8f1` (Universal Render Pipeline) |
| **Input & UI** | Unity Input System, TextMeshPro / uGUI |
| **Animation** | DOTween (time-scale-independent UI tweens) |
| **Monetization & Ads** | Unity Purchasing, Google Mobile Ads |
| **CLI & Automation** | Unity CLI, Blender CLI |
| **Video Capture** | Unity Recorder |
