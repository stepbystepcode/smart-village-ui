# 智慧农庄 (Smart Village UI)

Mobile-first frontend for **智慧农庄**, a rural village app that combines farm tools, village affairs, and a small agricultural marketplace.

This repository is the Quasar / Vue client. Login, catalog, favorites, and soil-image analysis talk to a companion backend. A related Kotlin service lives at [stepbystepcode/smart-village](https://github.com/stepbystepcode/smart-village).

## Tech stack

| Area | Choice |
| --- | --- |
| UI | [Quasar](https://v2.quasar.dev/) 2, Vue 3, Vue Router 4, Vuex 4 |
| Language | TypeScript, with some page scripts in JavaScript |
| Bundler | Vite via `@quasar/app-vite` |
| HTTP | Axios |
| Mobile shell | Capacitor 2 (Android project under `src-capacitor/`) |
| Tooling | ESLint, Prettier, TypeScript 4 |

Node.js versions declared in `package.json`: `^18 || ^16 || ^14.19`. GitHub Actions currently builds with Node 18.

## Features

The app uses a bottom tab bar with four main sections:

- **首页 (Home)** — greeting, browser geolocation, and live weather from the Amap (高德) reverse-geocode and weather APIs. Shortcuts include soil detection, crop recommendation, seed purchase, expert consultation, planting guidance, and machinery recruitment.
- **政务 (Affairs)** — village notices with tabs for 党务公开, 政务公开, and 村务公开; a 书记信箱 form; and article detail pages. Notice lists currently come from local sample data in `src/data/db.js`.
- **电商 (Shop)** — product and seed catalogs (`/shop?type=goods` or `/shop?type=seed`), search, product detail, and favorites. Catalog requests send a JWT from `localStorage` when the user is logged in.
- **我的 (Profile)** — login and signup, display of the signed-in username from the JWT, and lists for favorites, followed shops, and browsing history. Order-status buttons are present in the UI.

Additional screens:

- Camera capture (`/home/test`) uploads a photo for soil-type classification and shows recommended crops on `/home/result/:type`.
- A simple customer-service chat layout (`/chat`).
- Login (`/user/login`) and signup (`/user/signup`). Successful login stores the returned token as `localStorage.auth`.

## Backend endpoints used by the UI

These hosts are hardcoded in the page components:

| Purpose | Endpoint |
| --- | --- |
| Login | `POST http://8.130.101.128:8080/api/login` |
| Signup | `POST http://8.130.101.128:8080/api/signup` |
| Catalog / product | `GET http://8.130.101.128:8080/api/data/{type}/` and `.../{type}/{id}` |
| Favorites, follows, history | `GET http://8.130.101.128:8080/api/user/item/?type=` |
| Soil image analysis | `POST http://8.130.101.128:8081/api/pic` |

The Axios boot file still contains a placeholder `https://api.example.com` instance; the pages above call Axios directly.

Shop, profile lists, login, signup, and soil analysis need the backend to be reachable. Affairs notice content can still render from the local sample data.

## Prerequisites

- Node.js 16 or 18 (see `engines` in `package.json`)
- npm 6.13.4 or newer
- [Quasar CLI](https://v2.quasar.dev/quasar-cli-vite/installation): `npm install -g @quasar/cli`

For an Android package you also need a JDK and the Android SDK. The existing Capacitor project targets `minSdkVersion` 21.

## Setup

```bash
git clone https://github.com/stepbystepcode/smart-village-ui.git
cd smart-village-ui
npm install
```

## Development

```bash
quasar dev
```

The dev server opens a browser window automatically (`devServer.open` in `quasar.config.js`). The default route redirects to `/home`.

Lint and format:

```bash
npm run lint
npm run format
```

## Production build

Web (SPA):

```bash
quasar build
```

Output is written under `dist/spa`.

Android via Capacitor (the native project is already in `src-capacitor/`):

```bash
quasar build -m capacitor -T android
```

If the Capacitor mode is missing in a fresh checkout, add it first:

```bash
quasar mode add capacitor
```

## Project layout

```text
src/
  boot/axios.ts          Axios plugin registration
  components/            Shared UI pieces
  css/                   App and Quasar SCSS
  data/db.js             Sample notices, news, and product copy
  layouts/               Main tab layout and login/signup layout
  pages/                 Home, Affairs, Shop, and Profile screens
  router/                Vue Router routes (history mode)
  store/                 Vuex store (currently unused by pages)
src-capacitor/           Capacitor Android / iOS wrapper
public/                  Static images, icons, and weather SVGs
quasar.config.js         Quasar app configuration
```

## Continuous integration

Pushes to `main` run `.github/workflows/main.yml`. The workflow installs dependencies, builds a Capacitor Android APK, and publishes a GitHub Release asset.

## Configuration notes

- App display name: **智慧农庄** (`productName` in `package.json`, Capacitor `appName`).
- npm package name: `xiaohe`.
- Vue Router mode: `history`.
- Quasar Notify plugin is enabled.
- Weather on the home page needs location permission in the browser or WebView.
