# SolarWise

AI-powered residential solar energy management for **Syria**. SolarWise forecasts the next days' solar
power and plans when to run heavy appliances, so the house takes as little as possible from the
electricity meter, plans around the power cuts and keeps the bill low.

It is built for the way Syrian homes really work:

- **Zero battery, zero export (the usual case).** Solar power that is not used at once is lost, and
  anything above the solar power comes from the meter. SolarWise fits the washer, dryer, water heater,
  dishwasher and the other appliances into the sunny hours.
- **With a battery.** Spare solar charges the battery, which is never drained below a protected level.
- **With power cuts (rationing), a generator and a tiered bill.** The plan keeps appliances out of the
  cuts unless sun, battery or generator can carry them, and it counts the cost of every kWh: the cheap
  block of the bill first, then the upper price, then generator fuel.

## What is new in this version

**A. The Syrian grid as it really is**

- **Power-cut schedule.** Either the same "off" hours every day (a block may run past midnight, for
  example 22:00-02:00) or a repeating cycle such as "4 hours on, 2 hours off", counted from a start
  moment. A quarter of an hour counts as "grid on" only if the grid is on for the whole 15 minutes.
- **Generator.** Its size in kW and its price per kWh, both typed in by the owner (there is no default
  price). It is used only during cuts and never charges the battery.
- **Tiered bill with a billing period.** By default the first 300 kWh of each 60-day bill cost 6 SYP
  per kWh and everything above it 14 SYP (reported figures: check your own bill). A flat price, or a
  line exempt from power cuts (17 SYP), can be chosen instead. The kWh used so far in the period = the
  meter reading typed in on a given day, plus the grid energy the live inverter recorded after that
  day (only days before the day being planned). Without a billing start date or a meter reading the
  size of the cheap block left is unknown, so planning assumes none is left and uses the upper price.
  With a battery the inverter does not report grid import, so only the typed reading counts (the page
  says so).
- **Water pump timed to the city water.** A fixture can be marked "needs city water"; it is then only
  planned inside the hours the city water arrives.
- **More rules per fixture.** "Must run today", several allowed time windows (also across midnight),
  optional battery charging from the grid while the grid is on, and, on days with cuts, a value for the
  energy left in the battery at midnight so the plan does not empty it before a night cut.
- **The optimiser now minimises money.** It splits grid energy into the part inside the cheap block and
  the part above it, adds generator fuel, and never plans an appliance into a cut unless solar, battery
  or generator power it. A second, independent simulation of the day (the "referee") checks every plan.
  On a plain day (grid on all day, one price) the plans are identical to the earlier version: an
  automatic check compares 30 test days (made up, with passing clouds) with plans recorded from the
  earlier version.
- **"Why the plan looks like this".** Three to six short sentences, in English and Arabic, made from
  the plan's own figures (sky and dust, cuts, the cheap block, why each appliance moved).

**B. A more accurate forecast**

- **Dust.** The amount of dust and haze in the air (aerosol optical depth, AOD) is now a model input.
  Training uses NASA POWER's hourly AOD (CERES SYN1deg, 2001-2023). The live app uses the Open-Meteo
  air-quality dust forecast (CAMS). If that forecast cannot be fetched, the app uses the last dust
  forecast it saved; if there is none, it switches to separate "no-dust" models. (Dust models fed only
  the typical dust of the month were over-confident, so they are not used.)
- **Roof tilt and direction.** The forecast is made for a reference roof (tilted at the city's
  latitude, facing south) and then moved to the home's own roof with a clear-sky ratio blended with a
  diffuse-light ratio. This was checked for 14 roof shapes in each of the five cities against a pvlib
  calculation (not against a real roof).
- **All five city models were retrained** with the dust input.

**C. Easier to use**

- A **set-up wizard** on the first visit saves the home's settings (place, solar system, grid and bill,
  fixtures).
- A full **Arabic** interface, right to left, and a **dark mode**.
- A **timeline** of the day's plan with the power cuts shaded.
- **One-click start files** (`start_windows.bat`, `start_mac.command`, `start_linux.sh`) that install
  everything and run the app on the laptop only.

**D. An online version with passwords**

- **One server** (`serve.py`) runs the web pages and the API (under `/api`).
- **Everyone can look; changes need the household password**; the Admin page needs the admin password.
  A login lasts 8 hours (a signed cookie). Five wrong passwords lock that password for 15 minutes.
  "Log out everywhere" ends every login on every device.
- **The SmartESS inverter login is stored encrypted on the server** (only a fingerprint of the
  password is kept). The server logs in by itself and reads the inverter every 5 minutes. The live
  readings are public by design.
- **Each fixture may have its own ESP32 board and relay pin** (one board serves one fixture). Boards
  ask `GET /api/device/<board_id>` over HTTPS with one shared device key in the `X-Device-Key` header
  and learn only their own fixture's state.
