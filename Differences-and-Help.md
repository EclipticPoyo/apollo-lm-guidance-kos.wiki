## 9. Differences from the real LM

**In general**
- The computer recreates what the crew saw and did, using KSP data. The guidance equations come from the Luminary source; nothing of the AGC's hardware, processor, memory or operating system is emulated.
- The cycle is 0.25 s, not Luminary's 2 s, for a smoother display.
- The engine cuts off automatically at touchdown; the crew did it by hand.
- The RO descent engine gives more thrust than commanded at low throttle, so P65 and P66 use its measured throttle curve and a thrust trim.
- The ignition and descent geometry is the pad load of the chosen profile for every site, and the planner fits your orbit to it. The planner replaces Mission Control, finding the DOI burn and PDI time. The landing time sets the PDI time (landing minus 755 s). It still adds KSP maneuver nodes: you fly the burns by hand until the computer flies them in a later release.

**Radar and displays**
- The landing radar is simulated from the terrain height kOS gives, so the ALT and VEL lamps follow Luminary's tests on that data. V57 and V58 only set a flag, and the radar feeds no navigation. Only the lamps in section 6 are driven.
- The verbs implemented are V05, V06, V16, V21 to V25, V32 to V35, V37, V57, V58, V59 or V60, V71, V72, V77, V97 and V99.
- There is one alarm lamp (PROG): no MASTER ALARM lamp, no fuel display, and alarms are only those you script. A fourth alarm replaces the third with bit 15 added, as in the AGC.
- Flashing displays go through a pending request the core owns (KEY REL, V32, V33, V34, PRO), as Luminary's did. Only **V32** re-shows a flashing display (ENTR does not, so a verb you are keying is not wiped).
- At P63's start display, doing nothing makes P63 go on at 35 s before ignition (the real clock task blanks the display there). V97 uses a mean over 4 s in place of Luminary's per-pass velocity check. P68's position comes from the ship, not from the navigation state. There is no P57. The N69 correction is applied once when P63 starts, and its scale is assumed. N92 shows the wanted thrust before the throttle curve.

**Loads and uplink**
- The erasable store holds only the cells in use, with Luminary's addresses and scaling; no memory is emulated. The uplink is a stream of key presses read from a file, with no hardware error checking. V70, V73 and the state-vector loads are not implemented, and nor is the verify display's component-correction loop. A bad count or address is OPR ERR and the block is discarded. **PRO** keeps a register's old value.
- The landing-site vector uses a simple body-fixed frame (x through latitude 0, longitude 0, z north), not Luminary's lunar-libration frame. The PAD's delta-v is in Luminary's local vertical axes at the burn point, exact for an elliptical orbit.
- The AGC clock zero is the vessel's mission time zero (saved in `0:/lm/clock.txt`), and the clock holds about 31 days.
- What the PAD uplinks and what it has you key follows the Apollo planning documents and the Luminary data-links manual: the landing site, the landing time and the DOI burn are uplinked. The plane-change burn belongs to the CSM, so it is flown from its node and the PAD only notes it. The store holds one burn's data at a time, like P30's cells.
- The software version and window mode are settings, not data you load.

**J-class**
- The Apollo 17 pad loads are used as read from the printed load; the three J missions share them except the ignition point and one timing value.
- P66 leaves out Luminary's alarm 1466 logic and the engine-arm test (**PRO** or `V32 E` stand in for the arm switch). At engine cut-off P68 takes over.

## 10. If something goes wrong

- **A key moves the wrong way:** see the sign settings in section 8.
- **P63 refuses to start:** see the table in section 7.
- **Anything else:** the X in the DSKY window, then YES, ends the computer and gives you the controls. Every ROD click is written to `0:/lm/logs/rod.log` whatever `LM_LOG` says. To report a bug, send that file, and set `LM_LOG` to TRUE, fly again and send the other logs from `0:/lm/logs/` too.
