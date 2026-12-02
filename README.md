# Target Frenzy

Target Frenzy is a carnival-themed laser shooting gallery. A player uses a laser gun to shoot three pop-up targets over three 15-second rounds. An ESP32 runs the game, serves a live dashboard, and uploads every finished game to a Supabase cloud database.

**COSC 111 – Internet of Things (IoT)** · BS Computer Science · Cavite State University – Bacoor City Campus

**Demo video:** [Google Drive](https://drive.google.com/drive/folders/1TVnSWBJppkAPtn9xHnaADgJetvJP2thP)

## 1. Project Overview

**Problem:** Carnival shooting games use fixed difficulty and fixed or random target patterns, so beginners give up and skilled players get bored. The booth also keeps no record of players or scores. Target Frenzy adapts the game to each player in real time and keeps a permanent, cloud-backed leaderboard.

**Objectives:**

1. Detect laser hits on 3 servo-driven targets with light sensors and score each game automatically.
2. Show live game status and a leaderboard on a web dashboard served by the ESP32.
3. Save every game locally and upload it to Supabase, without losing scores when the internet is down.
4. Adapt the game with three intelligent features: fuzzy-logic difficulty, smart target selection, and K-Means skill grouping.

**Users:**

- **Players:** carnival visitors who want a fair, exciting game and to see their rank.
- **Booth operators:** our team, who need to run games quickly, see the system status, and keep score records.

**Requirements:**

| ID | Requirement | Type |
|---|---|---|
| FR1 | Detect a laser hit on each of the 3 targets (light reading drops at least 300 below that target's room-light level), score it, and drop the target. | Functional |
| FR2 | Fire while the trigger is held (one shot every 200 ms), with a 20-shot magazine and a 2-second automatic reload. | Functional |
| FR3 | Run 3 rounds of 15 seconds, with a 3-second break between rounds. | Functional |
| FR4 | Show score, time left, round, ammo, target status and difficulty on the dashboard during play. | Functional |
| FR5 | Let the player enter a name after the game and save it to the local leaderboard. | Functional |
| FR6 | Upload every saved game to the Supabase `scores` table. | Functional |
| FR7 | Change how long targets stay up (by up to 30% either way) based on the player's recent performance. | Functional |
| FR8 | Label each finished game as Beginner, Sharpshooter or Pro. | Functional |
| NFR1 | Keep the game, saving and dashboard working without internet, and upload waiting scores once it's back. | Non-functional |
| NFR2 | Uploads must not make the game lag during a round. | Non-functional |
| NFR3 | Saved scores must survive a power loss or restart. | Non-functional |
| NFR4 | No passwords or keys in the public repository. | Non-functional |
| C1 | Hardware is limited to one ESP32 DevKit, hobby servos, LDR modules, buttons, a laser module, a 2N2222 transistor and a 4×AA battery pack. | Constraint |
| C2 | The ESP32 can only reach the internet through a 2.4 GHz phone hotspot. | Constraint |
| C3 | The prototype had to be ready for the demo within the course timeline. | Constraint |

## 2. System Design

![System diagram](docs/system-diagram.png)

The ESP32 does almost everything: it reads the sensors, moves the targets, keeps score, runs the intelligent features, serves the dashboard and uploads results. The laptop only displays the dashboard, and Supabase keeps the permanent record.

Target Frenzy works in two ways at once. The ESP32 is a **Web of Things** device: it runs its own small web server and gives its data web addresses (`/state`, `/board`, `/leaderboard`, `/name`), so any browser on its network can read the game. It also uses the **Cloud of Things**: Supabase stores every game so there is a history to look back on and analyze.

| Component | Qty | Purpose | Pin |
|---|---|---|---|
| ESP32 DevKit (WROOM-32) | 1 | Runs the game, creates the Wi-Fi, serves the dashboard and uploads scores | – |
| Servo motor (MG90) | 3 | Raises and drops each target | GPIO 13 / 14 / 27 |
| 4-pin LDR light-sensor module | 3 | Sits in each bullseye; its reading changes when the laser hits it | GPIO 34 / 35 / 32 |
| KY-008 650 nm laser module (5 V) | 1 | The gun's "bullet"; flashes on every shot | GPIO 25 (via transistor) |
| 2N2222 NPN transistor | 1 | Switches the laser on and off, so its current doesn't come from the ESP32 pin | – |
| 1 kΩ resistor | 1 | Between GPIO 25 and the transistor's base | – |
| LED + resistor | 3 | One per target; lights while that target is up | GPIO 16 / 17 / 18 |
| Push button | 3 | Trigger (on the gun), START, RESET | GPIO 19 / 23 / 21 |
| 1000 µF 12 V electrolytic capacitor | 1 | Across the servo supply; covers current bursts when the servos move | – |
| 4 × AA battery holder + batteries | 1 | Powers the servos separately (about 6 V) | – |
| Breadboard | 1 | Connects everything without soldering | – |
| Jumper wires | 40+ | Male-to-male and male-to-female | – |
| Micro-USB cable + 5 V wall charger | 1 | Powers and programs the ESP32 | – |
| Laptop with a browser and speaker | 1 | Shows the dashboard and plays game sounds and music | – |
| Phone with a 2.4 GHz hotspot | 1 | Gives the ESP32 internet for uploading scores | – |

**Protocols:**

| Layer | Our choice | Why |
|---|---|---|
| Network connectivity | Wi-Fi in Station + Access Point mode (`WIFI_AP_STA`): the ESP32's own "TargetFrenzy" network (192.168.4.1) plus a 2.4 GHz phone hotspot | The access point keeps the booth running without internet; the hotspot gives internet for uploads |
| Data transfer | HTTP between the dashboard and the ESP32; HTTPS from the ESP32 to Supabase | Both work as request and reply |
| Application interface | Supabase REST API: a POST with the game as JSON | The status code tells the ESP32 what happened (201 = saved, 409 = already uploaded) |
| Name lookup | mDNS (`targetfrenzy.local`) | Opens the dashboard on the hotspot without looking up the IP |

We use HTTP rather than MQTT because Target Frenzy sends one complete record per finished game, not readings every few seconds, and Supabase accepts HTTP directly with no broker.

## 3. Hardware Setup

![Wiring](docs/wiring.png)

![Wire colours](docs/wire-colours.png)

| Part | ESP32 pin | Notes |
|---|---|---|
| Servo T1 / T2 / T3 (signal, orange wire) | GPIO 13 / 14 / 27 | Red wire to the 6 V rail (4×AA pack), brown wire to the bottom GND rail |
| LDR T1 / T2 / T3 (AO) | GPIO 34 / 35 / 32 | VCC to the 3V3 rail, GND to the top GND rail. ADC1 pins, because ADC2 pins can't read analog values while Wi-Fi is on |
| Target LED T1 / T2 / T3 | GPIO 16 / 17 / 18 | Through a resistor across the breadboard's center gap; the LED's short leg goes to the bottom GND rail |
| Trigger button (on the gun) | GPIO 19 | Other leg to the bottom GND rail; uses the internal pull-up |
| START button | GPIO 23 | Other leg to the bottom GND rail; uses the internal pull-up |
| RESET button | GPIO 21 | Other leg to the bottom GND rail; uses the internal pull-up |
| Laser (KY-008) | GPIO 25 | Through a 1 kΩ resistor to the base (B) of the 2N2222. Laser − to collector (C), emitter (E) to GND |

| Connection | From | To |
|---|---|---|
| 3V3 power | ESP32 3V3 pin | Top + rail (powers the LDR modules) |
| Ground | ESP32 GND pin | Top − rail |
| Laser power | ESP32 VIN pin (5 V from USB) | Laser + |
| Servo power | 4×AA battery holder (6 V) | + to the bottom + rail, − to the bottom − rail |
| Ground rails joined | Top − rail | Bottom − rail (one jumper on the left side) |
| Capacitor | Long + leg to the bottom + rail | Short − leg to the bottom − rail |
| ESP32 power | USB port | 5 V charger |

**Wiring tips:**

- Connect the battery pack's black wire to the ESP32's ground (common ground). Without it, the servos twitch at random.
- Join every ground (−) rail on the breadboard. A laser wired to an unjoined rail won't light.
- Test each part on its own before adding the next, and swap out any jumper wire that acts strangely.
- Our servo signals use GPIO 13, 14 and 27, which are ADC2 pins. They worked reliably in our tests, but if a servo jitters while Wi-Fi is on, move its signal wire to a pin outside ADC2.

**Target layout:** T1 and T3 stand on the left and right, the same distance from the player. T2 stands in the middle and is the farthest. The smart target selector uses these positions to work out how far the player has to swing the gun.

## 4. Software Architecture

All the firmware is one Arduino sketch: `firmware/sketch/sketch.ino`. `setup()` runs once to set the pins, start both Wi-Fi networks and the web server, and load saved scores. `loop()` repeats forever: it reads the buttons, runs the gun and targets, moves the game forward and answers the dashboard. Timing uses `millis()` instead of `delay()`, and uploads run in a separate background task on the ESP32's second core, so a slow upload can't freeze the game.

- `updateGame()` – moves the game between waiting, countdown, round, break and name entry
- `updateGun()`, `fireShot()` – hold-to-fire timing, the laser flash, ammo and the automatic reload
- `handleTarget()`, `registerHit()` – reads each LDR, spots a hit, adds points and records the reaction time
- `setTarget()`, `raiseTarget()`, `relaxServos()` – moves the servos and switches the LEDs
- `recordOutcome()` – **intelligent feature 1:** adjusts the difficulty from the last 6 targets
- `smartSpawn()` – **intelligent feature 2:** picks which target rises next
- `classifyValues()` – **intelligent feature 3:** gives the player a skill label
- `saveResult()`, `loadScores()` – saves games to flash memory and rebuilds the leaderboard at start-up
- `syncPending()`, `uploadLine()`, `uploadTask()` – uploads waiting games to Supabase in the background
- `maintainHotspot()` – reconnects to the phone hotspot once a minute, only between games
- `handleState()`, `handleBoard()`, `handleName()` – answer the dashboard's requests

| Feature | Looks at | Method | Result |
|---|---|---|---|
| 1. Adaptive difficulty | Hit rate and reaction time over the last 6 targets | Fuzzy logic with 9 rules | Targets stay up from 30% shorter to 30% longer |
| 2. Smart target selector | How far the player must turn, how long each target has waited, how often the player misses it | Heuristic search with 40/30/30 weights | Which target rises next |
| 3. Skill groups | Hit rate, shot accuracy and reaction time | K-Means with 3 groups, trained in Colab on 40 real games | Beginner, Sharpshooter or Pro |

Each feature prints its reasoning to the Serial Monitor (`[FUZZY]`, `[SEARCH]`, `[KMEANS]`).

**Libraries:** `ESP32Servo` (install from the Library Manager), plus `WiFi`, `WebServer`, `HTTPClient`, `WiFiClientSecure`, `LittleFS` and `ESPmDNS`, which come with the ESP32 board package.

## 5. Cloud and Dashboard

**Platform:** Supabase. Games are stored in a table called `scores`; the ESP32 sends each game as one JSON record through Supabase's REST API over HTTPS. Row Level Security is on, so the ESP32's key can only add and read rows, never change or delete them.

| Column group | Columns |
|---|---|
| Identity | `id`, `game_id` (unique, so the same game can't be saved twice), `player_name`, `created_at` |
| Score | `score`, `round1`, `round2`, `round3` |
| Shooting stats | `shots`, `hits`, `shots_r1` to `shots_r3`, `hits_r1` to `hits_r3` |
| Data for the intelligent features | `avg_reaction_ms`, `targets_missed`, `skill` |

**Booth dashboard:** the ESP32 serves it itself, so it works without internet. Open `http://192.168.4.1` on the "TargetFrenzy" Wi-Fi, or `http://targetfrenzy.local` on the phone hotspot.

- **Game view:** round and phase, countdown, time bar, score, ammo, reload status, which targets are up, and the difficulty.
- **Leaderboard view:** the top 10 and the latest games, each with a skill badge. Test games are hidden.
- **Game-over ticket:** the final score, the skill level and the name box.
- **Sounds:** laser shots, hits, the reload charge, a ready cue, game over, and carnival music during play.

![Dashboard](docs/dashboard.png)

**Alerts:**

| Alert | When it happens | How it shows |
|---|---|---|
| Connection lost | The dashboard can't reach the ESP32 | "Lost connection to the game. Retrying…" |
| Scores waiting to upload | No internet, or an upload failed | "N scores waiting to upload", then "all scores saved to the cloud" |
| Upload failed | Supabase rejects the upload or it times out | Serial Monitor message with the error code, time taken and a fix hint |
| Game events | Round start, countdown, reload, ready, game over, score saved | Sounds from the laptop speaker |
| Target up | A target rises | That target's LED lights up |

## 6. Testing Results

We tested each part on its own first, then the full game with real players (72 games recorded in Supabase).

| ID | Test | Result | Issue and fix |
|---|---|---|---|
| T1 | Shine the laser on each target | Pass after fix | Hits counted on the wrong target; two LDR AO wires were swapped, found with the `DEBUG_HITS` readings and rewired |
| T2 | Hold the trigger until the magazine is empty | Pass | The laser went dim twice; replacing bad jumper wires fixed it |
| T3 | Press START, then pull the trigger | Pass after fix | The laser stayed off; its ground was on an unconnected rail, so we joined the rails |
| T4 | Save a name after a game | Pass | – |
| T5 | Play well, then miss on purpose | Pass | Difficulty went up, then down (`[FUZZY]` output) |
| T6 | Keep the laser on one target while it's up | Pass after fix | Counted twice per pop-up; added a 1.5 s cooldown after each hit |
| T7 | Play a game with zero shots, or name it TEST | Pass | Saved on the ESP32, hidden from the leaderboards, not uploaded |
| T8 | Let the servos move through a full game | Pass after fix | The ESP32 restarted (brownout); wall charger, fresh servo batteries, shared ground and a capacitor |
| T9 | Turn off the hotspot, play 2 games, turn it back on | Pass | Games ran normally; waiting scores uploaded on their own |
| T10 | Press START right after saving a name | Pass after fix | The game lagged while uploading; moved uploads to a background task on the second core |
| T11 | Keep the laptop on TargetFrenzy Wi-Fi with the hotspot off | Pass after fix | The laptop kept dropping; the ESP32 now retries the hotspot only once a minute, between games |
| T12 | Unplug the ESP32 after saving a few games, then power it back on | Pass | The leaderboard came back with nothing lost |
| T13 | Ask a classmate to read the dashboard during a game | Pass | They understood score, time and ammo within 10 s |
| T14 | Search the repository and its history for passwords and keys | Pass after fix | `secrets.h` was committed once, then removed; the hotspot password was changed |

**Upload timing:** five uploads timed with the `[UPLOAD] took … ms` line in the Serial Monitor took 2,139 to 2,879 ms, an average of **2,445 ms (about 2.4 s)**. Uploads only run between games, so they never affect play.

## 7. Security and Privacy Notes

Credentials are in `secrets.h` (not in this repository). See `secrets.example.h`.

- **Passwords and keys kept out of the code:** `secrets.h` is listed in `.gitignore`. Check with `git check-ignore firmware/sketch/secrets.h`.
- **Encrypted uploads:** games go to Supabase over HTTPS.
- **Least privilege:** Supabase Row Level Security lets the ESP32's key only add and read scores.
- **Its own password:** the booth Wi-Fi has a password separate from the hotspot.
- **Only the data we need:** a name or nickname the player picks (12 characters max) and the game numbers. No photos, phone numbers or locations.

**Privacy:** players see a sticker at the booth saying their name and score will be shown on the leaderboard and saved online, and that a nickname is fine. Nothing is saved until a player types a name, and they can skip saving by pressing RESET. The data is used only for the leaderboards and for training the skill model, and will be deleted after our final grades are released. This follows the Philippine Data Privacy Act of 2012 (RA 10173).

**Known limitations:**

- `secrets.h` was pushed once by mistake (commit `4f4ce75`) and removed in the next commit (`775f8a3`). It's still in the history, so we changed the hotspot password; the old one no longer works.
- The upload uses `setInsecure()`: the connection is encrypted, but the ESP32 doesn't verify Supabase's certificate. A real deployment should use `setCACert()`.
- Anyone on the TargetFrenzy Wi-Fi can open the dashboard; the Wi-Fi password keeps this to people at the booth.
- Someone with the ESP32 in hand could read the Supabase key, but it can only add and read scores.

## 8. Setup and Usage

**A. Set up the cloud (once)**

1. Create a free Supabase project.
2. Open **SQL Editor → New query** and run, in order: `supabase_setup.sql`, `supabase_step2.sql`, `supabase_skill.sql`.
3. Under **Project Settings → API**, copy the project URL and the publishable key.

**B. Install the software**

1. Install Arduino IDE 2.
2. In the **Boards Manager**, install **esp32 by Espressif Systems**.
3. In the **Library Manager**, install **ESP32Servo**.

**C. Configure and upload the firmware**

1. Download the project:
   ```bash
   git clone https://github.com/ed-devv/target-frenzy
   ```
2. In `firmware/sketch/`, copy `secrets.example.h` and name the copy `secrets.h`. Fill in the hotspot name and password (2.4 GHz), the Supabase URL and key, and a name and password for the booth Wi-Fi.
3. Open `sketch.ino`. Choose **Tools → Board → ESP32 Dev Module**.
4. Choose **Tools → Partition Scheme → Huge APP (3MB No OTA/1MB SPIFFS)**. Changing the scheme later erases saved scores.
5. Pick the ESP32's port and click **Upload**.
6. Open the Serial Monitor at **115200 baud**. It shows the booth Wi-Fi, whether the hotspot connected, and the ESP32's IP address.

**D. Wire the hardware** as shown in section 3.

**E. Run the booth**

1. Turn on the phone hotspot, then power the ESP32. All targets stand up when it's ready.
2. Connect the laptop to the **TargetFrenzy** Wi-Fi and open `http://192.168.4.1`, or stay on the hotspot and open `http://targetfrenzy.local`.
3. Click **Turn on sound** on the dashboard.
4. Press **START**. The targets drop, a countdown plays, and round 1 begins.
5. Hold the trigger to fire at targets as they rise. The gun reloads by itself when it's empty.
6. After round 3, type the player's name on the dashboard (or in the Serial Monitor) and press Enter.
7. Press **RESET** to stop a game at any time. Name practice games **TEST** to keep them off the leaderboards.

**F. Retrain the skill model (optional)**

1. Export the `scores` table from Supabase as a CSV file.
2. Open `ml/TargetFrenzy_KMeans.ipynb` in Google Colab and upload the CSV when it asks.
3. Run all the cells, copy the printed `KM_MEAN`, `KM_STD` and `KM_CENTER` values into `sketch.ino`, and upload the sketch again.

## 9. GitHub Repository

**Repository:** https://github.com/ed-devv/target-frenzy

```
target-frenzy/
├── firmware/sketch/
│   ├── sketch.ino              # The whole game, dashboard page, web server and cloud upload
│   ├── fonts.h                 # Dashboard fonts, served by the ESP32
│   └── secrets.example.h       # Template for Wi-Fi and Supabase settings
├── ml/
│   ├── TargetFrenzy_KMeans.ipynb   # Trains the K-Means skill groups
│   ├── scores_dataset.csv          # All 72 games exported from Supabase
│   ├── players_with_skill.csv      # The 40 usable games with their skill labels
│   ├── fig_clusters.png            # The three player groups
│   └── fig_elbow_silhouette.png    # How 3 groups were chosen
├── docs/                       # Images used in this README
├── web/                        # Optional online leaderboard (not deployed)
├── supabase_setup.sql          # Creates the scores table and its access rules
├── supabase_step2.sql          # Adds the per-round, reaction-time and missed-target columns
├── supabase_skill.sql          # Adds the skill column and labels existing games
└── .gitignore                  # Keeps secrets.h and build files out of the repository
```

**Team:**

- Alfonso, Ronwell C.
- Ballaran, Ramon Jr.
- Calzar, Edrick L.
- Habana, Mary Joyce Isanan
- Magdamit, Mary Strelline R.