<div align="center">

<img src="app/public/icons/icon-192.png" alt="World Clock logo" width="96" height="96">

# World Clock

**Accurate clocks for every time zone you care about, synchronised with public NTP servers.**

![Node.js 20](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![ZimaOS / CasaOS](https://img.shields.io/badge/ZimaOS%20%2F%20CasaOS-ready-4c8bf5)

</div>

---

## Overview

World Clock shows the current time in as many cities and time zones as you like, each as a card with an analog face and a digital readout. Your list is saved on your server, so it looks the same on every device you open it on.

The server checks the real time against six well-known public time servers and the page uses that result instead of trusting the clock of your device. If the time servers cannot be reached, the page keeps working with your device clock and says so.

## Screenshot

![World Clock with pinned clocks](docs/screenshots/pinned.png)

> The screenshot was taken in a test environment without internet access. The synchronisation indicator at the top shows the state you see when the time servers respond, and the list of cities is an example.

## Features

- Analog and digital clock for every time zone, with the day, UTC offset and how far ahead of or behind your own time it is.
- A "This device" card for your own time zone.
- **Pinned** and **All clocks** views, so you can keep a short list in front.
- Search by city or country when adding a clock.
- **Time travel**: a slider that shows every clock at another moment, to plan calls and meetings.
- Drag and drop to reorder clocks.
- Time synchronised with six public NTP servers (Google, Cloudflare, Microsoft, Apple, NIST and the NTP Pool). A sync pill shows how many of them answered, and you can force a new sync from the menu.
- Add or remove every time zone in one step.
- 12-hour or 24-hour display, following your browser's regional setting.
- Export and import your clock list as a backup file.
- Installable as a web app, with a service worker that keeps the interface available offline.
- No dependencies and no database.

## How it works

```mermaid
flowchart LR
    Browser["Browser<br/>clock cards and time travel"] -->|"GET /api/time"| Server["Node.js server<br/>built-in modules only, port 8080"]
    Server -->|"NTP over UDP port 123"| NTP["Google, Cloudflare, Microsoft,<br/>Apple, NIST, NTP Pool"]
    Server -->|"median offset, cached for 60 s"| Browser
    Browser -->|"clock list"| Server
    Server --> File[("data/clocks.json")]
    Server --> Zones["tz-countries.json<br/>city and country search"]
```

The server asks all six time servers, takes the median of the offsets that answer, and sends that offset to the browser. The browser then draws the clocks from that corrected time.

## Project structure

```text
world-clock/
├── app/
│   ├── server.js                   HTTP server, NTP client and REST API
│   ├── tz-countries.json           Time zone to country data for search
│   └── public/                     Web interface
│       ├── index.html
│       ├── app.js                  Interface logic
│       ├── styles.css              Styles
│       ├── service-worker.js       Offline cache for the interface
│       ├── manifest.webmanifest    Web app manifest
│       ├── fonts/                  Bundled font files
│       └── icons/                  App icons
├── data/
│   └── .gitkeep                    Placeholder so the folder exists in the repository
├── docker-compose.yml              Docker Compose file for ZimaOS / CasaOS
└── docs/
    └── screenshots/                Images used in this README
```

## Installation on ZimaOS or CasaOS

### 1. Copy the files to your server

Create the folder `/DATA/AppData/world-clock/app` on your server and copy the **contents** of the repository's `app` folder into it, so that `server.js` sits directly inside `/DATA/AppData/world-clock/app`. The `data` folder is created for you, and the `docs` folder and the compose file do not need to be copied.

```text
/DATA/AppData/world-clock/
├── app/
│   ├── server.js            <- copy
│   ├── tz-countries.json    <- copy
│   └── public/              <- copy the whole folder
└── data/                    <- created automatically
    └── clocks.json              your list of clocks
```

### 2. Add the app

1. Open the **Custom Install** option in your ZimaOS or CasaOS dashboard.
2. Choose **Import** and paste the contents of `docker-compose.yml`.
3. Click **Install**.

There is no dependency download, so the app starts straight away. Open `http://<server-ip>:8089`.

## Configuration

| Variable | Default in compose | Description |
| --- | --- | --- |
| `PORT` | `8080` | Port inside the container. The compose file publishes it on host port `8089`. |
| `DATA_DIR` | `/data` | Folder where `clocks.json` is stored. |

For time synchronisation the container must be able to send UDP traffic to port `123` on the internet. This is allowed by default on a normal Docker network.

## Usage

1. Open the page. Your own time zone is shown as **This device**.
2. Use the search box to find a city or country, and add it as a clock.
3. Pin the clocks you want to see first, and switch between **Pinned** and **All clocks**.
4. Drag the cards to change their order.
5. Click **Time travel** and move the slider to see every clock at another moment.
6. Open the **...** menu to force a new sync, add or remove all time zones, or export and import your clock list.

## Data and backups

Your clock list is stored in `/DATA/AppData/world-clock/data/clocks.json`. Copy that file to back it up, or use **Export backup** in the menu.

## Security notes

- World Clock has no login. Anyone who can reach the server can change the clock list, which holds nothing sensitive. Run it on a trusted network.
- The server only makes outbound NTP requests to the six public time servers listed above.
- If you expose the app outside your home network, put it behind HTTPS, for example with a reverse proxy.

## Run without Docker

You need Node.js 20 or newer. There is nothing to install.

```bash
cd app
mkdir -p ../data
PORT=8080 DATA_DIR=../data node server.js
```

Open `http://localhost:8080`.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The sync pill says "Offline · device clock" | The server could not reach any time server. Check that outbound UDP port `123` is allowed on your network, then use **Force re-sync** in the menu. |
| The page does not load | Make sure `server.js` is directly inside `/DATA/AppData/world-clock/app`. |
| My clocks disappeared after reinstalling | The `data` folder must stay mounted at `/data`. Do not delete it. |
| The port is already in use | Another app uses `8089`. Change the first number in the `ports` entry. |
