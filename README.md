# SpeedCam — speed camera warnings for BMW iDrive 7

*Українською: [README.uk.md](README.uk.md)*

An offline app for the BMW iDrive 7 head unit (MGU, e.g. G01 X3, G20 3 Series, G30 5 Series). It warns of fixed speed
cameras on the head-up display, on the instrument cluster and inside the Waze / Google map on the cluster. It is
installed through the community [MGU Store](https://github.com/robertnisipeanu/mgu-store): the head unit downloads the
source from here and builds it itself.

> **Unofficial, not affiliated with BMW. Needs root access to the head unit. Use at your own risk.**
> Read [LEGAL.md](LEGAL.md) before installing: disclaimer, the law on speed camera warnings, data licences.

| HUD | Instrument cluster | Inside the Waze / Google map |
|---|---|---|
| ![HUD](docs/speedcam/img/hud.png) | ![Cluster](docs/speedcam/img/cluster.png) | ![Map banner](docs/speedcam/img/in_map.png) |

| France: danger zone only | USA: mph | German |
|---|---|---|
| ![Zone](docs/speedcam/img/zone_fr.png) | ![mph](docs/speedcam/img/mph_us.png) | ![German](docs/speedcam/img/test_de.png) |

![The app's page](docs/speedcam/img/page_en.png)

- Uses the car's own GPS: no phone, no internet needed while driving.
- Warns ahead of the camera (distance = speed × 20 s, 300 m at least), shows the limit, your speed (amber over the
  limit, red where a fine is usual) and a bar that runs out at the camera. Optional chime over the music.
- Average speed sections: your average, the way left and the speed to hold.
- Europe (EU, United Kingdom, Norway, Switzerland, the Balkans, Moldova) and the 50 US states from OpenStreetMap, France
  also from the official list, Ukraine from the police's list. A database per country or state; the one where the car is
  loads by itself.
- **Respects the law by default:** off in Germany, Switzerland, Liechtenstein, Cyprus, North Macedonia (can be switched
  on at your own responsibility); France: danger zones only. See [LEGAL.md](LEGAL.md).
- Languages: English, Deutsch, Français, Italiano, Español, Polski, Čeština, Українська.

## Install

You need a head unit with root access and the MGU Store installed (see the
[MGU Store's guide](https://github.com/robertnisipeanu/mgu-store)), plus its **cluster-render** service (in the Store).

1. Store → Settings → **Add source** → `RomanZubriychuk/idrive7-speedcam`, branch **`main`** (not "Releases": the
   releases here only carry the camera database index, the Store cannot install them) → **Check now**. If the source is
   already there and the Store says `no catalog release and no <id>@<x.y.z>.tgz`, open it in Settings → Sources →
   **Channel** → `main`.
2. Pick **SpeedCam** → **Install**. The head unit builds it (a minute or two).
3. Updates: Installed → **Update all**; the [CHANGELOG](docs/speedcam/CHANGELOG.en.md) says what is new. The camera
   databases update themselves every two weeks from this repository. Roughly how many cars use it:
   [STATS.md](docs/speedcam/STATS.md).

**SpeedCam from `bmw-sugar-apps` in the car?** Remove it first: the Store updates an app only from the source it was
installed from, and two of them would warn twice. Its settings and chosen countries are set anew.

Step by step: [manual](docs/speedcam/README.en.md).

## Repository layout

```
mgu-repo.json         the Store's description
apps/speedcam/        the app; packs/ holds the camera databases (index.json + one JSON per country / US state)
docs/speedcam/        manuals, changelog, pictures
data/speedcam/        source data (the Ukrainian and the French list)
tools/                the build step on the car (store_build.py), the database build, font baking
test/                 tests
kit/                  MGU App Kit (cauliflowermossgrape, MIT), its fonts extended with European letters
```

The databases are rebuilt every two weeks by [a GitHub workflow](.github/workflows/camera-packs.yml) and committed to
`main`. How to help with cameras, languages and code: [CONTRIBUTING.md](CONTRIBUTING.md).

## Origin and licences

SpeedCam was written by Zakhar Vityk in [bmw-sugar-apps](https://github.com/Zakh294/bmw-sugar-apps). This repository
goes on from there on its own; the history of the code is kept.

Code: MIT ([LICENSE](LICENSE)). `kit/`: MIT (cauliflowermossgrape). `cluster_render_client.js`: MPL-2.0 (Robert
Nisipeanu). Fonts: Ubuntu Font Licence / SIL OFL. Camera data: © OpenStreetMap contributors, ODbL 1.0; Ministère de
l'Intérieur, Licence Ouverte 2.0; the Ukrainian police list (public information). Details: [LEGAL.md](LEGAL.md).