- **The data sits on a permanent disk** (a Railway volume), so settings, plans and readings survive a
  restart or a new version.

**E. Quality**

- Two independent reviews, one of security (10 findings) and one of the planner's correctness (9
  findings). Each finding was fixed with an automatic check of its own and re-checked by a separate
  verifier.
- A browser test of the finished pages: the logins in online mode, a new user's walk-through in English
  and Arabic, dark mode, phone width, and a code review, followed by fixes.
- **1,105 automatic checks, all passing** (see *Automatic checks*).
- A **model-refinement study** (`refine_model.py`): an over-fitting check, a rolling-origin
  cross-validation, a search over the model's settings and feature selection (see *Model refinement
  study*). The models the app uses were not changed.

## What is in this folder

```
Solarwise/
├── README.md               <- you are here
├── DEPLOY.md               <- how to put the app online (Railway, or a demo on Streamlit Community Cloud)
├── requirements.txt        <- Python packages for the whole project (exact versions)
├── .env.example            <- template for the private settings file .env (passwords, keys)
├── start_windows.bat       <- one-click start on Windows
├── start_mac.command       <- one-click start on a Mac
├── start_linux.sh          <- one-click start on Linux
├── Procfile, .python-version <- start command and Python version for hosting sites
├── .streamlit/config.toml  <- colours of the light and dark theme
│
├── train_pipeline.py       <- PART 1: downloads weather and dust, trains and saves the forecasting models
├── services.py             <- PART 2: live forecast, dust, roof transfer, inverter, calibration, database
├── scheduler.py            <- PART 2: rule-based and MILP (optimal) planners, power cuts, generator, bill
├── household.py            <- PART 2: the home's settings (place, roof, tariff, cuts, generator, water)
├── smartess.py             <- PART 2: logs in to SmartESS and reads the inverter
├── evaluate_scheduler.py   <- PART 2: replays a whole year of plans against the real sun
├── compare_dust_feature.py <- PART 2: before/after comparison of the dust input
├── validate_roof_transfer.py <- PART 2: checks the roof tilt/direction transfer
├── refine_model.py         <- PART 1: the model-refinement study (cross-validation, hyperparameter search,
│                              feature selection); it only reads the models
├── serve.py                <- PART 3: ONE server for the web pages and the API
├── app.py                  <- PART 3: the web app's front door (menu, language, login status)
├── ui/                     <- PART 3: the pages (Home, Fixtures, Settings, Admin, set-up wizard)
├── i18n.py, translations/  <- PART 3: English/Arabic texts
├── auth.py, web_login.py   <- PART 3: passwords, logins, encryption, the device key
├── api.py                  <- PART 3: JSON API for the ESP32 boards and a phone app
├── esp32_relay/
│   └── esp32_relay.ino     <- PART 3: Arduino sketch for one ESP32 relay board
│
├── models/<city>/          <- trained models and benchmark tables, one folder per city
├── reports/                <- result files and charts (one folder per city, the dust comparison, and
│                              refinement/ with the tables of the refinement study)
├── data/weather/           <- 23 years of downloaded weather and dust (already included)
├── docs/                   <- the documents (.docx/.pptx and .pdf): course/ (the course presentation and the
│                              reports 3.1, 3.2 and 3.3), guide/ (the guide to the package), defence/ (the
│                              question banks), and the capstone report, technical brief and earlier deck;
│                              figures/ (report/, deck/, refinement/) and screenshots/; docs/source/ rebuilds
│                              the figures, the decks and the documents
├── static/                 <- files for the API's documentation page (works offline)
└── tests/                  <- automatic checks
```

## Run it on a laptop

### The easy way: double-click a start file

| Computer | What to do |
|---|---|
| Windows | Install **Python 3.12.10**, the last 3.12 release with a Windows installer (later 3.12 releases have none): <https://www.python.org/downloads/release/python-31210/>, "Windows installer (64-bit)". Tick **"Add python.exe to PATH"** on the first installer screen. Then double-click `start_windows.bat`. |
| Mac | Install Python 3.12.10, the last 3.12 release with a macOS installer: <https://www.python.org/downloads/release/python-31210/>, "macOS 64-bit universal2 installer" (or `brew install python@3.12`). Double-click `start_mac.command`. The first time macOS may refuse a file "from an unidentified developer": right-click it, choose **Open**, then **Open** again. If it still does not start, open Terminal in the project folder and type `bash start_mac.command`. |
| Linux | Install Python 3.12 with its `venv` package (Ubuntu 24.04: `sudo apt install python3.12 python3.12-venv`), then run `./start_linux.sh` in a terminal. Debian 12 and Ubuntu 22.04 ship an older Python, which is too old for the pinned packages; Debian 13 ships 3.13, which also works. |

