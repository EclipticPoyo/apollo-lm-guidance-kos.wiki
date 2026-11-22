## 6. The DSKY

The window copies the LM's DSKY: PROG (programme), VERB, NOUN and three data registers R1, R2 and R3, with lamps and a keypad.

![The DSKY window in P63: PROG 63, V16 N60, R1 horizontal speed, R2 descent rate, R3 height, with COMP ACTY, ALT and VEL lit](images/dsky.png)

*The DSKY in P63 braking: `V16 N60` shows R1 horizontal speed and R2 descent rate in tenths of ft/s, and R3 calculated height in feet.*

### Lamps

| Lamp | Lit when |
|---|---|
| COMP ACTY (computer activity) | the computer is working: it flickers with each cycle of a running programme and blips when a value or key changes. Dark when nothing runs |
| PROG | a programme alarm. It stays lit until **RSET**; `V05 N09 E` shows the codes (section 7) |
| OPR ERR (operator error) | a bad key entry or a refused programme. **RSET** clears it |
| KEY REL (key release) | a programme has a flashing request up and you have keyed over it. The **KEY REL** button gives the display back and shows the request again |
| ALT, VEL | the landing radar's altitude or velocity data is not good (altitude above 12 km, velocity above 2000 ft/s, or a failed check) |
| CONTACT | the lander has touched down |
| ATT HOLD | SAS is on and the computer has recognised it (not a lamp on the real DSKY, the ATT HOLD switch was on the main panel). A ROD click (H, N, Shift or Ctrl) starts P66 while it is lit. It goes out when SAS goes off |

The other lamps (UPLINK ACTY, uplink activity, lights during an uplink; NO ATT, STBY, TEMP, GIMBAL LOCK, RESTART and TRACKER never light).

### Keys

Click the on-screen buttons. In this manual a single button is **bold**, and a key sequence is in code style: `V37 E 63 E` means VERB, 3, 7, ENTR, 6, 3, ENTR. `V` is VERB, `N` is NOUN and `E` is ENTR (enter).

| Button | Does |
|---|---|
| **VERB**, **NOUN** + two digits | Enter a verb or noun |
| **ENTR** | Accept what you keyed |
| **PRO** (proceed) | Enable the engine; permit redesignation |
| **CLR** (clear) | Clear the digits you are keying |
| **RSET** (reset) | Clear the OPR ERR and PROG lamps and the alarm codes. A keyed load or update carries on |
| **KEY REL** | Give the display back to a flashing request; with nothing flashing it only clears the lamp |
| **+**, **-** | The signs in a keyed load |

The keyboard also works while the kOS terminal has focus: V, N, digits, E (ENTR), P (PRO), C (CLR), R (RSET). Clicking needs no focus, so prefer it. The flying keys **W/S/A/D**, **Q/E**, **H**, **N**, **Shift** and **Ctrl** (the ROD clicks) are KSP's own, read while the KSP window has focus.

### Verbs and nouns

A **verb** says what to do (show data, change programme). A **noun** says which data the three registers show. To look at something, key a verb and a noun: `V16 N61 E`.

- At start the display is blank except PROG `00`, like a real DSKY after a fresh start. A noun without a verb, or a verb that needs a noun without one, lights OPR ERR. Setting `DSKY_START = N60` shows the descent monitor `V16 N60` from the start (a departure from Apollo).
- While you key, the digits appear in their cells and the VERB/NOUN line flashes until you press **ENTR**. You can key only a noun and keep the verb, or only a verb and keep the noun.
- **CLR** drops what you are keying, and pressing **VERB** or **NOUN** again starts the entry over.
- An unknown number, or digits keyed without pressing **VERB** or **NOUN** first, lights OPR ERR and changes nothing. **RSET** clears it.
- Changing programme takes two steps: `V37 E` makes the display wait for a programme number, then the two digits and **ENTR**.

During a programme you rarely key anything: the programme sets the verb and noun at each step, and a noun you key stays until the next step.

| Verb | Does |
|---|---|
| `V06 N## E` | Display a noun's registers |
| `V16 N## E` | Monitor a noun, with live updates. (On the real DSKY V06 shows once; here both update, so either works. Programmes use V06; this manual uses V16 when you key one.) |
| `V37 E ## E` | Change programme. Only P63 (and P68 once you are down) can be started; P64 to P66 start by themselves. `V37 E 00 E` ends the running programme |
| `V05 N09 E` | Show the alarm codes |
| `V32 E` | Recycle: show a flashing request again |
| `V33 E` | Proceed, the same as **PRO**. Never lights OPR ERR |
| `V34 E` | Terminate. As in Luminary it only answers a request: it abandons a keyed load or update, or ends P63 (at its start display or engine prompt), P64 (at its flashing N64), the V97 display or P68 (at N43). With nothing pending it does nothing. It never ends the DSKY (use the X in the window) |
| `V35 E` | Lamp test: every lamp and every digit lit for 5 s |
| `V57 E`, `V58 E` | Landing radar updates permitted or inhibited. A flag only. In J-class P63, `N63` flashes until `V57 E` |
| `V21 N## E` to `V25 N## E` | Keyed load of a noun (nouns 33, 81 and, in J-class, 69), see below |
| `V71 E`, `V72 E`, `V33 E` | Update programme P27, see below |
| `V99`, `V97` | Shown by P63, flashing; you never key them. V99 asks you to enable the engine (answer **PRO**); V97 says the engine gave no thrust |

`V77 E` and `V60 E` (Apollo 11) or `V59 E` (J-class) are accepted and do nothing.

