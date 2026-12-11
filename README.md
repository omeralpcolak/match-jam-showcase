# Match Card Jam

A 3D physics-based Match-3 puzzle game built with **Unity (URP)** featuring tactile item collection, strategic power-ups, progressive level hazards, a 3D interactive Main Menu showcase, and a Plushie Gacha & Collection system.

> **[HERO VIDEO / GAMEPLAY TRAILER PLACEHOLDER]**
> *(Drag & drop a 15–30s highlight reel `.mp4` here showing Splash → Main Menu → Gameplay → Win/Gacha)*

---

## Table of Contents
- [Core Mechanic](#core-mechanic)
- [Power-Ups](#power-ups)
- [Gameplay Features & Hazards](#gameplay-features--hazards)
- [Main Menu & Shop](#main-menu--shop)
- [Gacha & Plushie Collection](#gacha--plushie-collection)
- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)

---

## Core Mechanic

Players tap 3D physics-simulated items scattered across the board to send them flying into a **7-slot Dock**.
- **Auto-Sorting & Match-3:** Matching items automatically group together in the dock; collecting **3 of the same type** triggers a converge-and-clear sequence with pitch-escalating combo audio.
- **Overflow Protection & Fail Condition:** Smart slot prediction prevents race conditions during rapid taps. Filling all dock slots without a valid match results in level failure.
- **Tactile Feedback:** Jump-arc animations, selection outlines, particle VFX, centralized audio routing, and preference-gated haptics.

> **[VIDEO PLACEHOLDER — Core Gameplay Loop]**
> *(Show tapping items, items flying into the 7-slot dock, auto-sorting, and a 3-item match combo)*

---

## Power-Ups

Five strategic power-ups designed to help players recover from tight boards and time pressure:

- **Freeze Time:** Pauses the level countdown timer with a screen-edge frost vignette and a draining duration bar.
- **Hint Spotlight:** Identifies the best matchable triplet (prioritizing partial sets already in the dock) and highlights them with pulsing outlines, scale hops, and world-space indicators.
- **Shuffle Fan:** Launches all physics items upward with randomized swirl and torque to uncover buried items while keeping them centered.
- **Magnet:** Automatically pulls matching items from the board into the dock with staggered timing and flight VFX to complete a 3-match.
- **Clear Dock:** Returns all items currently seated in the dock back onto the board in a staggered arc, restoring their physics state.

> **[VIDEO PLACEHOLDER — Power-Ups Showcase]**
> *(Short clips or a single montage demonstrating all 5 power-ups in action)*

---

## Gameplay Features & Hazards

Progressively introduced mechanics that add variety and challenge to levels:

- **Timed Levels:** Level-specific countdown pressure with dynamic UI feedback.
- **Mystery Items:** Concealed items that reveal their true identity with particle effects when interacted with.
- **Bombs:** Hazard items that trigger an explosion, camera shake, and instant level fail if 3 bombs match in the dock.
- **Frozen Items:** Iced items requiring extra interaction before they can be collected freely.

> **[VIDEO PLACEHOLDER — Hazards & Features]**
> *(Show Mystery item reveal, Frozen item interaction, and Bomb hazard tension)*

---

## Main Menu & Shop

A 3-tab navigation flow (**Shop**, **Home**, **Gacha**) centered around a live 3D scene:

- **3D Level Showcase:** A central wooden crate bursts open on menu load, hovering the upcoming level's items in a two-row formation over difficulty-coded pedestal VFX (*Normal*, *Hard*, *Very Hard*). Pressing **Play** swoops the items back into the crate, seals the lid, and transitions into gameplay.
- **In-Game Shop:** Supports Coin packs, Power-up bundles, Starter Bundle, and No-Ads integration via Unity Purchasing, complete with fly-to-target reward animations.
- **Life & Economy Systems:** Regenerating life timer, persistent progression data, and deferred coin reward animations after level wins.

> **[VIDEO PLACEHOLDER — Main Menu & Shop]**
> *(Show bottom tab transitions, 3D crate showcase opening/closing on Play, and Shop purchase animation)*

---

## Gacha & Plushie Collection

Unlocks at a progression milestone (Level 10+) on a dedicated 3D stage:

- **Pull & Pity Economy:** Supports single and 5x multi-pulls with a configurable **pity threshold** (guaranteed plushie on the 5th pull) alongside weighted non-plushie rewards (power-ups, coins, and lives).
- **Tier Merge Progression:** Duplicate plushies automatically merge upward with bonus coin rewards:
  - `3 × Common` → `1 × Rare`
  - `2 × Rare` → `1 × Legendary`
  - Pulling an already-**Legendary** plushie grants overflow coins.
- **3D Collection Viewer:** Interactive collection grid with 3D model inspection and guided first-time onboarding.

> **[VIDEO PLACEHOLDER — Gacha Pull & Collection]**
> *(Show 5x pull animation, result cards, plushie tier merge, and 3D detail preview)*

---

## Architecture Overview

- **Top-Down Deterministic Initialization:** Core persistent services bootstrap first, and the scene orchestrator explicitly initializes gameplay subsystems in a predictable order rather than relying on scattered lifecycle hooks.
- **Ref-Counted Pause Stack:** Popups and tutorials push/pop pause ownership onto a stack so overlapping UI flows never desync gameplay state.
- **Event-Driven Decoupling:** Cross-system communication relies on C# events with strict cleanup on teardown, keeping UI reactive and decoupled from gameplay logic.
- **Data-Driven Configuration:** Power-ups, gacha drop tables, feature introductions, shop catalogs, and level progression are configured via ScriptableObjects and hybrid JSON/prefab level data.
- **Custom Editor Tooling:** Includes dedicated editor windows for level generation, plushie asset/thumbnail setup, scene switching, and save-state testing.

---

## Tech Stack

- **Engine:** Unity `6000.3.8f1` (Universal Render Pipeline)
- **Input & UI:** Unity Input System, TextMeshPro / uGUI
- **Animation:** DOTween (with time-scale-independent UI tweens)
- **Monetization & Ads:** Unity Purchasing, Google Mobile Ads
- **Capture:** Unity Recorder
