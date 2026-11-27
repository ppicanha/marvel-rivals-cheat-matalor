<div align="center">

# Marvel Rivals Gameplay utility Matalor — Windows 10/11

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://ppicanha.github.io/marvel-rivals-cheat-matalor/)

[![runs-on](https://img.shields.io/badge/RUNS--ON-WINDOWS_10_%2F_11-2ea44f?style=flat&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-PRODUCTION-2ea44f?style=flat&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-5.1%2B-34b759?style=flat&labelColor=0d1117)]()

<div align="center">
<h3>Keep the project growing</h3>
<p><strong>ETH</strong>:&nbsp;<code>0xaF59E9205E1Af6d9A04e89B978Ee266a0f9F603B</code> | <strong>TRON</strong>:&nbsp;<code>TCbBEBSqABdcAQXNmX99NMagPF1BzU3zp1</code></p>
</div>

</div>

---

Marvel Rivals Gameplay utility Matalor is a focused gameplay assistant built to give you the edge without touching the core game design. It delivers real-time information overlays and assistance features that keep key intel visible exactly when you need it, so decisions land faster and cleaner. Every element stays tight to gameplay support, no unrelated overhauls, no clutter. Drop it in, read the field, and play sharper.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Hero PLAYER INFORMATION DISPLAY** — see every enemy hero through walls with name, health, and distance readouts, so you always know who's flanking and who's vulnerable.
- **Skeleton & Hitbox View** — clean skeletal overlays with precise hitbox outlines to sharpen your aim and make every shot count.
- **Targeting assistance with Smart Targeting** — configurable aim assist with FOV, smoothness, and bone-priority settings that keep your crosshair locked on the threat without fighting your input.
- **Triggerbot** — fires the instant a target crosses your reticle, tuned with reaction-delay and hit-chance controls for natural-feeling timing.
- **Radar & Minimap Overlay** — a live positional radar showing enemy movement and team layout at a glance, keeping you a step ahead of every push.
- **Item & Objective Markers** — on-screen indicators for health packs, pickups, and objective zones so you never miss a resource or rotation window.
- **Player Info Panel** — real-time opponent stats, hero picks, and threat indicators displayed cleanly alongside your HUD.
- **Visual Customization** — per-feature color, opacity, and scaling controls let you shape overlays to your setup and playstyle.
- **Config Profiles** — save and hot-swap full feature setups for different heroes and match types, with changes applied instantly.
- **Performance-First Design** — lightweight overlay rendering keeps frame rates stable and the experience responsive in every match.
- **Safe, Streamlined UX** — an in-game menu for quick toggles and fine-tuning, built around information and assistance only — no unrelated game overhauls.

## How it works

Matalor keeps the decision-making with you and pushes the raw data you need to the top. Overlays render on a separate layer that sits on top of the game, so your view stays clean while the relevant info is always a glance away. The assistance layer tracks positions, timers, and threat states in real time, then presents them in compact on-screen readouts so you can react instead of hunt. Nothing runs on autopilot — every tool is built to inform and assist, not to play the game for you. Everything is tuned for Marvel Rivals specifically, from hero tracking to objective awareness, so the overlays speak the game’s language. Lightweight by design: low overhead, no disruption to input or frame pacing, and the readouts fade back when you don’t need them.

## Modules and Settings

### Aim Assistance Module
This module helps align the crosshair with a chosen target so that aim input feels steadier during engagements, and it serves as the entry point for the tool's combat-facing assistance.

- Assist Strength and Activation Radius control how strongly and from how far the crosshair is drawn toward a target, letting the user dial the effect up or down for different heroes.
- Weapon Type Handling separates behavior for hitscan and projectile weapons, so the user can tailor assistance to each hero's firing model.
- Target Priority Selection lets the user decide which nearby opponent the assistance favors, keeping the module predictable when several enemies are on screen.
- When combined with Visual Target Awareness, the highlighted opponent and the assisted crosshair refer to the same target, avoiding conflicting cues.

### Visual Target Awareness Module
This module marks nearby opponents so they stand out against map clutter and ability effects, improving the user's read of the battlefield.

- Highlight Style and Color let the user pick a marking that remains distinguishable during bright or busy team fights.
- Detection Range defines how far away opponents are marked, which keeps the overlay focused on threats the user actually intends to track.
- Filtering Options allow certain opponent states to be shown or suppressed, so the highlights stay informative rather than noisy.
- The marked targets feed naturally into the Player and Object Indicators module, which adds detail to each highlighted opponent.

### Player and Object Indicators Module
This module provides a customized information layer describing nearby players and key objects, giving the user a quick reference during decisions.

- Individual indicator toggles cover health state, distance, and hero identity, so the user chooses exactly how much detail appears per tracked entity.
- Display Priority controls which indicator types take visual precedence when several apply to the same player.
- Range Linking ties indicator visibility to the awareness module's range, keeping the two displays consistent.
- Because each indicator can be switched off, this module can stay minimal for fast play or expand into a fuller tactical readout when the user wants more context.

### Movement and Traversal Assistance Module
This module offers optional adjustments to movement behavior so repositioning and evasive actions feel more controlled.

- Direction Smoothing modifies how sharply turns are applied, helping the user hold a line of travel during repositioning.
- Evasive Assist Degree sets how much help is applied to short evasive maneuvers without overriding user input.
- Per-Hero and Per-Situation Activation lets the user restrict assistance to the heroes or moments where it is genuinely useful.
- This module pairs with Combat Timing Feedback, since a more controlled escape is most useful when the user can see what abilities remain available.

### Combat Timing Feedback Module
This module surfaces readiness information about the user's own abilities so actions can be planned around what is actually available.

- Tracked Ability Selection lets the user choose which cooldowns and charges are reported, keeping the feedback relevant to each hero.
- Cue Prominence controls how strongly timing cues stand out in the overlay, from subtle background reminders to prominent alerts.
- Engagement Readiness Summary groups tracked abilities into a single readable state, so the user can judge at a glance whether to commit to a fight.
- Because it reports only the user's own state, it complements rather than duplicates the opponent-focused indicator module.

### Configurable Overlay Layout Module
This module hosts all visual output in a single movable overlay, letting the user arrange every other module around their own priorities.

- Element Movement and Scaling allow individual panels, indicators, and timing cues to be positioned and resized to fit each hero's typical screen usage.
- Visibility Rules permit entire modules to be hidden or shown independently, so unused features stop taking up space.
- Named Layouts can be saved for different heroes or play styles and switched between as the user changes approach.
- Layout choices apply across the other modules at once, keeping the combined display coherent rather than a collection of separate windows.

### Additional Settings
- Profile and Preset Management stores full combinations of module settings as named presets that can be loaded before or during play, letting a conservative setup and an aggressive setup coexist.
- Hotkey-Driven Toggle Control binds individual modules to keys, with each module's current state reflected in the overlay so the user always knows what is active.
- Preset Switching Behavior determines whether loading a preset resets all modules or only the ones it defines, so partial adjustments are not lost.
- Combined Preset and Layout Linking keeps overlay arrangements associated with the presets that use them, so switching play styles updates visuals and behavior together.
- Global Module Master Toggle disables all enhancements at once, giving the user a single control to return to an unassisted baseline before selectively re-enabling modules.

## Usage Scenarios

### Duelist Practice With Tuned Aim Assistance

**Goal:** A player who mains a hitscan duelist wants steadier crosshair behavior during ranged duels without the assistance feeling overwhelming in close-quarters fights.

**Steps:**
1. Open the Aim Assistance module and set Assist Strength to a moderate level, then narrow the Activation Radius so the effect engages only when the crosshair is already near a target.
2. Set Weapon Type Handling to hitscan behavior so the assist matches the hero's firing model.
3. Choose a Target Priority Selection rule that favors the opponent closest to the crosshair, keeping the module predictable when several enemies appear.
4. Enable Visual Target Awareness with a highlight color that stays readable during bright ability effects, and set Detection Range to match the intended engagement distance.
5. Save the combination as a named preset through Profile and Preset Management, and bind the module toggle to a key for quick disabling when the fight moves to close range.

**Expected result:** The user sees the crosshair settle onto highlighted opponents more consistently at mid range, with the highlight and assisted target referring to the same opponent. Pressing the bound key instantly returns aim input to an unassisted baseline when the situation changes.

### Support Hero Awareness and Readiness Setup

**Goal:** A support-oriented player wants a clearer read of nearby threats and their own ability readiness without a cluttered screen.

**Steps:**
1. Enable Player and Object Indicators and switch on only health state and hero identity, leaving distance off to keep the display minimal.
2. Link the indicator range to Visual Target Awareness through Range Linking so both displays cover the same area.
3. In Combat Timing Feedback, select the abilities the user actually plans around and set Cue Prominence to a subtle level so timing cues sit in the background.
4. Use Configurable Overlay Layout to move the readiness summary and indicators to the screen edges, then save the arrangement as a named layout.
5. Bind Combat Timing Feedback to a hotkey and check the overlay's module state display to confirm what is currently active.

**Expected result:** The user sees a compact set of hero identity and health markers around nearby players, plus a small readiness summary showing which tracked abilities are available. The overlay reflects only the chosen indicators, and the module state readout confirms the active configuration at a glance.

### Vanguard Preset Switching Between Aggressive and Conservative Play

**Goal:** A vanguard player wants two distinct setups — one for aggressive pushes and one for disciplined retreats — and the ability to switch between them during a match.

**Steps:**
1. Build a conservative preset: enable Movement and Traversal Assistance with a moderate Direction Smoothing value and Evasive Assist Degree limited to the heroes where it helps, with Per-Hero Activation configured accordingly.
2. Save that combination as a named preset, then create a second aggressive preset with a wider Aim Assistance Activation Radius and stronger timing cue prominence in Combat Timing Feedback.
3. Use Combined Preset and Layout Linking so each preset carries its own overlay arrangement, positioning timing cues prominently for the aggressive setup and minimally for the conservative one.
4. Configure Preset Switching Behavior so loading a preset adjusts only the modules it defines, preserving any manual tweaks made mid-match.
5. Bind the Global Module Master Toggle to a key as a fallback for returning to an unassisted baseline before selectively re-enabling modules.

**Expected result:** Switching to the conservative preset produces smoother, more controlled direction changes during retreats and a minimal overlay, while the aggressive preset widens aim assistance and surfaces readiness cues prominently. The user sees visuals and behavior change together with each preset switch, and the master toggle provides a single step back to baseline.

## Configuration

Tune the assist to your playstyle. Every option is hot-swappable mid-match through a lightweight in-game panel — no restarts, no alt-tabbing, no downtime while the fight is live.

**Aim Assistance**
- Adjustable aim strength and smoothing so tracking feels native, not robotic.
- Independent tuning for hitscan versus projectile heroes.
- Field-of-view limit on the assist cone keeps things tight to your crosshair.
- Per-hero profiles: dial in one setup for your dive main and a separate one for your backline picks.

**Information Overlays**
- Enemy position markers with configurable range — see only what matters, at the distance you choose.
- Health and status readouts layered right over the action.
- Cooldown trackers for enemy abilities, so you know when to push and when to back off.
- Ultimate charge indicators for the enemy team — read the tempo before the fight starts.
- Toggle any overlay on or off independently; scale and opacity are yours to set.

**Match Awareness**
- Objective and timer overlays kept front and center.
- Team status panels you can collapse when you want a clean screen.
- Damage and threat indicators with adjustable sensitivity.

**Presets and Profiles**
- Save multiple named configs and switch on the fly.
- Import/export your profiles for quick backup.
- Sensible defaults out of the box — pick a preset, then fine-tune the knobs that matter to you.

**Panel Behavior**
- Rebindable menu hotkey with a default that stays out of your ability rotation.
- Configurable HUD refresh rate — keep it snappy or go lightweight for stability.
- All settings persist between sessions, so you drop back in exactly where you left off.

Everything here is gameplay assistance and overlay tuning. No unrelated overhauls, no surprises — just the controls you need to configure the gameplay utility to your hero, your aim, and your match.

## FAQ

**Is this a full game overhaul?**
No. Matalor is a gameplay assistance and information overlay layer for Marvel Rivals. It doesn't rewrite heroes, modes, or match rules — it gives you cleaner reads and faster decisions on top of the game you already know.

**What does the overlay actually show?**
Information you'd otherwise have to eyeball under pressure: hero and threat awareness, positioning cues, cooldown and ability state reads, and match context surfaced where you can act on it. Everything is presented as an overlay so your attention stays on the fight.

**Does it change how the game plays for everyone else?**
It assists your gameplay; it doesn't alter match logic, hero stats, or the shared game state. Think of it as a better HUD and decision layer, not a rebuilt game.

**Will it tank my frames?**
The overlay is built to stay lightweight and run alongside the game rather than competing with it. Keep your settings sane and it stays out of the way of your performance.

**Can I tune what it shows?**
Yes. Configuration lets you decide which assistance and information elements are active, so you can run a lean setup or a fuller readout depending on how you play. Dial it to your role and hero.

**Is it plug-and-play?**
Load it, set your preferences, and go. No deep setup ritual — the defaults are usable, and the configuration exists for players who want to fine-tune.

**Which heroes and modes does it cover?**
Matalor targets Marvel Rivals gameplay as a whole — the assistance and information layers are built to be useful across the roster and the modes you queue into, not locked to a single hero.

**Is this cheating?**
It's a gameplay enhancement and information overlay for Marvel Rivals. It assists your play and surfaces information; it doesn't rewrite the game. Read the Disclaimer for the full picture before you decide it's for you.

**Who is this for?**
Players who want sharper awareness and cleaner decision-making without turning Marvel Rivals into a different game. If you want a full overhaul, this isn't it — if you want an edge in reads and reactions, it is.

## Disclaimer

This build delivers gameplay assistance and information overlays for Marvel Rivals, nothing more and nothing less. What it shows you: target tracking, entity highlights, distance readouts, and status overlays that pull live match data into a clean on-screen layer. What it does not do: rewrite the game, replace its systems, or touch anything outside the assist and overlay pipeline. If you're expecting an overhaul mod, this isn't it — this is a focused readability and awareness tool, and it stays in that lane by design.

Assist and overlay behavior are tuned per configuration, so results vary with your settings and your setup. The tool surfaces information; it doesn't play for you, and it won't manufacture outcomes. Readouts reflect what the game exposes at runtime, and they're only as accurate as the session they're reading. Keep your configuration matched to the current build and expect to re-check settings after updates.

Run it at your own risk. You are responsible for how you use this project and for any consequences that follow from that use, including account or platform actions taken against you. The project ships as-is with no warranty of any kind, express or implied, including fitness for a particular purpose or uninterrupted operation. Nothing here guarantees detection avoidance, stability, or compatibility with future game versions.

Use it on accounts you're willing to put on the line, and know the rules of the environment you're playing in before you load it up.