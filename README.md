# Dotster 1.5 — локальная панель задач для macOS

[![Download Dotster 1.5](https://img.shields.io/badge/Download-Dotster%201.5-2F81F7?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/ivanzdaniekin/dotster/releases/download/v1.5.0/Dotster-1.5-macOS-arm64.zip)

**[Download ZIP](https://github.com/ivanzdaniekin/dotster/releases/download/v1.5.0/Dotster-1.5-macOS-arm64.zip)** · [SHA-256 checksum](https://github.com/ivanzdaniekin/dotster/releases/download/v1.5.0/Dotster-1.5-macOS-arm64.zip.sha256) · [Release notes](https://github.com/ivanzdaniekin/dotster/releases/tag/v1.5.0)

**SHA-256 (ZIP):** `5b1ba25d715ef37088189e06aad31854e5e6a79b232b8f0152cbaeadd2b17d7e`

## Quick start (English)

Dotster is a free, non-commercial local macOS dashboard for viewing tasks, projects, status, progress and history. It is an independent experimental build, not an official OpenAI product. It displays task updates; it does not execute tasks or automatically read arbitrary ChatGPT conversations.

**Requirements:** Apple Silicon (M1 or newer), macOS 14 or newer (not tested on every supported version). The dashboard itself works locally without an account, API key, or subscription.

1. Download the ready-to-use ZIP and its matching checksum above (not GitHub’s “Source code” archive). Keep both in the same folder.
2. Before extracting, open Terminal in that folder and run:

   ```bash
   shasum -a 256 -c Dotster-1.5-macOS-arm64.zip.sha256
   ```

   Continue only if the result is `OK`.
3. Unzip the package in Finder and move `Dotster 1.5.app` into Applications. Read the [installation and security instructions](INSTALL.md) and verify the app’s local signature before first launch.
4. Open Dotster from Applications. This release has an ad hoc signature and is **not Apple-notarized**, so macOS may display a security warning. Only consider [Apple’s app-specific approval](https://support.apple.com/en-us/102445) after verifying the download and trusting its origin. Do not disable Gatekeeper or SIP. A matching checksum does not authenticate the publisher.
5. In Dotster, click the folder icon, choose **Новый проект** (New project), then **Выбрать папку** (Choose folder). Click task cards to view details, drag the top handle to move them, and right-click or use `⋯` to see available actions.

Optional: [connect local Codex CLI hooks](CODEX.md) for automatic session status updates in a configured project. This is not required for the dashboard. See [SECURITY.md](SECURITY.md) for the privacy and security boundaries.

**Русская инструкция:** [Установка и первый запуск](INSTALL.md).

---

## О приложении

Dotster показывает задачи, статусы, этапы, проекты и историю работы. Эта сборка основана на бесплатном некоммерческом эксперименте Dotster 1.0. Это не официальный продукт OpenAI.

## Что входит в пакет
- Dotster 1.5.app — готовое приложение для Apple Silicon.
- INSTALL.md — установка, запуск, проверка и откат.
- CHANGELOG.md — изменения с 1.0 до 1.5.
- CODEX.md и codex/ — необязательная локальная интеграция с Codex для нового проекта.
- SECURITY.md — границы безопасности и конфиденциальности.
- NOTICE.txt — условия использования исходного проекта.
- source/ — исходный код Swift, ресурсы и скрипт сборки.
- SHA256SUMS.txt — контрольные суммы файлов пакета.

В архиве отсутствуют реальные задачи, история пользователя, базы данных, токены, конфигурации Codex конкретного компьютера и файлы проектов. При первом запуске создаётся собственная локальная база.

Готовая сборка проверена на Apple Silicon с macOS; заявленная минимальная версия 14.0, но работа на всех предыдущих версиях macOS не проверялась. Подпись ad hoc, нотарификация Apple не выполнена.
