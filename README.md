# DotGravity 1.0

<img src="assets/DotGravityAvatar.png" alt="DotGravity icon" width="100">

**Bring your work into orbit.**

Your tasks and projects at a glance.

[![Download DotGravity 1.0](https://img.shields.io/badge/Download-DotGravity%201.0-FF5733?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/ivanzdaniekin/dotgravity/releases/download/v1.0.0/DotGravity-1.0-macOS-arm64.zip)

**[Download ZIP](https://github.com/ivanzdaniekin/dotgravity/releases/download/v1.0.0/DotGravity-1.0-macOS-arm64.zip)** · [SHA-256 checksum](https://github.com/ivanzdaniekin/dotgravity/releases/download/v1.0.0/DotGravity-1.0-macOS-arm64.zip.sha256) · [Release notes](https://github.com/ivanzdaniekin/dotgravity/releases/tag/v1.0.0)

**SHA-256 (ZIP):** `9060e1fcd2beeff639835d2a9c953f2a7581d98de08a925195749b1a911e1784`

DotGravity is a free, non-commercial local macOS dashboard for tasks, project folders, status, progress and history. It displays updates rather than executing tasks or reading arbitrary ChatGPT conversations. DotGravity 1.0 is a new brand built on Dotster 1.5, retaining all of its improvements; it is not a return to the original Dotster 1.0. This independent experimental build is not an official OpenAI product.

## Quick start (English)

**Requirements:** Apple Silicon (M1 or newer), macOS 14+ (not tested on every supported version). The dashboard itself works locally without an account, API key or subscription.

1. Download the ready-to-use ZIP and its matching checksum above (not GitHub's automatic source archive). Store both in the same folder.
2. Open Terminal in that folder, then verify the download:

   ```bash
   shasum -a 256 -c DotGravity-1.0-macOS-arm64.zip.sha256
   ```

   Continue only if the result is `OK`.
3. Extract the ZIP and move `DotGravity 1.0.app` into Applications. Check its local signature:

   ```bash
   codesign --verify --strict --verbose=2 "/Applications/DotGravity 1.0.app"
   ```

4. Open DotGravity. It is ad hoc signed, **not Apple-notarized**, so macOS may warn you. Only consider [Apple's app-specific approval](https://support.apple.com/en-us/102445) after verifying the download and trusting its origin. Do not disable Gatekeeper or SIP. A matching checksum does not authenticate the publisher.
5. Click the folder icon, choose **Новый проект** (New project), then **Выбрать папку** (Choose folder). Click a card for details, drag the top handle to move it, or right-click/use `⋯` for actions. The original interface is in Russian.

For a new installation, here's an optional local demo card:

```bash
BIN="/Applications/DotGravity 1.0.app/Contents/MacOS/DotGravity"
"$BIN" --cli project demo "Demo project"
"$BIN" --cli task demo-task "Demo task" running --project demo --progress unknown --detail "Ready to review"
```

**Optional integration:** [Connect local Codex CLI hooks](CODEX.md) only for the project you choose. Do not replace existing trusted hooks. [Security and limitations](SECURITY.md) · [Installation (Russian)](INSTALL.md) · [Change history](CHANGELOG.md).

## Update from Dotster 1.4/1.5

The app continues to use the compatible schema-2 data directory `~/Library/Application Support/Dotster-1.4`. Do not rename or delete it. Keep the existing Dotster apps and pinned CLI/hooks for rollback; the new application can be installed separately, and does not automatically replace existing integrations. Back up your data before switching. See [INSTALL.md](INSTALL.md).

---

## О приложении

DotGravity 1.0 — локальная панель задач для macOS, новая версия бренда со всеми улучшениями Dotster 1.5. В одном окне отображаются задачи, проекты, статусы, этапы и история. Карточки можно открывать, перемещать, закреплять, удалять с восстановлением; при добавлении новых карточек раскладка автоматически уплотняется. Приложение не исполняет задачи и не отправляет личные данные в сеть.

### Комплектация
- DotGravity 1.0.app — готовое приложение для Apple Silicon.
- INSTALL.md — установка, первый запуск, проверка и откат.
- CHANGELOG.md — история улучшений прежних выпусков Dotster и DotGravity.
- CODEX.md и codex/ — необязательная локальная интеграция.
- SECURITY.md — безопасность, конфиденциальность и ограничения.
- NOTICE.txt — условия исходного некоммерческого проекта.
- source/ — исходный код Swift, ресурсы, скрипты сборки и иконки.
- SHA256SUMS.txt — контрольные суммы файлов внутри архива.

Архив не содержит личных задач, истории пользователя, рабочих баз, токенов, конфигураций конкретного компьютера и файлов проектов. Новый пользователь получает свою локальную базу. При переходе с Dotster 1.4/1.5 существующая база сохраняется. Исходные условия некоммерческого использования сохранены; см. NOTICE.txt.