The first start makes a private Python folder (`.venv`) inside the project and installs the packages
(a few minutes; it needs the internet once). Later starts skip that step. The browser then opens
<http://127.0.0.1:8501>. To stop SolarWise, close the black window (or press Ctrl+C in it).

The start files run SolarWise **on this computer only** (address 127.0.0.1). That is on purpose: on a
laptop without passwords, anyone who can open the page could change the settings and switch the relays.

### The manual way

Open a terminal **inside the project folder** (Windows: open the folder in File Explorer, click the
address bar, type `cmd`, press Enter). Then:

```
py -3.12 -m venv .venv          (Mac/Linux: python3.12 -m venv .venv)        once: a private Python
.venv\Scripts\activate          (Mac/Linux: source .venv/bin/activate)     in every new terminal
python -m pip install -r requirements.txt
python -m streamlit run serve.py --server.address 127.0.0.1
```

The private Python folder (`.venv`) keeps the exact package versions away from the computer's own
Python; some systems refuse to install packages without one. If a start file has run once, `.venv`
already exists: just activate it. Keep `--server.address 127.0.0.1`: without it Streamlit listens on
the whole Wi-Fi network, and on a laptop without passwords anyone there could change the settings.
`serve.py` runs the web pages and the API together (the API is at <http://127.0.0.1:8501/api/docs>).
`python -m streamlit run app.py --server.address 127.0.0.1` runs only the web pages.

### From a phone on the same Wi-Fi

First set the two passwords (copy `.env.example`, name the copy `.env`, and fill in
`SOLARWISE_HOUSEHOLD_PASSWORD` and `SOLARWISE_ADMIN_PASSWORD`). Then start it by hand so other devices
can reach it:

```
python -m streamlit run serve.py --server.address 0.0.0.0
```

Open the **Network URL** that Streamlit prints on the phone.

### Without internet

The app keeps working. It uses the last forecast it saved, or typical weather for the date from the
saved history, and says so at the top of the page (badge **Saved forecast** or **Offline replay**).

The trained models are included, so nothing needs to be trained first.

## The pages, and who may do what

| Page | What it shows |
|---|---|
| **Home** | Where the forecast and the dust figure come from, which inverter is connected; today's and tomorrow's solar energy and dust; the forecast chart (P20-P80 band, P50 line, power cuts shaded, a "now" line); the **day planner** (timeline of the runs, "why the plan looks like this", what to do and when, savings against the usual times, start times changed by hand, approve); the **live inverter**; the **switches** of every fixture |
| **Fixtures** | The appliances SolarWise plans: power profile per 15 minutes, priority, allowed hours (also past midnight), usual start time, "runs after", must run, needs city water, in use |
| **Settings** | Place (a trained city or the home's own coordinates), solar system (array, inverter, roof tilt and direction, base load, battery), grid and bill, power cuts, generator, city-water hours, language, currency; "Run the set-up wizard again" |
| **Set up your home** (wizard) | The first settings, one step at a time: place, solar system, grid and bill, fixtures, review and save. The Home banner and the Settings page link to it |
| **Admin** | Model scores (incl. the dust comparison and the roof check), the year-long replay, live calibration, engine comparison, demo tools, the inverter (SmartESS) login, the ESP32 boards and the device key, security |

| Who | May do |
|---|---|
| Everyone with the link | Look at Home, Fixtures and Settings; make a plan (just looking); see the live inverter readings |
| With the **household password** | Approve a plan, switch a fixture by hand, change fixtures and settings, save the wizard |
| With the **admin password** | The Admin page (an admin login also gives household rights) |

- A login lasts **8 hours** on that device. Five wrong passwords within 15 minutes lock that password
  for 15 minutes. The lock is one for the whole site: a stranger can lock it for a while but can never
  guess quickly. **Log out everywhere** (Admin > Security) ends every login on every device; changing a
  password does the same.
- **On a laptop** a password that is not set means "open" (a small note says so). **Online** a password
  that is not set means "closed": nobody can change anything until it is set.
- Visitors without the household login see a home's own coordinates only to one decimal (about 10 km).
- **Arabic:** the switch **English / العربية** at the top of the sidebar, or `?lang=ar` at the end of the
  address. Numbers and clock times stay left to right.
- **Dark mode:** the app menu (the three dots, top right) > **Settings** > **Theme**.
- **Presenting in the evening:** Admin > **Demo tools** has "Pretend it is another time of day" and
  "Work offline". They change only that browser tab. "Approve a demo plan for today" plans today's
  fixtures from 08:00 so the simulated inverter and the switches have something to show.

## Passwords and keys

On a laptop they go in the private file `.env` (a copy of `.env.example`; never share it, git ignores
it). Online they go in the hosting site's variables (see `DEPLOY.md`).

| Variable | Meaning |
|---|---|
| `SOLARWISE_HOUSEHOLD_PASSWORD` | The password for changes: settings, fixtures, switches, approving a plan |
| `SOLARWISE_ADMIN_PASSWORD` | The password for the Admin page |
| `SOLARWISE_SECRET_KEY` | Any text of 16 or more characters. It encrypts the saved inverter login and the device key and signs the login cookies. On a laptop a random one is made in `data/secret.key` if this is blank. **Never change it later**: the saved inverter login and the device key can then no longer be opened, and everyone must log in again |
| `SOLARWISE_DEVICE_KEY` | Optional: a fixed key for the ESP32 boards. Blank = the Admin page makes one |
| `SOLARWISE_DATA_DIR` | Optional: where the database is kept. On Railway the attached volume is used automatically |
| `SOLARWISE_HOSTED` | Set to `1` on a hosting site that is not Railway, so missing passwords mean "closed" |

## The API

With `serve.py` the API lives under `/api` of the same address (for example
`http://localhost:8501/api/docs`, or `https://[app address]/api/docs` online). Run on its own with
`python -m uvicorn api:app --host 0.0.0.0 --port 8000`, the same endpoints have no `/api` in front.
The documentation page lists every endpoint with a "Try it out" button and works without internet.

| Endpoint | What it does | Needs |
|---|---|---|
| `GET /api/health` | Is the server alive, which cities have models, simulated or real inverter, is the 5-minute reader running | - |
| `GET /api/cities` | The Syrian cities SolarWise knows | - |
| `GET /api/forecast` | Solar forecast in 15-minute slots (P20, P50, P80) | - |
| `GET /api/inverter/live` | The inverter right now, plus the calibration factor | - |
| `GET /api/appliances` | The built-in appliances and their power curves | - |
| `POST /api/schedule/optimize` | Plans with both engines, using the saved home settings once they exist; `"approve": true` stores the plan | `X-Household-Password` only to approve |
| `GET /api/schedule/current` | The approved plan of a day | - |
| `POST /api/appliance/toggle` | Switches a fixture on or off by hand, or back to automatic | `X-Household-Password` |
| `GET /api/appliance/state` | Every fixture: mode, state and whether the plan runs it now | - |
| `GET /api/device/<board_id>` | For ONE ESP32 board: should its relay be on? | `X-Device-Key` |

- Reading is open to everyone, like the pages. Planning is open too, but limited: at most 20 appliances
  per request and at most two plans at the same time (a third request is told to try again).
- `GET /api/device/<board_id>` answers `401` for a wrong or missing key, `404` when no fixture uses the
  board, and `503` until a device key has been made on the Admin page. A good answer looks like
  `{"board": "board-washer", "fixture": "washer", "name": "Washing machine", "pin": 26, "on": true,
  "reason": "plan", "poll_seconds": 15, "time": "10:30:00"}` and says nothing about other fixtures.

The app, the API and the 5-minute inverter reader share one database (`solarwise.db` in the data
folder), on the computer or server that runs SolarWise.

## Connecting the real inverter (SmartESS)

SolarWise reads a Voltronic (Axpert-type) inverter through the SmartESS / DessMonitor cloud. Without a
login it uses a realistic **simulated** inverter, and the pages label it as simulated.

1. Open **Admin > Inverter**.
2. Type the username and password of the SmartESS phone app (and a company key only if the installer
   gave one) and press **Save the login**. The password box is emptied at once and never filled in
   again; only a fingerprint of the password is kept, encrypted.
3. Press **Test connection**. If several inverters are found, pick one and press **Use this inverter**.
4. From then on the server logs in by itself and reads the inverter every 5 minutes, even when nobody
   has the page open. The Home page shows the readings to everyone.

The earlier way, the SmartESS keys in `.env` (see `.env.example`), still works on a laptop; a login
saved on the Admin page takes priority.

## The ESP32 boards

Each fixture may have its own ESP32 board with one relay; one board serves one fixture.

1. **Admin > ESP32 boards**: give the fixture a board id (for example `board-washer`) and a relay pin
   from the safe pins (4, 13, 14, 16, 17, 18, 19, 21, 22, 23, 25, 26, 27, 32, 33), then **Save the board**.
2. Press **Reveal the device key** (the first press makes it). The same key goes into every board.
3. Open `esp32_relay/esp32_relay.ino` in the Arduino IDE (board package "ESP32 by Espressif Systems")
   and fill in `WIFI_NAME`, `WIFI_PASSWORD`, `SERVER_BASE` (online `https://[app address]`, at home
   `http://<the computer's address on the Wi-Fi>:8501`), `BOARD_ID` and `DEVICE_KEY`. Upload it.
   At home the computer must run SolarWise so that the Wi-Fi can reach it, with the passwords set (see
   *From a phone on the same Wi-Fi*); the start files allow only the computer itself.

The board asks `GET /api/device/<board_id>` every 15 seconds (the server may change this). Its relay
goes **off** when the server says off, answers 401 or 404, or does not answer three times in a row
(about 45 seconds). If a board is lost, make a new key (**Make a new key**) and copy it into every board.

The sketch is **not yet tested on hardware**.

> **Safety.** A washing machine, dryer or water heater draws 2,000 W or more. Never connect one
> directly to a hobby relay board. The relay must only switch the coil of a **30-40 A DIN-rail AC
> contactor**, installed in a closed enclosure with a correctly rated breaker by a qualified
> electrician.

## Putting it online

`DEPLOY.md` explains, step by step, how to publish the project from your own GitHub copy and run it on
**Railway** with a permanent disk, the three password variables, an always-on server and (optionally)
your own domain; how to show a demo on **Streamlit Community Cloud**; and why **Vercel** does not fit.

## How the forecast works, in one paragraph

Each city's models are trained on 23 years (2001-2023) of hourly weather. The **input** is weather from a
weather model (Open-Meteo ERA5, the same kind of data the live forecast provides) plus the dust in the
air (AOD). The **target** is the power a 5 kWp array on the city's reference roof would have produced,
calculated with pvlib from what the NASA POWER satellite data saw. The models therefore learn how far
reality can fall from a weather model's prediction. Three XGBoost models give **P20** (the safe floor:
real power stayed above it in about 4 of 5 similar hours), **P50** (the middle forecast) and **P80** (the
optimistic case). The forecast is then moved from the reference roof to the home's own roof (tilt and
direction) and scaled to its array and inverter. For an appliance that cannot be paused, planning
against P20 keeps a passing cloud from spinning the meter.

