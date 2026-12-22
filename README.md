<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/branding/musillow-wordmark-light.png">
    <img alt="Musillow" src="docs/branding/musillow-wordmark-dark.png" width="400">
  </picture>
</p>

<p align="center">
  A self-hosted music and audiobook app with a personal recommendation engine, built in Flutter.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-blue"></a>
  <img alt="Platforms: Android, Android Auto, Linux" src="https://img.shields.io/badge/platform-Android%20%7C%20Android%20Auto%20%7C%20Linux-black">
  <img alt="Flutter 3.44" src="https://img.shields.io/badge/Flutter-3.44-02569B">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-PostgreSQL-009688">
  <img alt="Navidrome" src="https://img.shields.io/badge/Navidrome-Subsonic-0b7ad1">
</p>

<p align="center">
  <img src="docs/screenshots/01-home.jpg" alt="Home" width="23%">
  <img src="docs/screenshots/02-now-playing.jpg" alt="Now playing" width="23%">
  <img src="docs/screenshots/03-explore.jpg" alt="Explore" width="23%">
  <img src="docs/screenshots/04-library.jpg" alt="Library" width="23%">
</p>

<p align="center"><sub><b>Home</b> · <b>Now playing</b> · <b>Explore</b> · <b>Library</b></sub></p>

## Your library, finally listening back

You've put real care into your music collection. Musillow makes it feel alive.
It sits on top of your own [Navidrome](https://www.navidrome.org/) and
[Audiobookshelf](https://www.audiobookshelf.org/) servers and learns what you
love from how you actually listen, then builds daily mixes, quick picks and
discoveries from the library you already own. No streaming subscription, no
third-party account, and your listening history stays on your server.

### Everyone gets their own

Musillow's backend is multi-user from the ground up. Each person signs in to
their own account, connects their own libraries (credentials are encrypted at
rest), and gets recommendations shaped only by their own listening.

## Everything you love about your music, built around you

**Quick Picks that know you**<br>
A three-by-three grid of Replay, Forgotten and Wildcard picks, refreshed from
your play counts, stars and recent listening, and bent by the likes, skips and
completions you give inside Musillow.

**Mixes that surface something new**<br>
Daily Mixes and a Weekly mix lean towards songs you haven't heard, or haven't
heard in a while, instead of replaying your top ten. Public
[ListenBrainz](https://listenbrainz.org/) data turns your favourite artists into
similar artists you already own.

**Explore**<br>
Current charts, top artists and new releases, each with a 30-second preview.

**Audiobooks in the same app**<br>
Browse your Audiobookshelf library, pick up where you left off, and keep your
progress in sync with the server.

**What's playing?**<br>
Tap identify and Musillow listens for a few seconds and names the song. It needs
no API key and no account.

**Background playback and Android Auto**<br>
Lock-screen and notification controls with like and shuffle buttons, and a
browsable library in Android Auto and Android Automotive.

**Make it yours**<br>
The Studio lets you rearrange the home screen with custom blocks, pick icons,
and choose a theme, accent colour and font.

## How it fits together

| Concern | Source | Code |
|---|---|---|
| Accounts, profiles, signals | Musillow backend (FastAPI + PostgreSQL) | `server/app/routers/` |
| Music library and playback | Navidrome (Subsonic API), per user | `app/lib/services/subsonic_client.dart`, `server/app/subsonic.py` |
| Audiobooks and progress | Audiobookshelf, per user | `app/lib/services/abs_client.dart`, `server/app/abs.py` |
| Recommendations | Your library + taste learned from signals | `server/app/recommend.py`, `taste.py`, `mixes.py`, `curation.py` |
| Similar-artist discovery | ListenBrainz public data | `server/app/lb_discover.py` |
| Charts and previews | Apple Music RSS + iTunes lookup | `server/app/explore.py` |
| Song identification | `shazamio` (keyless) | `server/app/identify.py` |
| Android Auto | MediaBrowserService | `app/lib/services/car_browser.dart` |

## Project structure

```
app/                     Flutter client
  lib/screens/           Home, Explore, Library, Now Playing, Studio, accounts, settings
  lib/services/          Navidrome, Audiobookshelf, backend client, player, Android Auto
  lib/widgets/           Quick picks, home sections, mini player, identify sheet
  packages/just_audio/   Vendored just_audio fork with background-playback fixes
  tool/                  Icon generators
server/                  FastAPI backend
  app/                   Routers, recommenders, connectors
  alembic/               Database migrations (applied on start)
```

## Getting started

### Requirements

- A [Navidrome](https://www.navidrome.org/) server (and optionally
  [Audiobookshelf](https://www.audiobookshelf.org/))
- Docker with Compose for the backend
- Flutter **3.44** (Dart 3.12) and the Android SDK to build the app

### Run the backend

```bash
git clone https://github.com/Aerastrata/Musillow.git
cd Musillow/server
cp .env.example .env      # set the Postgres password, JWT_SECRET and SECRET_KEY
docker compose up --build -d
curl localhost:8080/health
```

Migrations apply automatically on start. Generate the secrets with
`openssl rand -hex 32`. The API is designed to be reached over a private
network such as a VPN or overlay rather than exposed to the internet. See the
[server README](server/README.md) for the full API.

### Build the app

```bash
cd app
flutter pub get
flutter build apk --release
```

On first launch, enter your backend's address, create an account, then connect
your Navidrome (and Audiobookshelf) server under your account.

## Development

```bash
cd app && flutter analyze lib && flutter run
cd server && pip install -r requirements.txt && uvicorn app.main:app --reload
```

## Credits

Musillow plays music from your own [Navidrome](https://www.navidrome.org/)
server and audiobooks from [Audiobookshelf](https://www.audiobookshelf.org/).
Similar-artist data comes from [ListenBrainz](https://listenbrainz.org/), and
charts and previews from Apple's public RSS feeds and iTunes Search API. Musillow
is not affiliated with or endorsed by any of them. Fonts are used under their
respective open licences (see `app/assets/fonts/LICENSES.md`). Only use Musillow
with music you have the right to play. Screenshots show album and chart artwork from the
respective rights holders, used only to illustrate the app.

## License

Musillow is free software: you can redistribute it and/or modify it under the
terms of the [GNU General Public License](LICENSE) as published by the Free
Software Foundation, either version 3 of the License, or (at your option) any
later version.
