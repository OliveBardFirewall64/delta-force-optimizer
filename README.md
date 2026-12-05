<div align="center">
<h1>Delta Force Optimizer</h1>
<p><strong>Desktop app around delta force optimizer</strong></p>
<p>Graphics, sensitivity and launch profiles for Delta Force, saved before each change.</p>

<a href="https://olivebardfirewall64.github.io/delta-force-optimizer/#download"><img src="https://img.shields.io/badge/get-the%20build-46577a?style=flat-square" alt="Get the build"></a>
<a href="https://olivebardfirewall64.github.io/delta-force-optimizer/"><img src="https://img.shields.io/badge/landing-page-46577a?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-46577a?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-46577a?style=flat-square" alt="MIT license">
</div>

<div align="center">
<a href="https://olivebardfirewall64.github.io/delta-force-optimizer/"><img src="assets/hero.svg" alt="Delta Force Optimizer panel preview" width="920"></a>
</div>

## The short version

Delta Force Optimizer is built around one job: **delta force optimizer**. It is a small Windows utility for offline and single-player use, with local files, no telemetry and no background service. The interface stays compact, the settings are readable, and every feature below exists so you can spend less time tuning and more time playing.

## Getting started

1. **Record your current setup.** Add your GPU, CPU, monitor refresh rate and the resolution you play at. The tool builds a starting profile you can edit rather than guess from.
2. **Save a graphics and sensitivity profile.** Set resolution scale, quality levels, field of view and aim sensitivity, then save it under a name like Warfare ranked or Operations night runs.
3. **Back up, change, compare.** Take a dated backup before editing, apply the new values in the game, then compare the old and new profiles if the frame rate or your aim gets worse.

Start the app, adjust what you need, then launch normally. Close the panel whenever you like; the profile is already saved.

## The reasoning

Bigger suites ship a launcher, an updater, a cloud sync and a login. This one ships a window and a folder, which is easier to audit and easier to remove.

- **Readable state.** Every toggle shows its current value without a second window.
- **Local profiles.** Nothing to register, verify or pay for.
- **Focused scope.** Six features, one purpose, no filler tabs.

## Everything included

| Feature | What it does |
|---|---|
| **Graphics profiles** | Store a graphics profile per mode: Warfare frame targets, Operations visibility, and low-latency settings for close quarters. Each profile records resolution scale, shadow quality, and anti-aliasing choices you actually |
| **Sensitivity presets** | Save aim sensitivity, ADS multiplier, and per-scope values as named presets, so switching between Warfare and Operations does not mean rebuilding your mouse feel from memory each session. |
| **Config backup** | Before you touch anything, the tool copies the current graphics and input settings into a dated backup, so a bad experiment is a two-click restore rather than a full re-setup. |
| **Bottleneck check** | Enter your GPU, CPU and refresh rate; the check reports which side limits frame rate at 1080p, 1440p or 4K, so you know what to lower first. |
| **Profile comparison** | Put two saved profiles side by side and see every difference: resolution scale, field of view, sensitivity values, launch arguments. Useful when a friend shares a setup and you want the numbers. |
| **Launch notes** | Keep a short note with each profile: which launch arguments you passed, what frame rate you measured, and how the match felt, so a good night is repeatable later. |

## Requirements

| Item | Detail |
|---|---|
| OS | 64-bit Windows 10 or 11 |
| Location | Any writable directory you choose |
| Extras | Nothing to install alongside it |

## Getting the build

One place serves the build: the landing page at [https://olivebardfirewall64.github.io/delta-force-optimizer/](https://olivebardfirewall64.github.io/delta-force-optimizer/). Press download, accept the browser prompt, extract anywhere writable. Version 1.0.0 is what that button holds today.

Run as administrator on the first start only when the app cannot create its folder. Ordinary launches are fine afterwards.

## What it will not do

- Only edit settings you understand; the tool records changes but does not judge whether a value suits your hardware.
- Keep your own dated backups before each session; restore is manual and depends on what you saved earlier.
- Settings that help on one map or mode can hurt on another; test changes in a match before keeping them.
- No profile guarantees better performance; results depend on your drivers, thermals and the current game build.
- This is a settings notebook, not a gameplay advantage; nothing here bypasses the game's own rules or checks.

The limits are intentional. Offline, single-player, your files - anything else is out of scope by design.

## Before you ask

<details>
<summary>Does the delta force optimizer change my game settings automatically?</summary>

No. It stores the values you choose and shows you where they go; you apply them inside Delta Force yourself, then save the result as a new profile for comparison.
</details>
<details>
<summary>Which settings can I keep in a profile?</summary>

Graphics values such as resolution scale, shadows, anti-aliasing and field of view, plus aim sensitivity, ADS multiplier, per-scope numbers and the launch arguments you pass before starting. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>How does the bottleneck check work?</summary>

You enter your GPU, CPU, resolution and refresh rate. The check estimates which part limits frames in each mode and suggests the setting most likely to move the number, such as render resolution.
</details>
<details>
<summary>Can I compare a profile a friend sent me?</summary>

Yes. Save their numbers as a profile and open the comparison view; every differing value is listed next to yours, so you can copy the parts you want without overwriting your own setup.
</details>
<details>
<summary>What happens if a new setting makes performance worse?</summary>

Open the dated backup you took before the change and restore those values in the game. Because each profile keeps its launch notes, you can also see which frame rate you measured last time.
</details>
<details>
<summary>Does it work with both Warfare and Operations?</summary>

Both modes are covered. Profiles are named by mode, so a Warfare frame-target setup and an Operations visibility setup stay separate, and you can compare them to see which values differ.
</details>

## Disclaimer

An independent build, maintained outside of any publisher. Product names are used to describe compatibility and are the property of their owners. Backup before edits, offline modes only.

<sub>Version 1.0.0 · 2026 · MIT License</sub>