## How the planner works, in one paragraph

The day is cut into 96 slots of 15 minutes. Every appliance has a realistic power curve (a washer draws
2,000 W while it heats water and 250 W while it washes). The **rule-based** engine places the appliances
one by one, must-run and most important first, each where it adds the least cost (grid energy at its
price, generator energy at its fuel price). The **MILP** engine (PuLP) chooses all start times at once
and finds the plan with the lowest cost: grid energy inside the cheap
block, grid energy above it, and generator fuel, with no appliance planned into a power cut unless sun,
battery or generator can carry it. Both obey the same rules: no cycle is interrupted, every appliance
stays inside its allowed hours (and the city-water hours if it needs water), the dryer waits for the
washer, and the total load never exceeds the inverter limit. The referee simulation then re-runs the day
with the plan and checks it; a plan that breaks any rule cannot be approved.

## Results

All figures come from the result files in `models/` and `reports/`, collected in
`docs/source/numbers.json`. Unless said otherwise, the forecast figures were measured on July 2020 to
December 2023, years the models never saw during training, in daylight hours, for a 5 kWp system on the
reference roof.

### Forecast accuracy, Damascus

| Model | MAE (kW) | RMSE (kW) | R2 |
|---|---|---|---|
| Linear Regression | 0.217 | 0.298 | 0.938 |
| Random Forest | 0.130 | 0.230 | 0.963 |
| **XGBoost (P50)** | **0.126** | **0.230** | **0.963** |
| ANN (MLP) | 0.135 | 0.228 | 0.964 |
| *Physics formula only, no ML* | 0.187 | 0.324 | 0.927 |

