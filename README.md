# Shuttle Calculator

A mobile app for badminton club managers. It records who played which match with which shuttlecocks, then works out what each player owes.

Splitting an evening's costs evenly makes some players pay for expensive shuttles they never used. Shuttle Calculator charges a shuttle only to the people who played with it.

**Status:** the main flow works from booking courts to collecting payment. The app is not in the app stores yet.

## What it does

- **Sessions:** book courts, record matches of up to four players, and keep scores
- **Shuttles:** track stock by type and see a warning when a type runs low
- **Reuse:** carry a shuttle from one match into the next, or mark an old one as free
- **Settlement:** preview every share, then close the session to lock the charges in
- **Payments:** see what each player owes across sessions, and mark all or part of it as paid

## How the split works

- Court costs are shared by everyone who played at least one match in the session.
- Each shuttle's cost is shared by the players in every match that used it.

Example: the court costs RM20. Players 1 and 2 use a free shuttle. Players 3 and 4 use one RM4 shuttle.

| | Court (RM20 ÷ 4) | Shuttle (RM4 ÷ 2) | Owes |
|---|---|---|---|
| Player 1 | RM5 | – | **RM5** |
| Player 2 | RM5 | – | **RM5** |
| Player 3 | RM5 | RM2 | **RM7** |
| Player 4 | RM5 | RM2 | **RM7** |

## Built with

Expo SDK 57, React Native, TypeScript, expo-router, expo-sqlite, NativeWind and Gluestack UI. All data stays in a SQLite database on the phone. There is no server and no account.

## Run it

You need Node.js and an iOS simulator or Android emulator.

```sh
git clone https://github.com/AdamFilch/shuttle-calculator.git
cd shuttle-calculator
npm install
npm run ios      # or: npm run android
```

To load sample data, keep the dev server running with the app open in the iOS simulator, then run this in a second terminal:

```sh
npm run db:fresh
```

This deletes everything in the app's database first. Add `-- --android` for an Android emulator.

The web version does not work, because the local database does not load in the browser.

## Project layout

| Path | What |
|---|---|
| `app/` | Screens, routed by file name |
| `components/` | UI, grouped by feature |
| `services/` | Database access and the cost calculations |
| `.claude/context/` | Product rules, feature reference and design system |

## Known gaps

- There are no automated tests or CI yet. The cost calculations are the first thing to cover.
- Players cannot be renamed.
- Data cannot be backed up or shared between phones.

## How it was built

I built this with Claude Code, working from written specs. The product rules and specs are in the repository, under `.claude/` and `specs/`.
