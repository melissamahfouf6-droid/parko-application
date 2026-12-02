# Parko

A bilingual parking app for Kuwait: find a spot on the map, reserve it, pay from a wallet, and roll a bad API release back.

## Overview and key features

Parko is a Flutter client and a NestJS API. English and Arabic are both first-class, including right-to-left layout.

- Map of parking lots on OpenStreetMap, with optional Google Maps when a key is configured. Markers cluster as you zoom out.
- Reservations, an active session, and a wallet denominated in KWD. Cancelling before the reservation starts refunds the wallet.
- Parko Points: check-in, earn, and redeem points into the wallet.
- Phone OTP sign-in, favorites, lot reviews, a notification inbox, and parking-buddy and driveway-listing flows.
- The API stores data in SQLite through TypeORM. The Flutter app uses in-memory mocks when `PARKO_API_BASE` is unset.
- GitHub Actions builds images by commit SHA, deploys to Kubernetes, and rolls back if the health check or the soak fails.

## System architecture and tech stack

| Layer | Stack |
| --- | --- |
| Mobile | Flutter, Dart, Riverpod 2, GoRouter |
| API | NestJS, TypeScript, TypeORM, SQLite |
| Delivery | Docker, Kubernetes manifests in `k8s/`, GitHub Actions |
| Maps | OpenStreetMap by default, Google Maps when a key is present |

## Visual preview

Screenshots are not in the repository yet. The main path on a device is splash, onboarding, sign-in, the home map, the lot sheet, My Parking, and the wallet.

## Local setup and installation

Prerequisites: Flutter 3.19 or newer (Dart 3). The API needs Node.js 18 or newer.

```bash
flutter pub get
flutter run
```

Start the API:

```bash
cd backend
npm install
npm run start:dev
```

Point the app at it:

```bash
flutter run --dart-define=PARKO_API_BASE=http://127.0.0.1:3000
```

On the Android emulator use `http://10.0.2.2:3000`. Leave `PARKO_API_BASE` unset to run the UI against the in-memory mock.

There is no `.env` file. The API base URL is a compile-time `dart-define`. Google Maps keys stay in gitignored `android/local.properties` and `ios/Flutter/Secrets.xcconfig`. `scripts/setup_mobile.sh` prepares the iOS and Android toolchains. The cluster layout is in `k8s/README.md`.
