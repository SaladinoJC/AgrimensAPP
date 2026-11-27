# AgrimensAPP Mobile

A mobile application for tracking ARBA/DSISIC procedures and related documents. It helps registered users follow administrative case status changes without manually checking the portal each time.

## Features

- Sign in with ARBA credentials, stored on the device using Expo SecureStore.
- Synchronize procedures and keep a local SQLite copy.
- Filter by date, case number, district, status, and procedure type.
- Track status changes and view a history of updates.
- View procedure details and download or share associated documents.
- Unlock with device biometrics or PIN when returning to the app after inactivity.

## Stack and architecture

React Native, Expo, TypeScript, SQLite, Zustand, and WebView.

The synchronization service first attempts a headless flow and falls back to a WebView when needed. A parser extracts procedure data from the ARBA/DSISIC response; local persistence records changes for the notification history.

The app depends on the external ARBA/DSISIC services and requires a valid account to retrieve procedures.

## Run locally

Requires Node.js, npm, and an environment configured for Expo development.

```sh
cd mobile
npm install
npm run start
```

For native development:

```sh
npm run android
# Or, on a supported macOS environment:
npm run ios
```

The project also includes a parser verification script:

```sh
npm run verify:dsisic-parser
```

## Project structure

- `mobile/src/screens`: login, dashboard, and status history screens.
- `mobile/src/services/sync`: synchronization and response parsing.
- `mobile/src/db`: local procedure and notification persistence.
- `mobile/src/hooks`: session lifecycle, authentication, and synchronization.

## Additional documentation

[Original documentation in Spanish](README.es.md).
