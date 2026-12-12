<p align="center">
  <img src="docs/poster.png" alt="Sortly, your SMS sorted" width="600">
</p>

<p align="center">
  <a href="https://github.com/buzzyfluxon/sortly/releases/latest"><img alt="Download APK" src="https://img.shields.io/badge/Download-APK-127A72?style=for-the-badge&logo=android&logoColor=white"></a>
  <a href="https://github.com/buzzyfluxon/sortly/releases"><img alt="Latest version" src="https://img.shields.io/github/v/release/buzzyfluxon/sortly?style=for-the-badge&label=Version&color=127A72"></a>
  <a href="https://github.com/buzzyfluxon/sortly/actions"><img alt="Build status" src="https://img.shields.io/github/actions/workflow/status/buzzyfluxon/sortly/build.yml?style=for-the-badge&label=Build"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/License-MIT-127A72?style=for-the-badge"></a>
</p>

# Sortly

Sortly is an SMS app for Android that keeps your inbox tidy. It puts your texts into groups, shows OTP codes clearly and reminds you about bills and trips. Sorting happens on your phone.

## Features

**Inbox**
- Groups for personal, OTP, transactions, bills, travel, deliveries and offers
- Search, pin, move between groups and drafts
- Recycle bin for SMS with a 30 day restore window

**Messaging**
- SMS and photo messages
- Delivery ticks, retry for failed texts and a SIM choice for SMS
- Reply and mark as read from the notification

**OTP and safety**
- Large code with a copy button in the notification
- Optional auto delete for old OTP texts
- Scam checks, spam folder, link warnings and app lock

**Money and reminders**
- Monthly spending from bank messages
- Reminders for bills, deliveries, trains and flights
- Manual backup and restore for SMS

## Install

1. Open the [latest release](https://github.com/buzzyfluxon/sortly/releases/latest) and download the APK.
2. Open the file and allow installs from your browser if Android asks.
3. Open Sortly and set it as your default SMS app.

Sortly needs Android 8.0 or newer.

## Privacy

Sortly has no ads and no tracking. Your messages are sorted on the phone. The app asks for SMS, contacts, phone state and notification access because an SMS app needs them. Internet permission is listed for photo messages.

## Build it yourself

You need JDK 17, the Android SDK and Gradle 8.9.

```
gradle testDebugUnitTest assembleDebug
```

## Contributing

Found a bank or delivery text that Sortly reads wrongly? [Open an issue](https://github.com/buzzyfluxon/sortly/issues) and remove names, numbers and codes before you paste it.

## License

[MIT](LICENSE)