XGBoost has the lowest average error; Random Forest, XGBoost and the ANN are within 0.002 kW on RMSE and
0.001 on R2. XGBoost cuts the physics formula's average error by 33% (the ANN by 27%, Random Forest by
31%). It is used because the same method also gives P20 and P80. Real power was below P20 in 19.0% of
hours (target 20%), below P50 in 44.8% and below P80 in 74.4% (target 80%).

### Five cities

| City | XGBoost MAE (kW) | R2 | Hours below P20 (target 20%) | Hours below P80 (target 80%) | Error cut against the physics formula |
|---|---|---|---|---|---|
| Damascus | 0.126 | 0.963 | 19.0% | 74.4% | 33% |
| Aleppo | 0.134 | 0.954 | 22.8% | 81.5% | 35% |
| Homs | 0.136 | 0.957 | 20.6% | 79.1% | 37% |
| Latakia | 0.144 | 0.948 | 21.5% | 79.7% | 50% |
| Tartus | 0.139 | 0.953 | 18.2% | 75.5% | 47% |

P20 is close to its 20% target in every city (18.2%-22.8%). P80 stays below its 80% target in four of the
five cities (all but Aleppo).

### Dust: before and after

Same unseen test hours; "before" = the previous models without dust, "after" = the new dust models given
the dust NASA recorded (a best case: live, the app gets the CAMS dust forecast, a different product, so
the live gain is not measured). Heavy dust = AOD above 0.8; clean air = AOD at or below 0.1.