### Nouns

**Reading a register.** Each register is a sign and five digits with no decimal point (the real DSKY has none). Scale the digits by the unit in the table. The unit `0.1 ft/s` means tenths of a foot per second, so `+01234` is 123.4 ft/s; `0.1 nm` means tenths of a nautical mile, so `+01234` is 123.4 nm; `ft` means whole feet, so `+01234` is 1234 ft. The descent rate is the vertical speed, so it is negative while you go down: R2 `-00030` is a descent of 3.0 ft/s. A register shows zeros until a programme supplies a value, and is blank only when there is no navigation state at all.

| Noun | R1 | R2 | R3 |
|---|---|---|---|
| N60 | horizontal speed (0.1 ft/s) | descent rate (0.1 ft/s) | height above the site (ft) |
| N61 | braking time to go (`MM SS`, minutes and seconds) | time to ignition (`+MM SS`; negative after ignition) | out-of-plane distance (0.1 nm) |
| N62 | speed along the burn (0.1 ft/s) | time to go (`MM SS`) | delta-v gained (0.1 ft/s) |
| N63 | speed along the burn (0.1 ft/s) | descent rate (0.1 ft/s) | height (ft) |
| N64 | seconds left to redesignate and look angle in degrees (`+TT LL`) | descent rate (0.1 ft/s) | height (ft) |
| N68 | range to the site (0.1 nm) | braking time to go (`MM SS`) | height difference (ft) |
| N09 | first alarm code (octal) | second (octal) | third (octal) |
| N43 | latitude (0.01°) | longitude (0.01°) | height (0.1 nm); about zero on the surface. The position P68 stores |
| N66 | radar height (ft) | antenna position (1 until P64, then 2) | blank |
| N67 | radar velocity along the LM's X axis (ft/s) | along Y (ft/s) | along Z (ft/s) |
| N33 | hours | minutes | seconds (0.01 s): the time of ignition from the clock zero |
| N81 | delta-v X (0.1 ft/s) | delta-v Y (0.1 ft/s) | delta-v Z (0.1 ft/s), in local vertical axes |

N66 and N67 come from the simulated radar and read zero above 12 km.

J-class software differs in three nouns: **N60** R1 is the forward speed (0.1 ft/s, along the way the window faces) instead of the horizontal speed; **N63** R1 is the radar height minus the calculated height (ft); **N68** R1 is the downrange distance (0.1 nm) and R3 the speed over the surface (0.1 ft/s). Two nouns are J-class only: **N92** (R1 the thrust the guidance wants, in whole percent of the 46.71 kN rating; R2 descent rate, 0.1 ft/s; R3 height, ft) and **N69**, a correction to the landing site (R1 downrange, R2 crossrange, R3 up, all in ft). Load N69 with `V25 N69 E` and three signed five-digit values; P63 adds it to the site once when it starts, then clears it.

### Loads and uplink

The DSKY has a small store, standing in for the AGC's erasable (writable) memory, for the values the descent needs: `RLS`, `TLAND`, a burn's time of ignition (`TIG`, noun 33) and its delta-v (`DELVLVC`, noun 81), each at its real Luminary address and scaling. Data arrive in two ways, as in the real mission.

**Keyed load (V21 to V25).** `V25 N33 E` loads the three registers of noun 33, with the VERB and NOUN cells flashing. For each register key a sign (**+ or -, required**), **all five digits**, with leading zeros (`+00025`), and **ENTR**. The load is stored after the last ENTR and the display goes to `V16` on that noun. `V21`, `V22` and `V23` load only R1, R2 or R3; `V24` loads R1 and R2.

- ENTR with fewer than five digits is OPR ERR and the load keeps waiting, so you can key the rest.
- **PRO** leaves a register as it was and goes on. **CLR** drops what you keyed in the register. A sixth digit, or a sign anywhere but first, is ignored.
- Any other verb keyed and entered abandons the load; `V34 E` abandons it explicitly. **RSET** leaves it running.
- N33 is hours, minutes and seconds in hundredths (`+00083 +00003 +02000` is 83 h 03 min 20.00 s from the clock zero). N81 is delta-v in tenths of ft/s along the local vertical axes (X along the track, Y opposite the orbit normal, Z down).
- Nothing flies a loaded burn yet; the numbers are stored and shown.

**Update programme P27 (V71, V72).** Accepted only in P00. Everything is octal, as on the real uplink.

| Keys | Does |
|---|---|
| `V71 E`, `II E`, `AAAA E`, then `XXXXX E` for each word, `V33 E` | Block update: write the words from address `AAAA` on. `II` is the number of words plus 2 (3 to 24 octal) |
| `V72 E`, `II E`, then `AAAA E` `XXXXX E` pairs, `V33 E` | Scatter update: `II` is odd (3 to 23 octal), twice the number of pairs plus 1 |
| `V34 E` | Throw the block away |

While P27 runs, PROG shows 27, `V21 N01` flashes, R1 shows the octal digits you key (left to right, not padded) and R3 shows the buffer address the word is going to, counting up by one for each item received (it starts at 01174 for Apollo 11 and 01173 for J-class). At the verify step (`N02`) the display waits for **V33** (store) or **V34** (discard), and R3 shows the scratch word's address (01167 or 01166). An 8 or 9 lights OPR ERR and is ignored. A count out of range, nothing keyed before ENTR, or an address that is not a cell the store holds throws the whole block away, with OPR ERR and a terminal line, and nothing written. The PAD gives the exact keys.
