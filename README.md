# Carnet

Carnet is a mobile app that helps shopkeepers keep track of who owes them money. It replaces the paper notebook used for customer credit, and is designed to work without an internet connection.

> **Status:** early development. The project is set up, but the features listed under [Roadmap](#roadmap) are not built yet.

## Tech stack

- **[Expo](https://expo.dev) (SDK 58) and React Native**: one codebase for Android and iOS
- **[Expo Router](https://docs.expo.dev/router/introduction/)**: file-based navigation, where each file in `src/app` is a screen
- **TypeScript** in strict mode

## Getting started

### Prerequisites

- Node.js 22.13 or later in the 22.x line, 24.3 or later in the 24.x line, or 26 and above
- [Expo Go](https://expo.dev/go) on your phone, in a version that supports SDK 58

### Run the app

```bash
git clone https://github.com/melialog/carnet.git
cd carnet
npm install
npx expo start
```

Scan the QR code with the Camera app on iOS, or from Expo Go on Android. Your phone and computer must be on the same network.

### Check types

```bash
npx tsc --noEmit
```

## Project structure

```text
src/app/    Screens and navigation (Expo Router)
assets/     App icons and splash screen
app.json    Expo configuration
```

## Roadmap

Version 1 has three screens: the customer list, adding a customer, and customer details.

- [ ] List customers with their current balance
- [ ] Search for a customer
- [ ] Add a customer
- [ ] View a customer's debts and payments
- [ ] Record a debt or a payment
- [ ] Reject a payment larger than the balance, and explain why
- [ ] Keep data on the device after the app is closed

## Contributing

Code, comments, documentation and commit messages are written in English. Text displayed in the app is written in French, for the shopkeepers who use it.

Commits follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), with the description in the imperative mood ("add", not "added" or "adds"):

```text
feat(customers): add a customer
fix(balance): reject payments above the balance
```