| City | P50 MAE before -> after (kW) | Change | Heavy dust: hours below P20, before -> after | Clean air: hours below P20, before -> after |
|---|---|---|---|---|
| Damascus | 0.150 -> 0.126 | -16.5% | 57.1% -> 23.2% | 7.4% -> 15.7% |
| Aleppo | 0.169 -> 0.133 | -21.2% | 69.3% -> 36.2% | 11.9% -> 19.8% |
| Homs | 0.162 -> 0.136 | -16.0% | 60.6% -> 20.6% | 8.2% -> 21.2% |
| Latakia | 0.179 -> 0.144 | -19.8% | 70.2% -> 23.0% | 6.7% -> 20.8% |
| Tartus | 0.171 -> 0.138 | -19.3% | 66.5% -> 24.4% | 7.6% -> 18.9% |

- The average error falls by 16.0% to 21.2%.
- In heavy dust P20 was a poor floor before (real power fell below it in 57-70% of those hours); after,
  in 21-36%.
- In clean air the P20 line is now crossed **more** often than before (6.7-11.9% of clean hours before,
  15.7-21.2% after): closer to the 20% target, but less cautious than it was.
- Without a dust forecast the app uses the no-dust models, which give exactly the "before" figures.
  (The rejected option, dust models fed only the typical dust, let real power fall below P20 in
  27.1%-32.3% of all hours, so it was not used.)

File: `reports/dust_feature_comparison.csv`.

### Roof tilt and direction

The reference forecast was moved to 14 other roofs per city (tilt 15°, the city's latitude and 45°,
facing east, south-east, south, south-west or west), 70 roof cases in all, and compared with a pvlib
calculation for that roof (not a measurement on a real roof).

- With the transfer, the energy totals stay within **-3.8% to +2.6%** of the calculation (MAE
  0.112-0.184 kW, R2 0.929-0.975). Using the reference forecast unchanged, as the app did before, they
  were **+1.8% to +40.9%** too high.
- Steep east-facing roofs come out up to about 4% low in Damascus and Aleppo (about 2% in Homs) and
  1-3% high on the coast (Latakia, Tartus).

Files: `reports/<city>/roof_transfer_check.csv`.

### Does the planner protect the meter? A year of real days

`python evaluate_scheduler.py --city Damascus` plans 364 days of 2023 (1 January is skipped: its first
hours are missing) for four appliances (washer, dryer, water heater, dishwasher; 5 kWp, 5 kW inverter,
250 W base load, P20 plans with a 10% safety margin), then replays each plan against the power the
panels would have produced that day (pvlib, from NASA satellite data; no panel output was measured).

**The replay is a best case: it plans from ERA5 weather and the dust that was recorded, both known only
after the day.** Its days are plain days (grid on all day, one price, no generator, no battery), so it
does not test power cuts or the tiered bill.

| City | Meter energy from the appliances, unplanned (kWh/day) | MILP planned on P20 (kWh/day) | Saved per year (kWh) | Days the appliances took nothing from the meter (MILP on P20) | Promise held: P20 plans (MILP / rule) | Promise held: P50 plans (MILP / rule) |
|---|---|---|---|---|---|---|
| Damascus | 5.95 | 0.26 | 2,070 | 78.6% | 96.7% / 98.6% | 83.1% / 88.1% |
| Aleppo | 5.94 | 0.47 | 1,994 | 78.3% | 97.3% / 99.4% | 87.4% / 91.5% |
| Homs | 5.95 | 0.36 | 2,034 | 75.8% | 96.4% / 99.4% | 82.9% / 87.7% |
| Latakia | 5.94 | 0.31 | 2,050 | 79.7% | 96.3% / 96.9% | 82.6% / 90.4% |
| Tartus | 5.94 | 0.30 | 2,052 | 80.5% | 95.6% / 99.4% | 84.4% / 90.0% |

- "Promise held" counts only the days on which a plan expected the appliances to take nothing from the
  meter (under 0.05 kWh). In Damascus the MILP on P20 promised that on 269 of the 364 days and kept it on
  260. Plans on P20 kept the promise far more often (95.6-99.4%) than plans on P50 (82.6-91.5%): this is
  the main evidence for planning on P20.
- The MILP beats the rule-based engine in every city, but only slightly: 0.07-0.08 kWh a day less on P20.
- Solar self-consumption rises from 13.5-15.5% unplanned to 39.8-42.8% planned.
- The unplanned case runs the appliances at evening and early-morning hours, so the savings depend on
  that habit.

