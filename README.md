# Target Frenzy

A carnival-style laser shooting gallery built on an ESP32. Players shoot three pop-up targets with a laser gun over three 15-second rounds. The game adjusts its difficulty to each player, shows everything live on a web dashboard, and saves every finished game to a Supabase cloud database.

This is our final project for the IoT and Intelligent Systems courses.

![Target Frenzy wiring diagram](docs/wiring_diagram.png)

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Hardware](#hardware)
- [Pin assignments](#pin-assignments)
- [Setup](#setup)
- [Running the booth](#running-the-booth)
- [Intelligent features](#intelligent-features)
- [Repository structure](#repository-structure)
- [Security and privacy](#security-and-privacy)
- [Testing](#testing)
- [Team](#team)

## Features

- **3 servo-driven targets** with light sensors in each bullseye that detect laser hits.
- **Hold-to-fire laser gun** with a 20-shot magazine and a 2-second automatic reload.
- **Live booth dashboard**, served by the ESP32 itself, showing score, time, ammo, targets and difficulty, plus a leaderboard with skill badges.
- **Works without internet.** Games are saved on the ESP32 first and uploaded to Supabase whenever internet is available.
- **Three intelligent features:** adaptive difficulty (fuzzy logic), smart target selection (heuristic search) and player skill groups (K-Means).

## How it works

The ESP32 runs the whole game: it reads the sensors, moves the targets, keeps score, runs the intelligent features, serves the dashboard and uploads results. It uses two Wi-Fi connections at the same time:

- **Its own network, "TargetFrenzy"**, at `http://192.168.4.1`. The laptop connects here to show the dashboard, and it works with no internet.
- **A 2.4 GHz phone hotspot**, which gives the ESP32 internet for uploading scores.

When a game ends and the player enters a name, the game is saved to the ESP32's flash memory (`/scores.csv` and an upload queue, `/pending.csv`). A background task then sends it to Supabase over HTTPS. If the internet is down, the game waits in the queue and uploads later, so no score is lost.

## Hardware

| Component | Qty | What it's for |
| --- | --- | --- |
| ESP32 DevKit (WROOM-32, 30-pin) | 1 | Runs the game, Wi-Fi, dashboard and uploads |
| MG90 servo motor | 3 | Raises and drops each target |
| 4-pin LDR light-sensor module | 3 | Detects the laser hitting each bullseye |
| KY-008 650 nm laser module (5 V) | 1 | The gun's "bullet" |
| 2N2222 NPN transistor | 1 | Switches the laser on and off |
| 1 kΩ resistor | 1 | Between GPIO 25 and the transistor's base |
| Red LED + resistor | 3 | One per target; lights while the target is up |
| Push button (4-pin tactile) | 3 | Trigger (on the gun), START, RESET |
| Electrolytic capacitor | 1 | Across the servo power rail to smooth current spikes |
| 4 × AA battery holder + batteries | 1 | Separate 6 V power for the servos |
| Breadboard and jumper wires | – | Connections |
| Micro-USB cable + 5 V wall charger | 1 | Powers the ESP32 |
| Laptop with a browser | 1 | Shows the dashboard |
| Phone with a 2.4 GHz hotspot | 1 | Internet for cloud uploads |

## Pin assignments

| Part | ESP32 pin | Notes |
| --- | --- | --- |
| Servo T1 / T2 / T3 (signal) | GPIO 13 / 14 / 27 | Red wire to the 6 V rail, brown wire to GND |
| LDR T1 / T2 / T3 (AO) | GPIO 34 / 35 / 32 | VCC to 3V3, GND to GND. ADC1 pins, which keep working while Wi-Fi is on |
| Target LED T1 / T2 / T3 | GPIO 16 / 17 / 18 | Through a resistor; short leg to GND |
| Trigger button | GPIO 19 | Other leg to GND; uses the internal pull-up |
| START button | GPIO 23 | Other leg to GND; uses the internal pull-up |
| RESET button | GPIO 21 | Other leg to GND; uses the internal pull-up |
| Laser control | GPIO 25 | Through 1 kΩ to the 2N2222 base. Laser + to VIN (5 V), laser − to collector, emitter to GND |

**Power:** ESP32 3V3 feeds the top + rail (LDR modules). The 4 × AA pack feeds the bottom + rail (servos). All grounds are joined: ESP32 GND, both breadboard ground rails and the battery's −.

## Setup

### 1. Supabase (once)

1. Create a free project at [supabase.com](https://supabase.com).
2. Open **SQL Editor → New query** and run these scripts in order:
   1. `supabase_setup.sql`: creates the `scores` table and its access rules
   2. `supabase_step2.sql`: adds per-round, reaction-time and missed-target columns
   3. `supabase_skill.sql`: adds the `skill` column
3. Under **Project Settings → API**, copy the project URL and the publishable key.

### 2. Arduino IDE

1. Install [Arduino IDE 2](https://www.arduino.cc/en/software).
2. In **Boards Manager**, install **esp32 by Espressif Systems**.
3. In **Library Manager**, install **ESP32Servo**. Everything else comes with the ESP32 package.

### 3. Configure and upload

```bash
git clone https://github.com/ed-devv/target-frenzy
```

1. In `firmware/sketch/`, copy `secrets.example.h` and rename the copy to `secrets.h`.
2. Fill in `secrets.h`: the hotspot name and password (2.4 GHz), the Supabase URL and key, and a name and password for the booth Wi-Fi.
3. Open `firmware/sketch/sketch.ino` in Arduino IDE.
4. Select **Tools → Board → ESP32 Dev Module**.
5. Select **Tools → Partition Scheme → Huge APP (3MB No OTA/1MB SPIFFS)**. The sketch needs the space, and changing the scheme later erases saved scores.
6. Select the port and click **Upload**.
7. Open the Serial Monitor at **115200 baud** to see the Wi-Fi status and the ESP32's IP address.

`secrets.h` is listed in `.gitignore`, so your passwords and keys are never committed.

## Running the booth

1. Turn on the phone hotspot, then power the ESP32. The targets stand up when it's ready.
2. Connect the laptop to the **TargetFrenzy** Wi-Fi and open `http://192.168.4.1`, or stay on the hotspot and open `http://targetfrenzy.local`.
3. Click **Turn on sound** on the dashboard.
4. Press **START**. The targets drop, a countdown plays and round 1 begins.
5. Hold the trigger to fire at targets as they rise. The gun reloads by itself.
6. After round 3, type the player's name on the dashboard and press Enter. The score appears on the leaderboard and uploads to Supabase.
7. Press **RESET** to stop a game at any time. Name a practice game **TEST** to keep it off the leaderboards.

## Intelligent features

Each feature prints its reasoning to the Serial Monitor, so you can follow every decision.

| Feature | Looks at | Method | Result | Serial tag |
| --- | --- | --- | --- | --- |
| Adaptive difficulty | Hit rate and reaction time over the last 6 targets | Sugeno fuzzy logic, 9 rules | Targets stay up from 30% shorter to 30% longer | `[FUZZY]` |
| Smart target selector | How far the player must turn, how long each target has waited, how often the player misses it | Greedy heuristic search (40 / 30 / 30 weights) | Which target rises next | `[SEARCH]` |
| Skill groups | Hit rate, shot accuracy, reaction time | K-Means (k = 3), trained on 40 real games | Beginner, Sharpshooter or Pro | `[KMEANS]` |

The K-Means model was trained in Google Colab (`ml/TargetFrenzy_KMeans.ipynb`). Its scaler values and three group centers are copied into `sketch.ino` as `KM_MEAN`, `KM_STD` and `KM_CENTER`. To retrain, export the `scores` table as CSV, run the notebook, and paste the new values into the sketch.

## Repository structure

```
target-frenzy/
├── firmware/sketch/
│   ├── sketch.ino              # The whole game, dashboard, web server and cloud upload
│   ├── fonts.h                 # Dashboard fonts, served by the ESP32
│   └── secrets.example.h       # Template for Wi-Fi and Supabase settings
├── ml/
│   ├── TargetFrenzy_KMeans.ipynb   # Trains the skill groups
│   ├── scores_dataset.csv          # All 72 recorded games (training data)
│   ├── players_with_skill.csv      # 40 usable games with their skill labels
│   ├── fig_clusters.png            # The three player groups
│   └── fig_elbow_silhouette.png    # How k = 3 was chosen
├── web/                        # Optional online leaderboard (not deployed)
├── supabase_setup.sql          # Creates the scores table and access rules
├── supabase_step2.sql          # Adds extra stat columns
├── supabase_skill.sql          # Adds the skill column
└── .gitignore                  # Keeps secrets.h out of the repo
```

## Security and privacy

- **No secrets in the repo.** Passwords and keys live only in `secrets.h`, which is git-ignored.
- **Encrypted uploads.** Games are sent to Supabase over HTTPS.
- **Least privilege.** Supabase Row Level Security lets the device's key only add and read scores, never change or delete them.
- **Minimal data.** We store only a player-chosen name or nickname and the game statistics.
- **Known limitation:** the upload doesn't verify Supabase's certificate (`setInsecure()`). The connection is encrypted, but a production version should use `setCACert()`.

## Testing

Upload times measured from the Serial Monitor over five games averaged **2,445 ms** (range 2,139 to 2,879 ms). Uploads run in the background between games, so they never affect play. The full test log is in our technical documentation.