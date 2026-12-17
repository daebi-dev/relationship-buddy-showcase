<p align="center">
  <img src="assets/icon.png" width="120" alt="Relationship Buddy app icon">
</p>

<h1 align="center">Relationship Buddy</h1>

<p align="center">
  <b>A calm iPhone app for staying in touch with the people who matter to you.</b><br>
  Swift · SwiftUI · SwiftData · Contacts · Foundation Models
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Swift-SwiftUI-F05138?logo=swift&logoColor=white" alt="Swift and SwiftUI">
  <img src="https://img.shields.io/badge/Platform-iPhone-000000?logo=apple&logoColor=white" alt="iPhone">
  <img src="https://img.shields.io/badge/Languages-German%20%7C%20English-C94F3D" alt="German and English">
  <img src="https://img.shields.io/badge/Status-in%20development-F2C94C" alt="In development">
</p>

> **About this page.** I am building Relationship Buddy for my own daily life. I am considering releasing it publicly, so the source code stays private for now. This page shows what the app does and how it is built. All names in the screenshots are sample data.

<p align="center">
  <img src="screenshots/home.png" width="200" alt="Home screen with people it is time to reach out to">
  <img src="screenshots/people.png" width="200" alt="People list with last contact">
  <img src="screenshots/profile.png" width="200" alt="Profile of a person with last contact and ideas">
  <img src="screenshots/calendar.png" width="200" alt="Calendar with a planned dinner and a reminder">
</p>

## Why I built it

Friendships rarely end in a fight. Most of the time, nobody gets in touch anymore. I noticed weeks passing without hearing from people I care about, and birthdays reaching me one day too late.

A contacts app stores phone numbers, but it does not tell me when I last spoke to someone. Relationship Buddy does: it shows who I have not heard from in a while, remembers what we talked about last time and keeps birthdays and gift ideas together.

## What it does

- **Your rhythm per person:** weekly, every two weeks, monthly or any interval. The home screen shows who is due, based on that rhythm.
- **One-tap logging** of calls, messages and meetings, with a short note and an optional follow-up date
- **Profiles** with history, interests, gift ideas and a gift budget
- **Calendar** with month, agenda and birthday views, planned meetings and reminders
- **Import from Contacts** through the iOS contact picker, several people at once. Existing people are linked instead of duplicated.
- **Birthday sync with Apple Contacts (optional):** in both directions, switched on by the user
- **Tags** with filtering and grouping, search by name, tag or interest
- **Full backup** as a JSON file, plus an optional daily automatic backup to a folder of your choice
- **Conversation ideas:** from a built-in collection that works offline, from Apple's on-device model, or optionally from OpenAI with your own key
- **German and English**, switchable inside the app

## Engineering highlights

- **Two-way birthday sync without surprises.** Each person stores the last birthday both sides agreed on. Comparing the app value, the contact value and that shared base tells the app which side changed. If both changed, Apple Contacts wins. Deletions are never pushed to the other side.
- **Robust contact matching.** People are linked to contacts by name (also last-name-first and nickname), the last nine digits of a phone number, or an email address, and only when exactly one contact matches. The app also explains iOS's limited contacts access and offers to share more contacts.
- **Lossless backup.** The backup writes raw values, IDs, photos, categories, tags and planned events, so an import restores the exact state. The AI key is never part of a backup.
- **Auto-backup instead of an uninstall warning.** iOS does not tell an app it is being deleted, so warning the user is impossible. Instead the app reminds you after 30 days without a backup and can write a daily backup to iCloud Drive, keeping the last seven.
- **AI only with consent.** Built-in ideas work offline. Sending anything to OpenAI needs your own key, stored in the Keychain, and an explicit consent toggle. No key ships with the app.
- **Feature-based SwiftUI architecture** with a shared design system and pure logic (agenda, sync decisions, matching) separated from the views, so it can be tested without UI.

### Testing

The sync rules, contact matching, backup round trip, auto-backup and reminder logic were tested natively during development. The app does not have a test target in the project yet, and a full test on a physical iPhone is still open.

```text
Relationship Buddy/
├── Features/   Home · People · Profile · Calendar · Settings · Suggestions
├── Models/     SwiftData models (person, interaction, gift idea, planned event, category, tag)
├── Services/   Agenda · Backup · AutoBackup · ContactSync · Notifications · Localization
├── AI/         built-in ideas, on-device model, OpenAI provider
└── Design/     theme, logo, launch animation
```

## Tech stack

| Area | Technology |
|---|---|
| Language | Swift |
| UI | SwiftUI |
| Persistence | SwiftData, fully local |
| Platform APIs | Contacts, ContactsUI, UserNotifications, Keychain |
| On-device AI | Foundation Models (when available) |
| Localization | German and English |

## Numbers

| | |
|---|---|
| Swift code | ~6,700 lines in 27 files |
| Platform | iPhone |
| Languages of the app | German, English |
| Account or server needed | none |

## Status

In development. Notifications, the AI connection and a test on a physical iPhone are still open. A public release is something I am considering.

## Contact

Built by **Ebenezer**, software engineer in Hamburg. The case study on my website explains the app in more detail: [relationship-buddy](https://ebenezer.daebi.workers.dev/projekte/relationship-buddy). For questions or feedback, use the [contact form](https://ebenezer.daebi.workers.dev/#kontakt).

<sub>© Ebenezer. All rights reserved. This repository contains no source code of the app.</sub>
