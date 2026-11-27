<div align="center">

# Tap Simulator Reborn — Game Enhancer for Windows

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://sugan152378-afk.github.io/tap-simulator-reborn/)

[![channel](https://img.shields.io/badge/Channel-Active-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/Os-Win_11-84cc16?style=for-the-badge&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/Ps-5.1%2B_%2F_7%2B-a3e635?style=for-the-badge&labelColor=0d1117)]()

<div align="center">
<h3>Buy me a coffee</h3>
<p><strong>BTC</strong>:&nbsp;<code>19t6pQjG1NAyDTcXHaFch6vTh7wG5qe62t</code> | <strong>TRON</strong>:&nbsp;<code>TCvnJhYPyZWemYdDK1gej7C8BLUyy9nzH9</code></p>
</div>

</div>

---

Tap Simulator Reborn sharpens the core loop without touching what makes it tick, layering in real-time gameplay assistance and clean information overlays that keep every tap meaningful. Track your progress at a glance with on-screen stats and feedback that surface exactly what matters, when it matters. The enhancements stay focused on clarity and control, so you spend less time guessing and more time optimizing your run. Nothing extraneous, nothing overhauled—just a tighter, smarter tap experience built on the original.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Precision tap engine** — registers every input with tight timing so your taps land exactly when you mean them to. No dropped inputs, no phantom clicks.
- **Live stat overlays** — real-time tap rate, combo counters, and session totals rendered right on screen while you play. Read your performance without breaking rhythm.
- **Configurable tap feedback** — visual and audio cues fire on every registered tap so you always know the input counted.
- **Session tracking** — tracks taps per session, peak rate, and streaks, then surfaces the numbers in a clean in-game panel.
- **Heads-up info layer** — key metrics stay visible in a lightweight overlay that never blocks the play area.
- **Tunable behavior** — timing windows, overlay placement, and feedback intensity are all adjustable, so the assist layer fits your setup instead of fighting it.
- **Low-overhead runtime** — built to sit alongside gameplay without dragging frame rate or adding input latency.
- **Reborn core** — rebuilt input handling and overlay rendering for consistent behavior across sessions.

## How it works

Tap Simulator Reborn layers a lightweight assist loop on top of the game you already know. It reads the session state the game exposes, keeps a live model of taps, multipliers, and upgrade payouts, and turns that into decisions you can act on immediately.

**Assisted tapping.** The auto-tap engine fires inputs at a controlled cadence instead of mashing blindly. You set the pace, it handles the repetition, and the game receives normal input events — no memory patching, no process injection.

**Live information overlays.** An on-screen panel tracks your current tap value, multiplier stack, and upgrade break-even points in real time. Numbers update as the game state changes, so you always see what the next purchase actually gets you.

**Payout and upgrade math.** The overlay does the boring arithmetic: cost per tap gained, time-to-afford for the next tier, and whether a multiplier or a flat upgrade wins right now. It surfaces the answer; you make the call.

**Session awareness.** The assistant watches for state changes — rebirths, resets, new upgrade tiers — and recalibrates its recommendations on the fly. Nothing is hardcoded to a single save or progression point.

**Configurable behavior.** Tap rate, overlay position, and which readouts are visible are all adjustable, so the assist fits your play style instead of dictating it.

Everything runs alongside the game, not inside its balance. Tap Simulator Reborn assists and informs — the progression curve stays the game's own.

## Modules and Settings

### Tap Automation Module
Controls the continuous generation of taps for the active tap-simulator game, reducing the need for repeated manual clicking during a session.
- A tap rate control sets the pace at which automated taps are produced, letting users choose a slower, steady rhythm or a faster output.
- Start and pause controls let users activate or halt the routine at any point during play without closing the game window.
- Activation behavior options determine whether automation begins immediately on launch or waits for a manual trigger.
- The module reports its current running state so users can confirm automation is active before stepping away.

### Auto-Upgrade Module
Handles purchasing of in-game upgrades that become affordable, so progression continues without navigating menus manually.
- Inclusion and exclusion toggles let users define which upgrade types the module may purchase, keeping unwanted upgrades untouched.
- Priority ordering lets users rank upgrade categories so lower-priority purchases wait until preferred ones are handled.
- A continuous purchase option repeats upgrade checks during the session, while a single-pass mode limits buying to one sweep.
- The module skips upgrades that are not yet affordable and picks them up on a later check, with each purchase reflected in the activity log.

### Tap Value Settings Module
Adjusts how tap output is treated within the enhancement, giving users control over the strength of the simulated taps.
- Multiplier-related settings tune the tap output the game receives while the feature is active.
- Values can be adjusted per session and reverted to defaults when a user prefers standard behavior.
- Changes take effect on the next generated tap, so users can fine-tune output while watching the overlay for feedback.
- Because tap value settings feed directly into the automation module, adjusting them changes the result of every automated tap without altering the configured tap rate.

### Profiles and Presets Module
Stores complete configurations as named profiles so users can move between setups without rebuilding settings each time.
- Each profile bundles tap automation rate, upgrade preferences, tap value settings, and toggle states together.
- Loading a profile applies its stored settings immediately, and the active preset is shown in the overlay.
- Profiles can be created for different play goals or tap-simulator titles, keeping unrelated setups separated.
- The module works alongside per-game configuration switching so the correct profile follows the game in use.

### Overlay and Hotkey Module
Provides on-screen feedback and keyboard control so users can monitor and steer the enhancement without leaving the game.
- The overlay displays automation state, recent tap activity, and which features are currently enabled.
- Position and visibility options let users move or hide the overlay to keep the game view clear.
- Hotkey bindings can be assigned to start, stop, or switch automation, and rebinding is available when a conflict occurs.
- Collectively, the overlay and hotkeys give users continuous awareness and immediate control over the settings managed in the other modules.

### Activity Logging Module
Records session events so users can review what the enhancement did and refine their settings.
- The log captures automation start and stop events, upgrade purchases, and setting changes.
- Entries can be reviewed after a session to spot unexpected behavior and adjust the related module accordingly.
- Users can clear the log when starting fresh or export it for their own records.

### Additional Settings
- Per-game configuration switching associates a separate setup with each tap-simulator title, applying the matching configuration automatically when the active game changes.
- A session reset option returns tap rate, tap value, and upgrade preferences to a clean starting point.
- Overlay refresh behavior adjusts how frequently status information updates during play.
- Hotkey conflict checking warns when a new binding overlaps with an existing assignment.
- A startup behavior option controls whether automation and overlay begin on launch or wait for user action.

## Usage Scenarios

### Long Overnight Progression Run
**Goal:** Keep taps flowing and upgrades purchasing while the user steps away from the game for an extended session.
**Steps:**
1. Open the Tap Automation Module and set a steady tap rate control value that suits a long unattended run.
2. Set activation behavior to begin immediately on launch, then confirm the module reports its running state as active.
3. In the Auto-Upgrade Module, enable inclusion toggles for the preferred upgrade types, rank priority ordering, and turn on the continuous purchase option.
4. Adjust the overlay refresh behavior and confirm the overlay shows automation state and recent tap activity.
5. Bind a hotkey for pausing automation in case the user returns and wants to stop the routine quickly.

**Expected result:** The user returns to find the activity log listing automation start events and a series of upgrade purchases, with the overlay still displaying the active automation state and recent tap activity.

### Fine-Tuning Tap Output During a Session
**Goal:** Experiment with different tap output strengths while keeping the tap rhythm unchanged and watching feedback live.
**Steps:**
1. Start automated tapping from the Tap Automation Module at a comfortable rate.
2. Open the Tap Value Settings Module and adjust multiplier-related settings, watching the overlay for feedback after each change.
3. Confirm that changes take effect on the next generated tap without altering the configured tap rate.
4. Save the tuned combination as a named profile in the Profiles and Presets Module for later reuse.
5. If the results are not preferred, revert values to defaults using the session reset option.

**Expected result:** The user sees the tap output change on subsequent automated taps while the tap rate stays fixed, then has a saved profile capturing the preferred settings and a clean reset path.

### Switching Between Two Tap-Simulator Titles
**Goal:** Use separate settings for two different tap-simulator games so rates and upgrade rules never carry over unintentionally.
**Steps:**
1. Create a named profile for the first game with its tap rate, upgrade preferences, tap value settings, and toggle states in the Profiles and Presets Module.
2. Associate that setup with the first game using per-game configuration switching.
3. Repeat the process for the second game with a different profile and matching association.
4. When switching games, verify that the overlay shows the active preset matching the game now in use.
5. Assign hotkeys for start and stop so automation can be controlled immediately after each switch.

**Expected result:** Each time the active game changes, the matching configuration applies automatically, the overlay displays the correct active preset, and the activity log records the setting changes for review.

## Configuration

Everything in Tap Simulator Reborn is driven by a single config file, loaded on startup and hot-reloadable mid-session. No recompiles, no restarts, no digging through source. Change a value, save, and the overlay updates live.

**Config location and format**

The config lives at `config/tapsim.toml` next to the executable. Plain TOML, commented defaults, and it ships fully populated — so you only touch what you actually want to tune. Unknown keys are ignored with a warning instead of crashing, so a stale config never bricks your session.

**Assistance toggles**

Each gameplay assist is an independent switch under `[assist]`. Enable only what you want:

- `auto_tap` — automated tapping at a configurable interval, off by default
- `tap_multiplier` — scales tap output, capped by `max_multiplier`
- `combo_guard` — holds your combo counter through brief pauses
- `idle_accrual` — keeps passive gains ticking while the overlay is hidden
- `precision_mode` — narrows timing windows for tighter, more deliberate input

Every toggle defaults to off. Nothing changes your play until you flip it on.

**Information overlays**

Overlay modules live under `[overlay]` and are pure read-only displays — they inform, they don't interfere:

- `tap_rate` — live taps-per-second readout
- `combo_timer` — remaining combo window, color-coded
- `session_stats` — taps, peak rate, and uptime for the current session
- `gain_breakdown` — per-source income split
- `position` and `scale` — anchor the overlay to any screen corner and size it to taste

Set `enabled = false` on any module to drop it entirely. `opacity` controls the whole overlay layer from 0.1 to 1.0.

**Profiles and presets**

Config supports named profiles via `[profiles.<name>]`. Switch with a single keybind or the `--profile` startup flag. A `minimal` preset (stats only) and a `full` preset (all overlays, no assists) ship in the box as starting points — copy one and tune from there.

**Hot reload and validation**

Save the file and the running instance picks up changes within a second. Invalid values are rejected individually and logged with the offending line, so one bad number won't take down the rest of your setup. Defaults are restored for any key that fails validation. Run with `--validate-config` to check a file before a long session.

**Keybinds**

Bindings under `[keys]` accept single keys or modifier combos and cover overlay toggle, profile cycling, and assist master-switch. Conflicts are flagged at load time so you never end up with a dead binding.

## FAQ

**Is this a full game overhaul?** No. Tap Simulator Reborn delivers gameplay assistance and information overlays on top of the existing game. It does not replace game systems, rewrite balance, or alter core mechanics. What you see is what the game gives you — we just make it readable and actionable.

**What does the overlay actually show?** Live stats, tap efficiency readouts, progress and milestone tracking, and contextual cues surfaced directly in your session. Everything is designed to inform decisions in real time, not to play the game for you.

**Will this get me flagged or banned?** The tool is built around information display and assistance, not exploitation. Still, you are responsible for how you use it. Read the Disclaimer before running anything. If a game update changes the rules, assume nothing and verify.

**Does it work with the current game version?** Tap Simulator Reborn tracks the live game. When the game patches, the overlay may lag until it's updated. Check the version notes before reporting bugs — mismatches are almost always version drift, not magic.

**Why are my numbers off or the overlay blank?** Nine times out of ten it's a config mismatch or a stale session. Confirm your configuration matches the current game build, restart the session, and re-check. If it persists, it's a bug worth reporting with your config and version.

**Can I tune what's displayed?** Yes. The Configuration section covers toggles, thresholds, and display options. Trim the overlay to what you actually use — a lean HUD beats a cluttered one every time.

**Is this safe to run?** It's built for assistance and information only, with no game-file modification. Treat it like any third-party tool: run it at your own risk, keep backups of your config, and don't blind-trust updates. The Disclaimer is short — read it.

## Disclaimer

Tap Simulator Reborn is built as a gameplay assistance and information tool. It delivers overlays, stat readouts, and quality-of-life feedback on top of the game you're already playing — nothing more, nothing less. It does not rewrite core game logic, replace assets, or overhaul mechanics, and it isn't designed to.

What the tool does: surface live gameplay information through overlays, streamline repetitive input for taps and similar actions, and help you read your progress at a glance. What it doesn't do: alter the game's balance, unlock content, or modify anything beyond what's needed for those assists.

Use it at your own discretion. You're responsible for how you run it, where you run it, and whether it fits the rules of the environment you're playing in. The project is provided as-is, with no guarantees of fitness for a particular purpose and no liability for outcomes tied to its use. If a game update changes behavior, overlays or assists may lag until they're adjusted — that's the nature of enhancement tooling.

Bottom line: Tap Simulator Reborn assists your play and feeds you information. It doesn't rebuild the game, and it doesn't pretend to.