**The bill.** Valued at the reported upper price of 14 new SYP for every saved kWh, the Damascus saving
(MILP on P20) is 28,982 SYP a year (about 29,000 SYP). That assumes the home always pays the upper price.
If the tiers work as blocks (the first 300 kWh of each 60-day bill at 6 SYP, the rest at 14 SYP), the
saving is about 24,600 SYP. The largest 60-day bill in the Damascus replay falls from 579.9 kWh unplanned
to 257.3 kWh with the plan. With the MILP on P20 the largest bill stays below 300 kWh in every city
(Aleppo comes closest, 295.7 kWh); with the simple rules one Aleppo bill reaches 302.3 kWh.

## Model refinement study

After the models were trained and put into use, a separate study, `refine_model.py`, asked whether they
are over-fitted and whether they could be made better. It first trains the saved models again to prove
that it uses the same recipe. Then it scores them on the training, validation and test years, repeats
the recipe in a rolling-origin cross-validation (five folds, each scored on the two years that follow
the years it learned from), searches seven hyperparameters (47 configurations: the settings in use, 29
random combinations and 17 with one setting changed), tests which of the 13 inputs are needed, and tries
an ensemble. The study only reads the files in `models/`: **the models the app uses are unchanged**. In
the refinement study the test years (20 July 2020 to 31 December 2023) chose nothing: every choice was
made with the earlier years, and the test years were used only to report results (the best settings met
them once, after the search had fixed them).

Headline results (Damascus unless stated; 5 kWp reference roof, daylight hours; "loss" is the average
pinball loss of P20, P50 and P80):

| Question | Result |
|---|---|
| Does the study train the same models? | 111 of 111 checks passed; the largest forecast difference is 0 kW |
| Over-fitting check | MAE 0.107 kW on the training years, 0.124 on the validation years, 0.126 on the test years. No harmful over-fitting: the test MAE is 0.013 to 0.024 kW (10 to 22%) above the training MAE in the five cities, and the unseen test years are no worse than the validation years |
| Cross-validation | MAE 0.131 +/- 0.006 kW over the five folds (0.122 to 0.137 kW); the published test score, 0.126 kW, lies inside that range. The other four cities: 0.140 to 0.151 kW |
| Search over the settings | The settings in use rank 21st of 47. The best ones (learning_rate 0.05, max_depth 8, min_child_weight 20, reg_lambda 100) lower the cross-validation loss by 0.92%, in 5 of 5 folds, and the test MAE from 0.1259 to 0.1247 kW (-0.95%; 95% range -1.49% to -0.42%). Aleppo -1.51%, Latakia -1.21% |
| What the best settings cost | The P50 model grows from 1,647 to 3,457 trees and the three models from 14.8 to 72.5 MB before compression (4.9 times); the cross-validation takes 3.7 times as long |
| Feature selection | Without the dust input the cross-validation loss is 17.9% higher; without the other weather inputs 8.4%, the time encodings 2.3%, the sun geometry 1.2%, the clear-sky inputs 0.4%. With only the ten highest-ranked inputs it is 0.3% higher on average (worse in four folds, better in the earliest one): no gain. With eight inputs: 1.9% higher |
| Ensemble (XGBoost + Random Forest + neural network, P50 only) | Test RMSE -1.8%, test MAE +0.7%; it gives no P20 and no P80 |

**Decision:** the deployed models stay as they are. The best settings are about 1% better, for a model
about five times as large and a full retrain; adopting them is an optional next step. As for every score
in this project, the input is ERA5, so these figures are a best case.

To run the study again (the recorded run trained 1,010 models in 3,591 seconds, about one hour on 4
processor cores):

```
python refine_model.py                     # everything
python refine_model.py --only A B          # only some parts: CHECK, A, B, C, D, E, FIGURES
python refine_model.py --only C --resume   # continue an interrupted search (part C alone: about 46 minutes)
python refine_model.py --only FIGURES      # redraw the 8 pictures from the saved tables (about 3 seconds)
```

Files: `reports/refinement/` (20 result tables, a run log and a `README.md` that explains every table)
and `docs/figures/refinement/` (8 figures). The course report 3.3 in `docs/course/` describes the study.

## Limits you should know about

- **Live inverter readings are public** by design: everyone with the link sees them.
- **One shared device key** for all boards. If a board is lost, make a new key on the Admin page and
  update every board.
- **The ESP32 sketch is not yet tested on hardware**, and heavy appliances need a contactor.
- **The SmartESS client** follows the published protocol notes and was tested only against recorded and
  mock answers, never against a real account during development. Without a login the live inverter is
  **simulated**; present it as a simulation.
- **Dust:** the models learnt from NASA's recorded dust (SYN1deg) but are fed the CAMS dust forecast
  live. These are different products, so the live gain is not measured. Homs, Latakia and Tartus share
  one coarse NASA dust series.
