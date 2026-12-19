# PROGRESS.md

## Текущее состояние

**Stage 1 завершён. Stage 2 выполнен частично. Stage 3 начат.**

Создан отдельный Android-репозиторий Tank Strategist Mobile.
Создан базовый Kotlin-проект Android-приложения.
Первый коммит отправлен на GitHub.

## Репозиторий

- GitHub: `bohdanshvec/tank_strategist_mobile`
- Рабочая ветка: `main`
- Последний коммит: `3785c1e`
- Commit message: `Create initial Android project`
- Первый push выполнен.
- Рабочая копия на Ubuntu синхронизирована с GitHub.

## Выполнено

### Подготовка репозитория

- [x] Создан отдельный Android-репозиторий.
- [x] Настроен Git.
- [x] Настроен SSH-доступ к GitHub.
- [x] Созданы AGENTS.md, README.md, ARCHITECTURE.md,
      PROGRESS.md и ROADMAP.md.
- [x] Подготовлен корневой .gitignore.
- [x] Создана папка android/.
- [x] Создан первый Android-проект.
- [x] Выполнен первый commit и push.

### Android development environment

- [x] Android Studio установлена на Ubuntu.
- [x] Android SDK установлен.
- [x] Выбран Android SDK Platform 35-ext15.
- [x] Установлены Android SDK Build-Tools.
- [x] Установлены Android SDK Platform-Tools.
- [x] Создан базовый Kotlin-проект.

### Базовый Android-проект

- [x] Название: Tank Strategist.
- [x] Package name: com.bohdanshvec.tankstrategist.
- [x] Язык: Kotlin.
- [x] Создан MainActivity.
- [x] Создан AndroidManifest.xml.
- [x] Создан базовый layout.
- [x] Настроен Gradle Wrapper.
- [x] Настроен Version Catalog.
- [x] Настроен корневой .gitignore.

## Текущая конфигурация

- Compile SDK: 35.
- Target SDK: 35.
- Minimum SDK: 28.
- Android Gradle Plugin: 9.5.3.
- Gradle Wrapper: 9.6.0.
- Java compileOptions: 11.
- Gradle JVM memory: 1024 MB.
- Gradle parallel execution: disabled.
- Gradle tooling parallel: disabled.

## Установленное окружение Ubuntu

- Android Studio: /opt/android-studio.
- Android SDK: /home/dan/Android/Sdk.
- Установлены SDK Platform 35-ext15 и Platform 37.
- Установлены Build-Tools 36.0.0.
- Установлены Platform-Tools 37.0.3.
- Android Emulator установлен, но использовать его не планируется.

## Ограничение текущей среды

Android Studio на Ubuntu вызывает зависание ноутбука.

Принято решение перенести дальнейшую разработку на другой ноутбук
с macOS.

Настройка Android Studio и Android SDK на Mac ещё не выполнена.

Разработка должна продолжаться в том же GitHub-репозитории
и ветке main.

## Не выполнено

- [ ] Настроить Android Studio на Mac.
- [ ] Настроить Android SDK на Mac.
- [ ] Проверить Gradle JDK.
- [ ] Проверить Gradle Sync.
- [ ] Выполнить первую успешную сборку.
- [ ] Подключить физическое Android-устройство.
- [ ] Проверить запуск базового приложения.
- [ ] Подключить Hotwire Native.
- [ ] Настроить NavigatorHost.
- [ ] Настроить стартовый URL Rails-приложения.

## Следующий шаг

1. Подготовить Mac для Android-разработки.
2. Клонировать репозиторий tank_strategist_mobile.
3. Открыть папку android/ в Android Studio.
4. Проверить Gradle JDK и Gradle Sync.
5. Выполнить первую сборку приложения.
6. Проверить запуск на физическом Android-устройстве.
7. Перейти к подключению Hotwire Native.