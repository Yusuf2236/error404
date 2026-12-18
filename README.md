# VIP UZBE - Luxury Hotel Platform

Multi-platform hotel booking ecosystem: a Next.js website with an admin panel, a
Flutter mobile client, a Capacitor native shell, and a PHP booking API.

## Architecture

| Part | Stack | Path |
| --- | --- | --- |
| Website + Admin | Next.js 16, React 19, TypeScript | `/` (`src/app`), `admin-side/` |
| Mobile app | Flutter / Dart | `flutter_app/` |
| Native shell | Capacitor (Android) | `native/` |
| Booking API | PHP | `backend/api/` |

## Features

- Room & suite catalog with live availability
- Online booking with instant confirmation (`POST /api/bookings`)
- Real-time updates via SSE (`/api/events`)
- Admin dashboard: bookings, rooms, auth
- Multilingual UI (EN / UZ / RU)

## Development

Web / admin:

```bash
npm install
npm run dev          # web on :3000
cd admin-side && npm run dev   # admin on :3001
```

Flutter app:

```bash
cd flutter_app
flutter pub get
flutter run
```

## Author

Yusuf Usmonov - [github.com/Yusuf2236](https://github.com/Yusuf2236)
