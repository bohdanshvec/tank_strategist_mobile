# Tank Strategist Mobile

Native Android application for Tank Strategist, built with Kotlin
and Hotwire Native.

The application integrates with the existing Ruby on Rails backend.

## Related repositories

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
└── .gitignore
```

## Development direction

Android is the first target platform.

The application uses the existing Rails application for:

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

## Android configuration

- Language: Kotlin
- Package name: `com.bohdanshvec.tankstrategist`
- Compile SDK: 35
- Target SDK: 35
- Minimum SDK: 28
- Android Gradle Plugin: 9.5.3
- Gradle Wrapper: 9.6.0

## Development environment

Development is being moved to macOS.

The project should be tested on a physical Android smartphone.

Android Emulator is not required.

## Documentation

- `AGENTS.md` — development rules.
- `ARCHITECTURE.md` — application architecture.
- `PROGRESS.md` — completed work and current state.
- `ROADMAP.md` — development plan.