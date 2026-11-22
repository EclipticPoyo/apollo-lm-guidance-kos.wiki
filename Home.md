# LM Guidance Computer: Pilot's Manual

**Manual for release [v1.3.2](https://github.com/EclipticPoyo/apollo-lm-guidance-kos/releases/tag/v1.3.2)** · [Download as PDF](https://github.com/EclipticPoyo/apollo-lm-guidance-kos/blob/main/docs/MANUAL.pdf) · [Source code](https://github.com/EclipticPoyo/apollo-lm-guidance-kos)

How to fly a powered descent and landing in Kerbal Space Program (KSP) with an Apollo-style Lunar Module (LM) guidance computer, written in kOS and built for Realism Overhaul (RO) and the Sol planet pack. For installation see the [README](https://github.com/EclipticPoyo/apollo-lm-guidance-kos#readme).

The Apollo Lunar Module (LM) was flown by the Apollo Guidance Computer (AGC), and the crew talked to it through the **DSKY** (display and keyboard, said "diskey"): a small panel of numeric displays, warning lamps and a keypad. This computer gives you that panel as a window, and the same descent software behaviour behind it. It recreates what the crew saw and did; it does not emulate the AGC's hardware. The guidance is ported from *Luminary 099*, the name of the LM software on Apollo 11. A second profile, "J-class", follows *Luminary 210*, flown on Apollo 15 to 17.

> **Not guaranteed.** It was developed and flown on one lander (an RO LM with the descent engine LMDE, the Lunar Module descent engine) in one setup: Sol with Mirage and TiltEm, Realism Overhaul and kOS 1.6.0.1. Nothing else has been tested, and it may not work at all elsewhere. You fly it at your own risk.

A one-page [quick reference](Quick-Reference#appendix-a-quick-reference) and a [glossary](Glossary#appendix-b-glossary) of the Apollo terms are at the end.

## Contents

- [1. Before you start](#1-before-you-start)
- [2. The flight at a glance](#2-the-flight-at-a-glance)
- [3. Starting up](#3-starting-up)
- [4. Planning the descent](#4-planning-the-descent)
- [5. Flying the descent](#5-flying-the-descent)
- [6. The DSKY](The-DSKY#6-the-dsky)
- [7. Alarms and refusals](Alarms-and-Settings#7-alarms-and-refusals)
- [8. Settings](Alarms-and-Settings#8-settings)
- [9. Differences from the real LM](Differences-and-Help#9-differences-from-the-real-lm)
- [10. If something goes wrong](Differences-and-Help#10-if-something-goes-wrong)
- [Appendix A: Quick reference](Quick-Reference#appendix-a-quick-reference)
- [Appendix B: Glossary](Glossary#appendix-b-glossary)

## 1. Before you start

You need:

- the mods above (TiltEm tilts the Moon's spin axis; the computer allows for it by building the spin from the north pole);
- a lander with a kOS processor, a descent engine and RCS thrusters for ullage, in a bound lunar orbit above the powered-descent altitude, for example 110 km circular;
- no time warp running, and no maneuver nodes you want to keep (or tick "Replace existing maneuver nodes" in the planner).

## 2. The flight at a glance

| # | Step | What you do |
|---|---|---|
| 1 | In orbit | Bound lunar orbit, no time warp. Type `RUN plan.` |
| 2 | Plan | Pick a site, press **PLAN**, then **SEND**, and close the planner with the cross in its corner |
| 3 | Deorbit | Fly the plane-change node (if any) and the DOI node yourself, warping to each. DOI, descent orbit insertion, is the burn that lowers the perilune to where the landing begins |
| 4 | P63 | Type `RUN dsky.`, then `V37 E 63 E` (key VERB 37, ENTR, 63, ENTR: start programme 63, braking). The ship turns and warps to 60 s before ignition by itself |
| 5 | Ignition | At 5 s before ignition `V99 N62` flashes: press **PRO** to enable the engine |
| 6 | P64 | Starts by itself after braking. **PRO** permits redesignation, then **W/S** (0.5°) and **A/D** (2°) move the aim point |
| 7 | P65 | Starts by itself. It nulls the horizontal speed and lands at 3 ft/s |
| 8 | P66 (optional) | SAS on, then **H** or **Shift** (slower) or **N** or **Ctrl** (faster) to set the rate of descent yourself |
| 9 | Touchdown | The CONTACT lamp lights, the engine cuts off, PROG shows 68. The X in the window, then YES, ends the computer |

`V37 E 00 E` ends any programme at any time and hands the controls back.

## 3. Starting up

A kOS processor on a ship reads its own disk until you type `SWITCH TO 0.` once, to select the archive. To skip that, choose `boot/lm_boot.ks` as the processor's boot file in the VAB or SPH (right-click the part, "Boot file").

A processor runs one script at a time, so the planner and the DSKY are separate. In the kOS terminal:

```
RUN plan.
```

opens the **planner** (section 4). Plan, press **SEND**, close the planner and fly the burns. Then:

```
RUN dsky.
```

opens the **DSKY window**. `V37 E 63 E` starts P63.

If the DSKY has nothing loaded, P63 refuses: the OPR ERR (operator error) lamp lights and the terminal says what is missing (section 7). The DSKY keeps its loaded data in `0:/lm/store.txt` when it ends and reads it back at the next start, as the AGC's erasable memory stayed; a new plan deletes it. Start the DSKY before the descent and do not restart it during the descent.

## 4. Planning the descent

![The deorbit planner window with Apollo 11 selected and its PAD](images/planner.png)

*The planner: landing site, parameters, PLAN and SEND, the PAD, and a one-line result. The cross in the top corner closes it.*

1. **Choose the site.** Pick an Apollo landing site from the menu, or choose Custom and type a latitude and longitude in degrees (east positive). The height is always the terrain height at the site.
2. **Set the options** (all optional). The largest plane-change burn you will accept (default 200 m/s); "Replace existing maneuver nodes"; and **Windows up in P63**. Ticked (`UP`, later missions) the ship turns so its window faces the site. Cleared (`KEEP`, Apollo 11) it keeps its roll.
3. **Choose the software:** "Apollo 11 (Luminary 099)" (the default) or "J-class (Luminary 210, Apollo 15 to 17)", which uses the Apollo 17 pad loads and the later guidance (section 5). The choice is saved with the plan.
4. **Press PLAN.** The line below reads "Plan OK! DOI: HH:MM, PDI: HH:MM, LDG: HH:MM", or says why it failed. The times are UT, so with the game clock set to UT they match what you see when each burn happens. DOI is the burn onto the descent orbit; PDI, powered descent initiation, is the ignition of the descent engine that begins the landing, near the perilune of that orbit; LDG is landing. The planner adds up to two maneuver nodes: a plane change (only if the site is more than 2 km out of your orbit plane) and the DOI burn.
5. **If it fails** it removes its own nodes and says why: no bound orbit, time warp on, terrain too low on the descent orbit, plane change too large. A site with rough terrain under the descent orbit is refused rather than flown into.
6. **Close the planner** with the cross. The nodes stay. Fly them yourself (kOS does not steer them), warping to each as usual. After the DOI burn do not coast to PDI: start P63 at once and it warps you there.

### The PAD and the uplink

The planner also prepares what Mission Control would have read up to the crew: a **PAD** (pre-advisory data, the sheet of numbers for a burn or landing), written as keystrokes. The **Skip simulated uplink** box chooses how the plan reaches the DSKY.

- **Cleared (default).** Press **SEND** and start the DSKY, which presses the keys in by itself, as the ground's uplink loaded the AGC. SEND writes the keys to `0:/lm/uplink.txt`; the DSKY presses them at five a second while it is in P00 (no programme), with the UPLINK ACTY lamp lit. You can type the same keys by hand (section 6), but that is a fallback.
- **Ticked.** The planner saves the plan and the DSKY loads it at start with nothing for you to do.

The PAD loads three things with V71 update blocks (verb 71 feeds the update programme P27, which accepts data sent from the ground): the landing-site vector (`RLS`, the site's position), the landing time (`TLAND`) and the DOI burn (its delta-v and time of ignition, as one block). A plane-change burn was the job of the command and service module (CSM), the Apollo mothership, so the PAD only notes that the LM does not load it. Each block has a heading with its address, a line in plain numbers (so you can check it against the display) and its keys. The header names the software version and the clock zero.

The AGC clock counts from the vessel's mission time zero, which KSP restarts when a vessel undocks. The planner therefore saves that zero in `0:/lm/clock.txt` for the DSKY, which lets you plan docked, undock, then send the PAD.

With the uplink, the DSKY takes its software version from `PAD_PROFILE` in `lm_config.txt` (section 8), because there is no saved plan to carry it. Set it to match the planner's menu; the window warns if they differ. A plan that has worked removes `plan.json` and any old `uplink.txt`, so the DSKY starts with nothing loaded; a failed plan changes neither.

## 5. Flying the descent

Four Luminary programmes fly the landing: **P63** braking, **P64** approach, **P65** automatic landing and **P66** rate-of-descent control. P63, P64 and P65 follow each other, with P66 if you take over the rate of descent. **P68** confirms the landing, and P00 is the idle state with no programme running. The SAS button is the AUTO / ATT HOLD switch of the real panel: SAS off is AUTO and lets the computer steer; SAS on is ATT HOLD (attitude hold) and keeps the attitude you have.

The key sequences in this section are all you need for a normal landing; section 6 explains the DSKY in full.

**A normal landing, key by key**

1. `V37 E 63 E` starts P63. `V06 N61` flashes.
2. **PRO**: the ship turns to the burn attitude and warps to 60 s before ignition.
3. At 5 s before ignition `V99 N62` flashes. **PRO** again enables the engine.
4. The engine lights and burns. There is nothing to key (`V16 N60 E` shows speeds and height if you want them).
5. P64 starts by itself. **PRO** permits redesignation, then **W/S/A/D** move the aim point.
6. P65 lands the ship by itself. To fly the rate of descent yourself, switch SAS on and tap **H** or **N** (or **Shift** or **Ctrl**) (P66).
7. After CONTACT, P68 shows your landing position. **PRO** ends it.

### What each programme displays

| When | Display | R1 | R2 | R3 |
|---|---|---|---|---|
| P63 start (until **PRO**) | `V06 N61` flashing | braking time to go | time to ignition | out-of-plane distance |
| P63 countdown (30 s to 5 s) | `V06 N62` | speed along the burn | time to ignition | delta-v gained |
| P63 engine prompt (5 s) | `V99 N62` flashing | as above | | |
| P63 burning | `V06 N63` (J-class: flashing until `V57 E`) | speed along the burn | descent rate | height |
| P63, engine gives no thrust | `V97 N62` flashing | | | |
| P64 | `V06 N64`, flashing while redesignation is open | seconds left and look angle | descent rate | height |
| P65 and P66 | `V06 N60` (J-class P66: flashing) | horizontal speed | descent rate | height |
| P68 (down) | `V06 N43` flashing | latitude | longitude | height |

### Starting P63

With the DSKY open after the DOI burn, key `V37 E 63 E`. P63 starts with `V06 N61` flashing, where Luminary asks the crew to reset the event timer, a stopwatch on the panel. Until you press **PRO** the lander holds its attitude and does not warp. If you never press it, P63 goes on by itself at 35 s before ignition. Keying over the display lights KEY REL; the **KEY REL** button brings it back (`V16 N33 E` first, then KEY REL, checks the ignition time).

### P63: braking

The lander turns to the burn attitude and warps to 60 s before ignition (cancel it with KSP's own warp-cancel key if you like; it does not restart). Then:

- The display is blank until 35 s before ignition, then counts down from 30 s.
- RCS ullage fires at about 7.6 s before ignition.
- At 5 s `V99 N62` flashes and the terminal says "PLEASE ENABLE ENGINE: PRESS PRO". Press **PRO**.
- The engine lights at ignition and goes to full throttle 26 s later.
- **V97:** if the engine gives no thrust (under 0.18 m/s² for about 20 s after ignition, or about 8 s after it first had thrust and lost it), `V97 N62` flashes. **PRO** restarts the monitoring; **ENTR** shuts the engine down and lights it again 5 s later; `V34 E` ends P63.

`V16 N61 E` shows the braking time to go in R2. P63 hands over to P64 by itself when braking is nearly over (time to go below 62 s).

### P64: approach and redesignation

P64 steers and throttles to the approach targets and hands over to P65 by itself about 160 s later. Its `V06 N64` display flashes while redesignation is open; **V34 E** ends the programme and **V32 E** shows the display again.

**Redesignation** means moving the aim point, the spot the lander steers to. Press **PRO** once to permit it (the flashing stops). Then, with SAS off, use the KSP flight keys: each tap of **W** or **S** (pitch) moves the aim point 0.5°, and each tap of **A** or **D** (yaw) moves it 2°. A held key counts as one click. R1 changes with each click; the terminal prints nothing per click. The window closes when 34 s of time to go remain, about 22 s before P64 ends, and the terminal prints "REDESIGNATION CLOSED". A green arrow stands on the site in the flight view, and a labelled green pin shows in map view; both follow the aim point.

### P65: automatic landing

P65 nulls the horizontal speed and settles to a descent of 3 ft/s (0.9 m/s) along the guidance direction. The ship keeps its roll (a roll key still rolls it in AUTO). You can let it land by itself.

The top three terminal lines show a live readout: the descent rate in m/s (positive going down), the P65 target (or in P66 the commanded rate) and a key hint. The terminal is cleared when the readout appears, when P65 becomes P66 and at touchdown.

### P66: you control the rate of descent

Switch SAS on, then tap **H** (slower descent) or **N** (faster). **Shift** and **Ctrl** do the same, as in 1.3.1 (`ROD_KEYS`, appendix A). Each tap is one rate-of-descent click of 1 ft/s, and the first starts P66. The throttle then holds your commanded rate and you fly the attitude yourself with SAS on. A click in AUTO (SAS off) is ignored, as in Luminary, and the terminal says so. With SAS off again, P66 turns back into P65 and the commanded rate is kept for the next P66. H and N are KSP's default fore and aft translation keys (the manual calls the ROD input by them); with RCS on they also fire the jets along the thrust axis for as long as you hold them, so tap rather than hold. If you have rebound those keys, the clicks follow your binding for fore/aft translation.

You can ask for P66 early: with SAS on and the engine lit at full throttle, an **H**, **N**, **Shift** or **Ctrl** tap in P63 or P64 starts P66 as soon as P65 would. **PRO** or **ENTR** in P65 or P66 drops the steering target until you change the attitude mode.

### Touchdown and P68

The CONTACT lamp lights when the lander touches down, and the engine cuts off a quarter of a second later (you can stop it first). PROG then shows 68 and `V06 N43` flashes with your true landing position, which is also stored as the landing site. **PRO** or `V34 E` ends P68 and the controls are yours; **V32 E** shows N43 again. As in Luminary, when a programme ends this way PROG goes to 00 and `V37 N99` flashes, asking for the next programme: answer with `V37 E` and a number (keying over it lights KEY REL). The CONTACT lamp stays lit and `V16 N43 E` still shows the position until the next P63. On the ground you can also select P68 with `V37 E 68 E`.

### J-class descent (Luminary 210)

With the J-class profile (`RUN dsky.` prints `LUMINARY210`), P63 and P64 work as above with the Apollo 17 pad loads, and:

- The ignition point is lower and further out, so the planner puts the descent orbit's perilune, where PDI happens, about 1 km higher than for Apollo 11.
- P64 starts shorter (the time-to-go step is -70 s, not -110 s), and each redesignation click moves the aim point **1°** on both axes.
- **There is no P65.** When time to go falls below 12 s, P64 hands over straight to **P66**, which holds the descent rate the approach had and lets **H** and **N** (or **Shift** and **Ctrl**) change it by 1 ft/s a click, in AUTO or with SAS on. It also **nulls the horizontal speed** by itself, leaning the thrust against the drift (time constant about 7 s). The terminal shows the descent rate, the commanded rate and the horizontal speed.
- The landing radar is not used below 50 ft (15 m), and `V57 E` is cleared there. P63 shows `V06 N63` flashing from ignition until you key `V57 E` (and again after `V58 E`); **PRO**, **ENTR** and `V34 E` are ignored while it flashes.
- P66's `V06 N60` flashes throughout. `V34 E` ends it; **PRO** or `V32 E` switches the horizontal nulling off and the lander holds the last commanded direction.
