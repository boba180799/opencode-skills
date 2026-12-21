---
name: refactoring-plan-generator
display-name: "Refactoring Plan Generator"
description: Применять после codebase-architecture-mapper для превращения
  Architecture Map в атомарный план рефакторинга, согласованный с
  git-safe-refactoring-workflow. Результат — вход для agent-prompt-authoring.
---

### Предусловие
- Существуют `.ai/solution-map.md` и `.ai/architecture-map.md`.
- Применяется skill `git-safe-refactoring-workflow` (атомарность, компиляция
  на каждом шаге).

### Правила (Rules)
- **Метаданные артефакта (обязательно):** Итоговый
  `.ai/refactoring-plan.md` ОБЯЗАН начинаться с YAML-фронтматтера:

  ```yaml
  ---
  generated_at: <ISO-8601 UTC>
  generated_from_commit: <40-char git SHA>
  slnx_sha256: <скопировать из .ai/solution-map.md без изменений>
  ---
  ```

  `slnx_sha256` копируется из `solution-map.md` (как в
  `codebase-architecture-mapper`).
- **Атомарность шага:** Максимум **3–4 файла** на один шаг (см.
  `git-safe-refactoring-workflow`). Если больше — разбивать.
- **Статус шага (обязательно):** Каждый шаг `S<N>` ОБЯЗАН содержать поле
  `Status:` со значением из закрытого enum `Pending | InProgress | Done`.
  При первичной генерации — `Status: Pending`. Значение `InProgress` и
  `Done` проставляются вручную по ходу выполнения (или через
  `slnx-scan-report-validator`). Отсутствие `Status:` недопустимо —
  валидатор не сможет проверить ожидания файлов (NEW/MODIFY/DELETE).
- **Порядок шагов (строго):**
  1. Извлечение интерфейса/абстракции (без изменения поведения).
  2. Реализация (новая, поведение идентично, либо новый DI-сервис).
  3. Связывание (DI, вызовы).
  4. Тесты (покрытие нового кода по AAA).
  5. Удаление старого кода.
  6. Актуализация документации (см. `readme-generator`):
     - `README.md` — публичное описание архитектуры, стека и команд сборки/тестов (без упоминания AI-агентов и папки `.ai/`), включается в коммит.
     - `.ai/*.md` (`solution-map.md`, `architecture-map.md`) — обновление локальных ignored-артефактов для пайплайна (без `git add`).

- **Каждый шаг компилируется и проходит тесты.** После каждого — прогон
  `Roslyn MCP diagnostics` + `dotnet test`.
- **Non-goals обязательны** — явно перечислить, что НЕ меняем (форматирование,
  переименования, переносы).
- **Конвенция имён шагов:** `S<N> — <краткое описание>`. Пример: `S3 — Wire
  ISpeedMonitor into MainViewModel via DI`.
- **Оценка риска и объёма:** для каждого шага — `Effort: S|M|L`,
  `Risk: Low|Med|High`, `Files: N`.
- **Multi-repo:** если шаг затрагивает соседний репозиторий — пометить
  `[MULTI-REPO]` и указать, в каких репозиториях нужны коммиты (см.
  `multi-repo-projectreferences-solution-links`).
- **Запрещено** объединять в один шаг: рефакторинг + новую фичу; тесты
  + переезд файла; изменение API + миграцию вызовов.

### Эталонный код (шаблон `.ai/refactoring-plan.md`)
````markdown
---
generated_at: 2026-01-15T10:40:00Z
generated_from_commit: a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0
slnx_sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
---
# Refactoring Plan — <SolutionName>

Источник: `.ai/solution-map.md`, `.ai/architecture-map.md`
Целевой TFM после рефакторинга: без изменения
Готовность к промтам: шаги 1..N

## S1 — Extract ISpeedMonitor interface
- **Status:** Pending
- **Goal:** Вынести мониторинг из `MainViewModel` в `ISpeedMonitor`.
- **Files (2):**
  - NEW `src/MyApp.Core/ISpeedMonitor.cs`
  - MODIFY `src/MyApp.UI/ViewModels/MainViewModel.cs` (убрать логику)
- **Symbols:** `MainViewModel.StartMonitoringAsync` (Move to `ISpeedMonitor`),
  `IMonitorService` (не трогать)
- **Validation:** `dotnet build`; Roslyn diagnostics = 0 errors;
  `dotnet test --filter MainViewModel_*` — зелёные.
- **Non-goals:** XAML не трогать; другие VM не трогать.
- **Effort:** S | **Risk:** Low | **Files:** 2
- **Commit:** `refactor(ui): extract ISpeedMonitor from MainViewModel`

## S2 — Implement SpeedMonitor
- **Status:** Pending
- **Goal:** Реализация `SpeedMonitor : ISpeedMonitor` на базе
  `PeriodicTimer` + `IMetricsService`.
- **Files (2):** NEW `src/MyApp.Services/SpeedMonitor.cs`;
  NEW `src/MyApp.Tests/SpeedMonitorTests.cs`
- **Validation:** `dotnet test --filter SpeedMonitorTests` — все зелёные.
- **Non-goals:** UI-биндинги не менять.
- **Effort:** S | **Risk:** Low | **Files:** 2
- **Commit:** `feat(services): implement SpeedMonitor with PeriodicTimer`

## S3 — Wire ISpeedMonitor into MainViewModel via DI
- **Status:** Pending
- **Goal:** Заменить `new SpeedMonitor()` / старую логику на внедрение через
  конструктор.
- **Files (2):** MODIFY `src/MyApp.UI/ViewModels/MainViewModel.cs`;
  MODIFY `src/MyApp.UI/App.axaml.cs` (регистрация в DI)
- **Validation:** `dotnet build`; Roslyn diagnostics; smoke-run (XamlMcp).
- **Non-goals:** Поведение UI не менять.
- **Effort:** S | **Risk:** Med (затрагивает DI)
- **Commit:** `refactor(ui): inject ISpeedMonitor into MainViewModel`

## S4 — Delete old monitoring code
- **Status:** Pending
- **Goal:** Удалить мёртвый код после S3.
- **Files (1):** MODIFY `src/MyApp.UI/ViewModels/MainViewModel.cs`
- **Validation:** `dotnet build` + `dotnet test`.
- **Non-goals:** Не рефакторить попутно.
- **Effort:** S | **Risk:** Low | **Files:** 1
- **Commit:** `refactor(ui): remove dead monitoring code from MainViewModel`

## S5 — Replace new HttpClient() with IHttpClientFactory
- **Status:** Pending
- **Goal:** Перейти на `IHttpClientFactory`.
- **Files (2):** MODIFY `src/MyApp.Services/DataService.cs`;
  MODIFY `src/MyApp.Services/DependencyInjection.cs`
- **Validation:** `dotnet build` + `dotnet test`.
- **Non-goals:** URL-шаблоны не менять.
- **Effort:** M | **Risk:** Med
- **Commit:** `refactor(services): use IHttpClientFactory in DataService`
````

### Выход
Артефакт ОБЯЗАН содержать фронтматтер и `Status:` в каждом шаге
(см. п. 3.1 и п. 3.2). Без `Status:` `slnx-scan-report-validator` не
сможет проверить таблицу ожиданий файлов (NEW/MODIFY/DELETE ×
Pending/InProgress/Done) и присвоит статус `Broken (step-file)`.
