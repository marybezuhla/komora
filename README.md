<img src=".github/repo_icon.png" width="96" alt="">

# Комора · Komora

Проста, відкрита й безпечна добірка застосунків для Android. Комора встановлює й оновлює вільні застосунки просто з їхніх репозиторіїв на GitHub. Українською та англійською. Безкоштовно, без реклами, акаунтів і стеження. Потрібен Android 12 або новіший та інтернет.

> Відгуки й помилки: «Повідомити про помилку» в Коморі або [Issues](../../issues).

<p>
<img src="fastlane/metadata/android/uk/images/phoneScreenshots/01_home.png" width="200" alt="Список застосунків">
<img src="fastlane/metadata/android/uk/images/phoneScreenshots/03_details.png" width="200" alt="Подробиці застосунку">
<img src="fastlane/metadata/android/uk/images/phoneScreenshots/06_starry_night.png" width="200" alt="Тема Зоряна ніч">
<img src="fastlane/metadata/android/uk/images/phoneScreenshots/07_themes.png" width="200" alt="Вибір теми">
</p>

## Особливості

- 🔐 **Кожен файл перевіряється** перед встановленням: це має бути саме той застосунок, підписаний ключем, вшитим у Комору, і новіший за встановлений.
- 🔔 **Нові версії:** сповіщення й автоматичні оновлення за бажанням, типово вимкнені.
- 🖼️ **Подробиці:** знімки екрана, «Що нового» й технічні подробиці, зокрема ключ підпису.
- ➕ **Інші джерела** за бажанням: будь-який публічний репозиторій GitHub, з попередженням і ключем, що запамʼятовується під час першого встановлення.
- 🎨 **Теми.** Світлі й темні з рідними назвами або кольори телефона.

## Встановлення

- 📲 **Напряму:** завантажте файл `.apk` звідси: [github.com/marybezuhla/komora/releases/latest](https://github.com/marybezuhla/komora/releases/latest) на телефоні й відкрийте його. Android один раз попросить дозволити браузеру встановлювати застосунки.
- 🔄 **З оновленнями:** Комора оновлює й сама себе. Можна й через безкоштовний застосунок Obtainium. Його можна встановити з F-Droid: [f-droid.org/packages/dev.imranr.obtainium.fdroid](https://f-droid.org/packages/dev.imranr.obtainium.fdroid) (F-Droid — це безкоштовний каталог застосунків для Android, щось на зразок Google Play. Усі застосунки там мають відкритий код, без реклами й стеження, а перед публікацією їх перевіряють і збирають самі укладачі каталогу). В Obtainium натисніть «Додати застосунок» і вставте посилання `github.com/marybezuhla/komora`.

## Прозорість

- **Мережа:** лише GitHub і лише через HTTPS; перенаправлення на інші сайти відхиляються. GitHub бачить IP-адресу телефона, коли Комора питає про нові версії, знімки екрана й завантажує файли. Докладно: [PRIVACY.md](PRIVACY.md).
- **Дані** лише в приватній памʼяті Комори, без резервних копій і перенесення на інший телефон. Видалення Комори стирає все.
- **Ключі** застосунків зі списку вшиті в саму Комору й змінюються лише новою версією Комори.
- **Підпис:** справжній APK підписано сертифікатом із відбитком SHA-256 `28:29:13:A5:84:DD:22:43:44:55:52:16:8F:79:A2:83:85:56:1F:3E:BB:F0:1E:DF:93:A0:98:10:D0:FD:4E:27`. Перевірити без жодного застосунку: `apksigner verify --print-certs komora-<версія>.apk` (з Android SDK Build Tools) має показати саме цей відбиток.
- **Збірка:** APK збирається з цього коду в GitHub Actions і підписується лише після схвалення авторки.
- **Як створено:** код написано за допомогою ШІ (Claude, Anthropic) під керівництвом і з тестуванням авторки.

Kotlin · Jetpack Compose. Ліцензія GNU GPL версії 3 або (на ваш вибір) будь-якої пізнішої (GPL-3.0-or-later), без жодних гарантій. Бібліотеки й джерела — [NOTICE.md](NOTICE.md), приватність — [PRIVACY.md](PRIVACY.md), вразливості — [SECURITY.md](SECURITY.md).

---

# Komora · English

A simple, open and safe collection of apps for Android. Komora installs and updates free apps straight from their GitHub repositories. Ukrainian and English. Free, no ads, no accounts, no tracking. Requires Android 12 or newer and the internet.

> Feedback and bugs: "Report a problem" in Komora or [Issues](../../issues).

## Features

- 🔐 **Every file is checked** before it is installed: it must be the right app, signed with the key built into Komora, and newer than the installed one.
- 🔔 **New versions:** notifications and automatic updates if you wish, off by default.
- 🖼️ **Details:** screenshots, "What's new" and technical details, including the signing key.
- ➕ **Other sources** if you wish: any public GitHub repository, after a warning, with its key remembered at the first install.
- 🎨 **Themes.** Light and dark with Ukrainian names, or the phone's colours.

## Install

- 📲 **Directly:** download the `.apk` file from [github.com/marybezuhla/komora/releases/latest](https://github.com/marybezuhla/komora/releases/latest) on your phone and open it. Android asks once to let the browser install apps.
- 🔄 **With updates:** Komora updates itself too. You can also use the free app Obtainium. You can install it from F-Droid: [f-droid.org/packages/dev.imranr.obtainium.fdroid](https://f-droid.org/packages/dev.imranr.obtainium.fdroid) (F-Droid is a free catalogue of Android apps, a bit like Google Play. Every app there is open source, with no ads or tracking, and the catalogue's maintainers check and build each one before publishing it). In Obtainium tap "Add app" and paste `github.com/marybezuhla/komora`.

## Transparency

- **Network:** GitHub only, over HTTPS only; redirects to other sites are refused. GitHub sees the phone's IP address when Komora asks about new versions or screenshots and when it downloads files. In detail: [PRIVACY.md](PRIVACY.md).
- **Data** stays only in Komora's private storage, with no backups or transfer to another phone. Uninstalling Komora erases everything.
- **Keys** of the apps on the list are built into Komora itself and change only with a new version of Komora.
- **Signing:** the genuine APK is signed with a certificate whose SHA-256 fingerprint is `28:29:13:A5:84:DD:22:43:44:55:52:16:8F:79:A2:83:85:56:1F:3E:BB:F0:1E:DF:93:A0:98:10:D0:FD:4E:27`. To check it without any app: `apksigner verify --print-certs komora-<version>.apk` (from the Android SDK Build Tools) must show exactly this fingerprint.
- **Build:** the APK is built from this code in GitHub Actions and signed only after the author approves it.
- **How it was made:** the code was written with AI (Claude, Anthropic), directed and tested by the author.

Kotlin · Jetpack Compose. Licence: GNU GPL version 3 or (at your option) any later version (GPL-3.0-or-later), without any warranty. Libraries and sources: [NOTICE.md](NOTICE.md); privacy: [PRIVACY.md](PRIVACY.md); vulnerabilities: [SECURITY.md](SECURITY.md).
