# Безпека · Security

**Українською**

**Як повідомити про вразливість.** Приватно, через GitHub: вкладка Security → «Report a vulnerability» у цьому репозиторії. Будь ласка, не пишіть про вразливість у звичайних Issues, поки її не виправлено.

**Строки.**
- Підтвердження, що звіт отримано, — протягом 3 днів.
- Критичну вразливість (доступ до чужих даних, обхід захисту, підроблене оновлення) виправляю протягом 7 днів.
- Решту — у найближчому випуску.

**Що підтримується.** Лише остання версія з [Releases](https://github.com/marybezuhla/komora/releases/latest). Виправлення виходять новою версією; старі не оновлюються.

**Мінімальна версія Android — 12** (API 31): лише з неї Android дає застосунку-крамниці оновлювати застосунки без зайвих запитань і закріплювати за собою їхні оновлення, а старші версії вже не отримують оновлень безпеки.

**Як перевірити, що APK справжній.** Сертифікат підпису має SHA-256 `28:29:13:A5:84:DD:22:43:44:55:52:16:8F:79:A2:83:85:56:1F:3E:BB:F0:1E:DF:93:A0:98:10:D0:FD:4E:27`. Перевірка: `apksigner verify --print-certs komora-<версія>.apk` (apksigner є в Android SDK Build Tools).

**Що обіцяє Комора.** Встановлюється лише застосунок із її списку, підписаний закріпленим ключем, і не старіший за встановлений та за найнижчу дозволену версію. Автоматичні оновлення беруть лише випуски, яким уже дві доби. Мережа лише GitHub через HTTPS, кожне перенаправлення перевіряється. Застосунки з інших джерел Комора не перевіряє: вона лише стежить, щоб оновлення мали той самий ключ, що й перше встановлення.

---

**In English**

**How to report a vulnerability.** Privately, through GitHub: the Security tab → Report a vulnerability in this repository. Please do not describe it in public Issues until it is fixed.

**Timelines.**
- Receipt is confirmed within 3 days.
- A critical vulnerability (access to someone's data, bypassing protection, a forged update) is fixed within 7 days.
- Others in the next release.

**Supported versions.** Only the latest one in [Releases](https://github.com/marybezuhla/komora/releases/latest). Fixes come as a new version; older ones are not updated.

**Minimum Android version: 12** (API 31). Only from there does Android let a store update apps without needless questions and keep their updates to itself, and older versions no longer get security updates.

**How to check that an APK is genuine.** The signing certificate's SHA-256 is `28:29:13:A5:84:DD:22:43:44:55:52:16:8F:79:A2:83:85:56:1F:3E:BB:F0:1E:DF:93:A0:98:10:D0:FD:4E:27`. Check: `apksigner verify --print-certs komora-<version>.apk` (apksigner comes with the Android SDK Build Tools).

**What Komora promises.** Only an app from its list is installed, signed with the pinned key, and never older than the installed one or the lowest allowed version. Automatic updates only take releases that have been out for two days. Network: GitHub only, over HTTPS; every redirect is checked. Apps from other sources are not checked: Komora only makes sure updates carry the same key as the first install.
