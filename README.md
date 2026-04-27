# GPS Spoofer — Android App

Spoof your Android device's GPS system-wide using a list of coordinates stored in Google Sheets.

---

## How it works

1. You create a Google Sheet with location rows (name, lat, lng, delay)
2. The app fetches the sheet via the Google Sheets API
3. Tapping **Start** launches a Foreground Service that loops through the locations
4. Each location is injected using `setTestProviderLocation()` — every app on the device sees the fake GPS

---

## Step 1 — Create your Google Sheet

Make a new Google Sheet with these exact columns in row 1:

| A: name | B: lat | C: lng | D: delay_seconds |
|---------|--------|--------|-----------------|
| Home | 24.8607 | 67.0011 | 30 |
| Office | 24.9008 | 67.0601 | 60 |
| Mall | 24.8607 | 67.0500 | 45 |

- **name** — Label shown in the app
- **lat / lng** — Decimal degrees (e.g. 24.8607, not DMS format)
- **delay_seconds** — How long to stay at this location before moving to the next

> The sheet loops endlessly: after the last row it goes back to the first.

---

## Step 2 — Get a Google Sheets API Key

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (or select existing)
3. Enable **Google Sheets API** (APIs & Services → Library → search "Sheets")
4. Go to **APIs & Services → Credentials → Create Credentials → API Key**
5. Copy the key (starts with `AIza...`)

**Make your sheet readable:**
- In Google Sheets, click **Share**
- Set to **Anyone with the link → Viewer**

---

## Step 3 — Get your Sheet ID

Your Sheet ID is in the URL:

```
https://docs.google.com/spreadsheets/d/  [THIS PART]  /edit
                                           ↑ Sheet ID
```

Example: `1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms`

---

## Step 4 — Set up Developer Options on your device

1. Go to **Settings → About Phone**
2. Tap **Build Number** 7 times rapidly
3. Go back to **Settings → Developer Options**
4. Find **"Select mock location app"**
5. Select **"GPS Spoofer"** (install the app first)

---

## Step 5 — Build & Install

```bash
# Clone / open in Android Studio
# Build → Run on your device (or use gradle)
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

Requirements:
- Android 8.0+ (API 26+)
- Physical device or emulator with Developer Options enabled

---

## Using the App

1. Paste your **Sheet ID** in the first field
2. Paste your **API Key** in the second field
3. Tap **Load Locations from Sheet** — your list appears
4. Tap **▶ Start Spoofing** — the foreground service starts
5. The active location is highlighted in green and scrolls automatically
6. Tap **⬛ Stop** to end — real GPS resumes

The notification bar shows which location is currently active, with a **Stop** button.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| "Access denied" (403) | Check API key; ensure sheet is public |
| "Sheet not found" (404) | Double-check your Sheet ID |
| Location not changing in other apps | Make sure this app is set as Mock Location App in Developer Options |
| App crashes on start | Grant location permissions in Settings → Apps → GPS Spoofer |
| Stops after screen off | Disable battery optimization for this app in Settings |

---

## Project Structure

```
app/src/main/java/com/gpsspoof/
├── MainActivity.kt         # UI, fetches sheet, start/stop buttons
├── MockLocationService.kt  # Foreground service, GPS injection loop
├── LocationAdapter.kt      # RecyclerView adapter with active highlight
├── LocationEntry.kt        # Data model (Parcelable)
└── SheetsApi.kt            # Retrofit client + row parser
```