- **The accuracy figures and the year-long replay are a best case.** The input, ERA5, is a reanalysis
  put together after the day, and the replay also used the recorded dust; neither is a day-ahead
  forecast. The replay covers plain days only: savings on days with power cuts, a generator, a battery or
  the tiered bill were not measured.
- **There is no measured PV data.** The "actual" power is calculated with pvlib from satellite sunshine.
  The roof transfer was checked against a calculation, not a real roof; steep east-facing roofs come out
  up to about 4% low in Damascus and Aleppo (about 2% in Homs) and 1-3% high on the coast.
- **In clean air the P20 line is now crossed more often than before** (15.7-21.2% of clean hours, was
  6.7-11.9%), and the P80 line stays below its 80% target in four of the five cities.
- **The tariff figures are reported figures**: check your bill. The default upper price, 14 new SYP per
  kWh, is 1,400 old pounds (Syria removed two zeros from its currency in January 2026). The generator
  price must be entered by the owner.
- **The Arabic wording** has not yet been reviewed by a native speaker for technical terms.
- **The login lock** is kept in the database, but the check that stops many guesses sent at the same
  moment works inside one running server. The online version runs as one server.
- **The models are only valid near the city they were trained for.** For a place more than 50 km from a
  trained city, the app shows a warning.
- Forecasts are hourly. A cloud lasting a few minutes can dip below the hourly P20, so the planner keeps
  an extra safety margin (10% by default).

## Automatic checks

```
python -m pytest
```

Runs **1,105 checks, all passing**, in about 2 minutes, without internet:
the forecasting pipeline, the dust and roof code, both planners with power cuts, generator and tiers,
the household settings, the SmartESS client (against recorded and mock answers), the database, every API
endpoint, the logins and the encryption, the Arabic dictionary, and every page of the web app. One check
compares the MILP plan with a brute-force search over every pair of start times on a small case (washer
and water heater): they agree to within 0.005 kWh. Another checks that on 30 plain test days the new
money-minimising planner gives exactly the plans recorded from the earlier version.

## Re-making the result files (optional)

The trained models and all result files are included. To make them again:

```
python train_pipeline.py                  # Damascus
python train_pipeline.py --city all       # every city, one after another
python evaluate_scheduler.py --city Aleppo        # the year-long replay of one city
python validate_roof_transfer.py --city all       # the roof tilt/direction check
python refine_model.py                            # the model-refinement study (about one hour; only reads the models)
python docs/source/collect_numbers.py             # collects every figure into docs/source/numbers.json
```

The weather and dust history is already in `data/weather/`. A city that is not there yet is downloaded
first (a few minutes per city). Results go to `models/<city>/` and `reports/<city>/`; the refinement
study writes to `reports/refinement/` and `docs/figures/refinement/`. Run one training at a time.
`compare_dust_feature.py` needs the models from before the dust input; its first lines explain how to get
them from the project history.

To add a city, add one line with its name, latitude, longitude and height to `SYRIAN_CITIES` near the top
of `train_pipeline.py`, then run `python train_pipeline.py --city <name>`. The app, the API and
`evaluate_scheduler.py` pick it up from that list.

| Option of train_pipeline.py | What it does |
|---|---|
| `--city NAME` | Damascus, Aleppo, Homs, Latakia, Tartus, or `all` |
| `--feature-source nasa` | The original notebook design, for comparison. Written to `comparison_nasa/`, never over the app's models |
| `--start-year 2010 --end-year 2023` | Use fewer years |
| `--output-dir experiment1` | Write results to another folder |
| `--no-charts` | Skip the charts |

## Version rules in requirements.txt

- **Every package is pinned (`==`)** to the exact version the project was tested with, so a laptop and a
  hosting site install the same thing. Streamlit (1.67.0) and Starlette in particular must match, or the
  app can crash at start-up.
- **xgboost 3.1 or newer.** Model files written by a new XGBoost are misread by older versions. SolarWise
  checks this every time it loads the models and stops with instructions if needed.
- **PuLP below 4.** PuLP 4 removed the built-in solver and changed how optimisation variables are created.
- **cryptography** encrypts the saved secrets and signs the login cookies.

All 1,105 checks pass on Python 3.12 with exactly these versions. Hosting sites are told to use
Python 3.12 by the file `.python-version`.

## Data sources

- **NASA POWER** hourly data (CERES SYN1deg, including the aerosol optical depth AOD_55, and MERRA-2),
  NASA Langley Research Center POWER Project, <https://power.larc.nasa.gov>.
- **Open-Meteo** Historical Weather, Forecast and Air-Quality APIs, <https://open-meteo.com>, licensed
  CC BY 4.0. ERA5 reanalysis contains modified Copernicus Climate Change Service information; the dust
  forecast comes from the Copernicus Atmosphere Monitoring Service (CAMS).
