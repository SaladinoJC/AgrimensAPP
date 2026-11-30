# AgrimensAPP Mobile

A mobile application for tracking ARBA/DSISIC procedures and related documents. It helps registered users follow administrative case status changes without manually checking the portal each time.

## Synchronization workflow

```mermaid
flowchart TD
    A[User requests synchronization] --> B[Headless request flow]
    B --> C{Response can be processed?}
    C -->|Yes| D[Parse procedure records]
    C -->|Fallback needed| E[WebView adapter]
    E --> D
    D --> F[Update local SQLite records]
    F --> G[Record status changes]
    G --> H[Dashboard and update history]
```

This diagram documents the synchronization design. Native app screenshots are not included yet; reproducing device-specific behavior requires an Android or iOS development environment. Retrieving real procedures also requires an authorized external account.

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

## Verification

From `mobile/`, run the existing fixture check:

```sh
npm run verify:dsisic-parser
```

It checks sample success, login/session errors, server errors, and responses without procedure JSON. The script contains its own extraction helper; it is a fixture sanity check, not an integration test of the production TypeScript parser or live ARBA authentication.

On a dedicated device or test profile, also verify synchronization, offline access to cached records, filters, and the inactivity lock. Use an authorized account for external services and avoid including personal procedure data in screenshots.

## Project structure

- `mobile/src/screens`: login, dashboard, and status history screens.
- `mobile/src/services/sync`: synchronization and response parsing.
- `mobile/src/db`: local procedure and notification persistence.
- `mobile/src/hooks`: session lifecycle, authentication, and synchronization.

## Additional documentation

[Original documentation in Spanish](README.es.md).
