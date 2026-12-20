# Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Language | TypeScript | Types catch mistakes early, and the agent writes better code with them |
| Framework | React Native with **Expo** | One codebase for Android and iPhone (Aziza's requirement) |
| Navigation | Expo Router (file-based, tabs) | Comes with the default Expo template |
| Data | Mock data in TypeScript files, no server yet | TODO: where do menu items and tables come from? |
| Saving bookings | TODO: decide (for example, AsyncStorage on the phone) | TODO |
| Styling | React Native `StyleSheet` | TODO: brand colours, font size for Aziza's parents |

## Data model
The data model follows the class diagram in `docs/uml/`. TODO: list the main
types (classes) and their fields.

## Running the app
- `npx expo start`, then scan the QR code with the Expo Go app,
  or press `w` to open the app in a web browser.

## What we are not using
- No backend server or database in the first version
- TODO
