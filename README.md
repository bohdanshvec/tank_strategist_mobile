# Tank Strategist Mobile

Native Android application for Tank Strategist, built with Kotlin
and Hotwire Native.

The application integrates with the existing Ruby on Rails backend.

## Related repository

Rails application:
https://github.com/bohdanshvec/clash_tanks

Android application:
https://github.com/bohdanshvec/tank_strategist_mobile

## Technology

- Kotlin
- Android SDK
- Android Studio
- Hotwire Native
- Turbo
- WebView
- Existing Ruby on Rails backend

## Project structure

```text
tank_strategist_mobile/
├── android/
├── AGENTS.md
├── README.md
├── ARCHITECTURE.md
├── PROGRESS.md
├── ROADMAP.md
├── DAILY_WORK_PROMPT.md
└── .gitignore
```

## Development direction

Android is the first target platform.

The application will use the existing Rails application for:

- authentication;
- user accounts;
- game data;
- game rules;
- business logic;
- HTML and CSS interface.

The Android application provides:

- native application shell;
- native navigation;
- Android-specific capabilities;
- mobile application lifecycle integration.

## Development environment

- Operating system: Ubuntu Linux
- IDE: Android Studio
- Language: Kotlin
- Target device: physical Android smartphone

Android Emulator is optional. Development should not depend on it.

## Documentation

- `AGENTS.md` — development rules.
- `ARCHITECTURE.md` — application architecture.
- `PROGRESS.md` — completed work.
- `ROADMAP.md` — development plan.
- `DAILY_WORK_PROMPT.md` — daily work instructions.