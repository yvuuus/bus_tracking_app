# Bus Tracking App

A Flutter app for bus drivers, part of the [Hafilaty](https://github.com/yvuuus/Hafilaty) bus tracking project. A driver logs in, goes online, and the app shares the bus position live through Firebase.

## Features

- Driver login with Firebase Authentication
- Google Map centered on the driver's position
- Online/offline switch
- Live position sent to Firebase Realtime Database and GeoFire while online
- Daily schedule, inbox and driver profile screens
- Light and dark themes

The schedule and inbox currently show sample data written in the code.

## Built with

Flutter, Firebase (Authentication, Realtime Database), GeoFire, Google Maps, Geolocator and Provider.

## Run it

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install), a Firebase project and a Google Maps API key.

```bash
git clone https://github.com/yvuuus/bus_tracking_app.git
cd bus_tracking_app
flutter pub get
```

1. In Firebase, turn on Email/Password sign-in and Realtime Database.
2. Connect the app to your Firebase project with `flutterfire configure`.
3. In Google Cloud, enable the Maps SDK, Geocoding API and Directions API.
4. Put your Maps key in `lib/global/map_key.dart`, `android/app/src/main/AndroidManifest.xml` and `web/index.html`.
5. Start the app:

```bash
flutter run
```

Drivers cannot sign up in the app. Create their accounts in Firebase, under Authentication.

## Data in Firebase

```
drivers/{uid}
├── name, email, carName, carPlateNum, carType
├── status          "online" or "offline"
├── newRideStatus   "idle"
└── location        latitude, longitude, timestamp
activeDrivers/{uid} GeoFire position, removed when the driver goes offline
```

## Code structure

```
lib/
├── main.dart          app start and Firebase setup
├── screens/           splash, map, and driver screens
├── Assistants/        Google Geocoding and Directions requests
├── models/            driver and direction data
├── infoHandler/       shared state (Provider)
├── themeProvider/     light and dark themes
└── global/            shared variables and Maps key
```
