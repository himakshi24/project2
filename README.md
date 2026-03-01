# FaceAttendApp

A React Native (Expo) mobile app for **face-based attendance** with location verification. Employees check in and check out using the device camera and must be within the configured office location (geofence).

---

## Features

- **Login / Register** – Email-based authentication; profile stored locally (AsyncStorage).
- **Face Check-in / Check-out** – Uses front camera; attendance is allowed only when the device is within the office geofence radius.
- **Attendance History** – View past logs with date, check-in/check-out time, and status (On Time / Early / Late). Working hours: 10 AM – 7 PM.
- **Leave Requests** – Submit leave (Earned, Sick, Casual) with balance tracking.
- **Profile** – View and edit user info; app uses a single default/demo profile if none is set.
- **Settings** – Office location and radius for geofence (stored locally).

All data is stored **only on the device** (no backend or cloud).

---

## Prerequisites

- **Node.js** (v18 or later recommended)
- **npm** or **yarn**
- **Expo CLI** (optional; `npx expo` is enough)
- **Expo Go** on your phone for quick testing, or Android Studio / Xcode for emulators

---

## Setup

1. **Clone or download** the project and open a terminal in the project root.

2. **Install dependencies**
   ```bash
   npm install
   ```
   or
   ```bash
   yarn install
   ```

3. **Start the app**
   ```bash
   npx expo start
   ```
   Then:
   - Scan the QR code with **Expo Go** (Android/iOS), or  
   - Press `a` for Android emulator / `i` for iOS simulator.

4. **Permissions**  
   When prompted, allow:
   - **Camera** – for face check-in/check-out.
   - **Location** – to verify you are within the office area.

---

## Usage

### First run (no profile)

- If no profile exists, the app uses a **demo profile** (e.g. email: `demo@example.com`).
- **Login**: Use that email and any password to log in (demo mode accepts any password when email matches the profile email).
- **Register**: Create a new account from the Register screen; that becomes the only profile and login is valid for that email.

### After login

- **Home** – Shows greeting, current date/time, and a button to **Scan Face to Check-in** (or Check-out if already checked in). Quick actions: History, Leaves, Profile, Support.
- **Attendance** – Open camera; ensure you are **within the office location** (badge shows “OFFICE REACHED” when in range). Tap **Confirm Check-in** or **Confirm Check-out**.
- **History** – List of attendance logs with date, time, and status.
- **Leave Request** – Apply for leave; balances (e.g. Earned, Sick, Casual) are tracked locally.
- **Profile** – View or edit name, email, phone, role, department, etc.

### Office location (geofence)

- Default office location and radius are set in app settings (stored in AsyncStorage).
- Check-in/check-out is **disabled** when the device is outside the configured radius (“OUTSIDE OFFICE”).
- To test without moving, you can temporarily set the office location in code/settings to your current coordinates and a large radius (e.g. 500 m).

---

## Project structure (main parts)

```
FaceAttendApp-master/
├── App.js                 # Root: Navigation + Paper theme
├── app.json               # Expo config (name, permissions)
├── index.js               # Entry point
├── package.json
├── src/
│   ├── screens/           # Login, Home, Attendance, History, LeaveRequest, Profile
│   └── services/
│       ├── DataStore.js   # Auth, attendance, leave, profile, settings (AsyncStorage)
│       └── AttendanceStore.js
├── .cursor/rules/         # Cursor AI agent rules for this project
├── README.md              # This file
└── SUBMISSION.md          # Submission summary (agent, results, comparison, security)
```

- **DataStore.js** is the single place for all persistent data (keys like `@attendance_logs`, `@user_profile`, `@auth_user`, etc.). Screens should use only DataStore, not AsyncStorage directly.

---

## Security and data

- **No backend**: All data stays on the device.
- **No API keys** or secrets in the repo; no external services are used.
- **Demo profile**: Default profile uses placeholder data (e.g. `demo@example.com`) only. No real personal data is included in the codebase.
- Before sharing or submitting, ensure no real emails, names, or phone numbers are left in `DataStore.js` or elsewhere. See **SUBMISSION.md** for the security checklist.

---

## Tech stack

- **Expo** ~54 (expo-camera, expo-location, expo-face-detector)
- **React Navigation** (native-stack)
- **React Native Paper** (Material Design 3, primary color `#6200ee`)
- **AsyncStorage** for local persistence

---

## License

This project is for educational/demo use. Adjust as needed for your organization’s policies.
