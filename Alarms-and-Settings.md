## 7. Alarms and refusals

The terminal prints a short message at each step ("P63: ENGINE ON", "CONTACT...", "P68: LANDING CONFIRMED"). Warnings and refusals are always shown.

**P63 refused** (OPR ERR lights; **RSET** clears it):

| Message | Cause | Fix |
|---|---|---|
| RLS (the landing site) is not loaded | nothing loaded: no plan, or an uplink plan that was not sent | press **SEND** (or tick Skip simulated uplink), or load `RLS` and `TLAND` from the PAD |
| TLAND (the landing time) is not loaded | the site is loaded but not the time | load `TLAND` from the PAD (V71) |
| saved plan is for another landing site | the computer was started with a different site | plan again |
| the planned PDI time has passed | you missed PDI | plan again |
| the orbit is not bound | not in orbit | get into orbit |
| no engine found | the computer found no engine on the ship | check staging |

**Alarms.** PROG lights and stays lit until **RSET**; `V05 N09 E` shows up to three codes (octal). Alarm **1406** means the time-to-go calculation did not converge; the guidance keeps the last value and carries on. Alarms **1201** and **1202** are raised only if you ask, with the `ALARMS` setting (section 8). When one fires, the DSKY restarts its display as the real computer did: PROG lit, the programme's display shown again, a half-typed entry dropped; nothing else changes.

## 8. Settings

The defaults suit the RO LM. Settings live in a plain text file, `lm_config.txt` (installed as `Ships/Script/lm/lm_config.txt`). Each starts commented out with `//`: remove the `//`, change the value, save, and start the DSKY again. A line with an unknown name or bad value is skipped and the terminal says so at start. Other tuning constants are in `lm_constants.ks` (same folder); change those only if you know what they do.

| Setting | Default | Use |
|---|---|---|
| `LM_LOG` | FALSE | TRUE writes diagnostic logs to `0:/lm/logs/`. Useful for bug reports |
| `P63_WINDOW_MODE` | `UP` | The crew window mode (the planner window sets it too) |
| `P63_WARP_LEAD_S` | 60 | Seconds before ignition at which the warp stops |
| `PAD_PROFILE` | `A11` | `A11` (Luminary 099) or `J` (Luminary 210): the software version, which picks the pad loads, programmes and store addresses. The planner menu sets it too, and a saved plan wins. With the uplink, set it to match the menu |
| `DSKY_START` | `BLANK` | `BLANK` or `N60`: what the DSKY shows at start |
| `P64_PITCH_SIGN`, `P64_YAW_SIGN` | 1, -1 | Flip (1 or -1) if a redesignation key moves the aim point the wrong way |
| `P66_ROD_SIGN` | 1 | Flip if **H** and **N** change the rate of descent the wrong way |
| `ROD_KEYS` | BOTH | Which keys give ROD clicks: `BOTH` (H/N and Shift/Ctrl), `HN` (the translation keys only: the throttle lever is neither read nor written, for a pilot whose controller moves it) or `SHIFTCTRL` (the throttle lever only) |
| `ALARMS` | `OFF` | Alarms replayed in the descent: `OFF`, `A11` (1202 at 301 s, 364 s, 585 s and 600 s and 1201 at 560 s after ignition; Apollo 11 software only) or your own list as `code@seconds`, for example `1202@315,1201@548` |
| `BODY_NAME` | `Moon` | The body you land on |
