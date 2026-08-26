# AURA - AI Voice Life Coach with Smart Location

AURA helps you never forget tasks by reminding you via voice based on both time and your physical location.

## Features implemented in V1:
- **Smart Task Entry**: Add tasks with title, time, and location.
- **Voice Time Reminders**: Scheduled notifications to remind you.
- **Geofence Reminders**: Uses background location to detect when you are within 500m of a task location.
- **Map View**: Visualize tasks and geofences on Google Maps.
- **Theme Support**: Light and Dark mode.
- **Local Storage**: Data persisted using SQLite.

## Setup Instructions:
1.  **Google Maps API Key**: Replace `YOUR_GOOGLE_MAPS_API_KEY` in `android/app/src/main/AndroidManifest.xml` with your actual API key.
2.  **Permissions**: The app will request Location (Always) and Notification permissions on startup.
3.  **Dependencies**: Run `flutter pub get` to install all required packages.

## Packages Used:
- `google_maps_flutter`
- `geolocator`
- `geocoding`
- `flutter_tts`
- `flutter_local_notifications`
- `sqflite`
- `permission_handler`
