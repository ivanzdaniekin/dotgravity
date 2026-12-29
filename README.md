# DotGravity 1.2.5

<img src="assets/DotGravityAvatar.png" alt="DotGravity icon" width="100">

**Bring your work into orbit.**

Your tasks and projects at a glance.

[![Download DotGravity 1.2.5](https://img.shields.io/badge/Download-DotGravity%201.2.5-FF5733?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/ivanzdaniekin/dotgravity/releases/download/v1.2.5/DotGravity-1.2.5-macOS-universal.zip)

**[Download ZIP](https://github.com/ivanzdaniekin/dotgravity/releases/download/v1.2.5/DotGravity-1.2.5-macOS-universal.zip)** · [SHA-256 checksum](https://github.com/ivanzdaniekin/dotgravity/releases/download/v1.2.5/DotGravity-1.2.5-macOS-universal.zip.sha256) · [Release notes](https://github.com/ivanzdaniekin/dotgravity/releases/tag/v1.2.5)

SHA-256: `348b267fb115ec3fd514ac4c45d3c3e5bbf1367b02d4de2c910052ca40739acf`

**Experimental release • macOS Universal.** Only the current release is available for download. Existing legacy integrations can keep their locally installed, verified CLI.

[Quick installation guide](00-START-HERE.txt) · [Optional Dot instructions](DOT_INSTRUCTIONS.txt) · [Test results](TEST-RESULTS.txt). Use the ready-to-install release ZIP above, not GitHub's automatic source archive.

DotGravity is a free, independent, non-commercial local macOS dashboard for tasks and projects. It does not execute assistant tasks or read private conversations automatically. It can manually open approved local programs.

## What's new in 1.2.5

- **Local app dashboard:** add a trusted macOS app or a supported native executable, see its observed process state, open or launch it manually; stop only through the supported, confirmed action. Remove a profile without deleting the actual app. Shells, interpreters, scripts and generic commands are intentionally not supported.
- **Scheduler mirror:** an authorized assistant may pass minimal, confirmed schedule metadata via the local CLI. The calendar shows the snapshot time and next run; a stale snapshot is not a live connection. DotGravity cannot contact the scheduler or run a scheduled job.
- **Card dragging:** native mouse/trackpad drag handling and stable horizontal/vertical placement. Occupied target halves expand rather than overlapping cards. Physical two-finger gesture testing is not independently verified.
- **Project rename:** edit a project's name in Projects or Project Map even if no folder is assigned. Folder, project ID, task links and history stay unchanged.

## From 1.1.1: confirmed task storage and local calendar

- **Write receipt:** the new local CLI returns JSON containing `verified:true` only after a successful read-back of the committed record. This proves storage, not work completion. Evidence of completion remains a separate claim supplied by the executor.
- **Last confirmed local write:** the header highlights a confirmed write for up to 120 seconds, then displays its timestamp. It is not a heartbeat, ChatGPT connection or hardware/service availability check.
- **Scheduling through CLI:** `task … --scheduled-at …` accepts an ISO 8601 date with explicit offset or Z. Its optional schedule label and date survive normal task updates. The calendar displays dates but cannot trigger tasks. An assistant should record a real schedule only after its scheduling tool confirms it.
- **Universal app:** both arm64 (Apple Silicon) and x86_64 (Intel), deployment target macOS 14.0. Rosetta testing, when available, does not substitute for testing on a physical Intel Mac.

The legacy CLI and hooks stay in place. They continue to update schema-2 tasks, but cannot provide the new write receipts or schedule flags. The extra schedule/receipt data are stored separately from schema 2 to preserve compatibility. See [INSTALL.md](INSTALL.md) and [SECURITY.md](SECURITY.md).

## Features introduced in 1.1

- **Scenarios:** reusable text templates. Add, edit, copy or explicitly queue a task; no command or workflow is automatically executed.
- **Results:** assign an HTTPS link to a chat or result, or choose a file to reveal in Finder. The result button appears after a reference is assigned. No automatic chat extraction.
- **Calendar:** explicitly assign dates and times in the task inspector; navigate months and open tasks. Uses your Mac's local time zone. No automatic execution or alarms.
- **Task groups:** collapse or expand running, queued, deferred and attention cards independently.
- **Mini mode:** click the unchanged avatar; drag the compact window, optionally pin it above other windows and expand or open a task. Progress shows only reported values.
- **Project map:** click the map icon to expand existing project branches, inspect tasks and open the associated folder.
- **Tool indicators:** view tools reported on running/review cards and stale/verification claims. This is not evidence that the remote service or process is connected.

Existing schema-2 task data and compatible pinned legacy CLIs remain usable. New dates and write receipts use local supplemental storage; results and templates use local app preferences. Keep separate backups of these data, not only the schema-2 database snapshot.

## Quick start (English)

**Requirements:** Intel or Apple Silicon Mac, macOS 14+ (not tested on every supported version). The dashboard itself works locally without an account, API key or subscription.

1. Download the release ZIP and its companion checksum. Store both in the same folder.
2. Open Terminal in that folder, then verify the download:

   ```bash
   shasum -a 256 -c DotGravity-1.2.5-macOS-universal.zip.sha256
   ```

   Continue only if the result is `OK`.
3. Extract the ZIP and move `DotGravity 1.2.5.app` into Applications. Check its local signature:

   ```bash
   codesign --verify --strict --verbose=2 "/Applications/DotGravity 1.2.5.app"
   ```

4. Open DotGravity. It is ad hoc signed, **not Apple-notarized**, so macOS may warn you. Only consider [Apple's app-specific approval](https://support.apple.com/en-us/102445) after verifying the download and trusting its origin. Do not disable Gatekeeper or SIP. A matching checksum does not authenticate the publisher.
5. Click the folder icon, choose **Новый проект** (New project), then optionally **Выбрать папку** (Choose folder). Use **Переименовать** (Rename) even without a folder. Click a card for details, drag the top handle to move it, or right-click/use `⋯` for actions. The original interface is in Russian.

For a new installation, here's an optional synthetic local demo card. On an existing installation use a new unique ID, not an existing project/task. No appointment or task is started:

```bash
BIN="/Applications/DotGravity 1.2.5.app/Contents/MacOS/DotGravity"
"$BIN" --cli project demo "Demo project"
"$BIN" --cli task demo-task "Demo task" waiting --project demo --progress unknown --detail "Local display-only demo"
```

**Optional assistant setup:** read [00-START-HERE.txt](00-START-HERE.txt) and review [DOT_INSTRUCTIONS.txt](DOT_INSTRUCTIONS.txt) before explicitly authorizing your own assistant. No user instructions or permissions are changed automatically.

**Optional integration:** [Connect local Codex CLI hooks](CODEX.md) only for the project you choose. Do not replace existing trusted hooks. [Security and limitations](SECURITY.md) · [Installation (Russian)](INSTALL.md) · [Change history](CHANGELOG.md).

## Update from DotGravity 1.0 / Dotster 1.4/1.5

The app continues to use the compatible schema-2 data directory `~/Library/Application Support/Dotster-1.4`. Do not rename or delete it. Keep the existing Dotster apps and pinned CLI/hooks for rollback; the new application can be installed separately, and does not automatically replace existing integrations. Back up your data before switching. See [INSTALL.md](INSTALL.md).

---

## О приложении

DotGravity 1.2.5 — локальная панель задач и программ для macOS: запуск разрешённых программ вручную, отображение снимка планировщика, свободное перетаскивание и переименование проектов без папки. Обычные функции и совместимость со схемой 2 сохранены. Сценарии, календарь и результаты доступны вручную; календарь также принимает явно назначенные даты через CLI. Локальные подтверждения записи отображаются отдельно от результата задачи. Персонаж не изменён. В одном окне отображаются задачи, проекты, статусы, этапы и история. Карточки можно открывать, перемещать, закреплять, удалять с восстановлением; при добавлении новых карточек раскладка автоматически уплотняется. Приложение не исполняет задачи ассистента, не отправляет личные данные в сеть и не запускает отложенные задачи. Внешние приложения могут самостоятельно работать с сетью.

### Комплектация
- DotGravity 1.2.5.app — универсальное приложение для Intel и Apple Silicon.
- 00-START-HERE.txt, DOT_INSTRUCTIONS.txt — безопасное подключение ассистента только после явного согласия пользователя.
- INSTALL.md — установка, первый запуск, проверка и откат.
- CHANGELOG.md — история улучшений прежних выпусков Dotster и DotGravity.
- CODEX.md и codex/ — необязательная локальная интеграция.
- SECURITY.md — безопасность, конфиденциальность и ограничения.
- NOTICE.txt — условия исходного некоммерческого проекта.
- source/ — исходный код Swift, ресурсы, скрипты сборки и иконки.
- SHA256SUMS.txt — контрольные суммы файлов внутри архива.

Архив не содержит личных задач, истории пользователя, рабочих баз, токенов, конфигураций конкретного компьютера и файлов проектов. Новый пользователь получает свою локальную базу. При переходе с Dotster 1.4/1.5 существующая база сохраняется. Исходные условия некоммерческого использования сохранены; см. NOTICE.txt.
