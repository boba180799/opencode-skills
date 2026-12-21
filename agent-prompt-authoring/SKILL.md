---
name: agent-prompt-authoring
display-name: "Agent Prompt Authoring (small-model safe)"
description: "Применять при генерации промтов для агента-исполнителя (Qwen4-35B-A3B-Splash-4bit в OpenCode) на основе refactoring-plan. Оптимизировано под локальный KV-кэш и small-model: закрытые формулировки, чтение по диапазонам строк, явные критерии приёмки, ссылки на активные скиллы по имени."
---

### Предусловие

Сначала определи режим генерации промта:

- **Режим A (Сканирование и сбор брифа):** `.ai/refactoring-plan.md` ещё не требуется. Gemini формирует промт на последовательный запуск `slnx-solution-scanner` → `codebase-architecture-mapper` → `web-chat-architecture-brief` для создания `.ai/web-chat-brief.md`.
- **Режим B (Выполнение шага рефакторинга):** `.ai/refactoring-plan.md` существует и разбит на атомарные шаги. Один промт = один шаг плана (`S1`, `S2`, …). Запрещено объединять шаги. Максимум 3–4 файла на шаг.

### Правила (Rules)
- **Структура промта (обязательна и неизменна):**
  1. `## Контекст` — solution, project, путь к файлам с диапазонами строк, текущее состояние.
  2. `## Задача` — нумерованный список атомарных действий (≤ 7 пунктов).
  3. `## Ограничения` — что нельзя делать; какие активные SKILL.md применимы (по имени).
  4. `## Критерии приёмки` — проверяемые условия (команды с тихим выводом, диагностики).
  5. `## Non-goals` — что НЕ трогать.
  6. `## Инструменты` — какие MCP вызывать (Roslyn MCP / XamlMcp) и когда.
- **Small-model & Cache safe (обязательно):**
  - Никаких открытых вопросов («улучши», «оптимизируй») — только конкретные действия с именами символов/файлов.
  - Все имена типов и методов — из `Roslyn MCP Find References`, не «по памяти».
  - **Запрещено** писать `(прочитать полностью)` для файлов > 150 строк. Всегда указывай **точные диапазоны строк** (например, `MainViewModel.cs:110-185`) или навигацию через символы Roslyn MCP.
  - Если размер шага > 3 файлов — отказаться и запросить разбиение (см. `git-safe-refactoring-workflow`).
  - В задаче коммита запрещай `git add -A` / `git add .` — указывай явный список созданных/изменённых путей.
  - В задаче коммита запрещай `git add -A`, `git add .` и добавление любых файлов из `.ai/` (папка игнорируется Git) — указывай явный список созданных/изменённых файлов кода.
  - При переносе или переименовании `.cs` файлов требовать проверки привязок по имени файла в `.editorconfig` (подавления `CA*`/`IDE*`) и `xmlns` в `.axaml`.
  - **Запрещено** писать «подумай шаг за шагом» / «сначала порассуждай»: для 35B MoE instruct-моделей CoT в промте тратит контекст и снижает точность.
  - **Запрещено** писать общие призывы «примени SOLID» без отсылки к Pattern Decision Matrix из `csharp-architecture-solid`.
  - **Запрещено** упоминать файлы вне текущего шага: модель подтягивает их в контекст и галлюцинирует.
- **Ссылки на скиллы:** В блоке `Ограничения` перечислить точные `name:` только тех SKILL.md, которые подключены в `~/.config/opencode/skills` (например: `csharp-architecture-solid`, `git-safe-refactoring-workflow`, `desktop-async-memory-safety`, `avalonia-12-mvvm`, `mcp-workflow-tool-routing-dotnet-avalonia`).
- **MCP-маршрутизация:** В блоке `Инструменты` явно указать порядок вызовов. Пример: «Перед изменением — `Roslyn MCP: Find References` для `MainViewModel.StartMonitoringAsync`. После изменения — `Roslyn MCP: diagnostics`».
- **Приёмка = проверяемо и компактно:**
  - `dotnet build --no-restore -v quiet` (exit 0, 0 errors).
  - `dotnet test --no-build -v minimal` (exit 0 / N passed).
  - `Roslyn MCP: diagnostics` (0 errors).
  - Скриншот через `XamlMcp` при изменении XAML.
- **Коммит:** указать `Conventional Commits`-сообщение в блоке задачи.
- **Запрещено** включать в промт код-решение (готовую реализацию). Промт — это ТЗ, не патч.
- **Длина промта:** ≤ 150 строк. Если больше — шаг слишком крупный, разбить.

### Эталонный код (шаблон промта)
````markdown
# Prompt — S1: Extract ISpeedMonitor interface

## Контекст
- **Solution:** MyApp (`.slnx`), Project: `src/MyApp.UI` (net8.0, Avalonia 12)
- **Текущее состояние:** `MainViewModel.StartMonitoringAsync` (`MainViewModel.cs:115-178`) содержит логику мониторинга (см. `.ai/architecture-map.md`, нарушение `csharp-architecture-solid` — SRP).
- **Текущий DI:** `App.axaml.cs:35-62` — `IServiceCollection`, `ILogger<T>`, `IMetricsService` уже зарегистрированы.
- **Фрагменты для чтения перед работой:** `MainViewModel.cs:1-45` (конструктор и поля), `MainViewModel.cs:115-178` (`StartMonitoringAsync`), `IMetricsService.cs:1-30`.

## Задача
1. Создать `src/MyApp.Core/ISpeedMonitor.cs` — интерфейс с одним методом `Task<double> GetCurrentSpeedAsync(CancellationToken ct)`.
2. Создать `src/MyApp.Services/SpeedMonitor.cs` — реализацию на `PeriodicTimer` + `IMetricsService` (см. `desktop-async-memory-safety`, раздел «Таймеры»).
3. В `MainViewModel.cs` убрать `StartMonitoringAsync` и поле `_monitoringTask`.
4. Добавить в конструктор `MainViewModel` параметр `ISpeedMonitor` и поле. В `App.axaml.cs` зарегистрировать `SpeedMonitor` как singleton для `ISpeedMonitor`.
5. Коммит: `git add src/MyApp.Core/ISpeedMonitor.cs src/MyApp.Services/SpeedMonitor.cs src/MyApp.UI/ViewModels/MainViewModel.cs src/MyApp.UI/App.axaml.cs && git commit -m "refactor(ui): extract ISpeedMonitor from MainViewModel"`

## Ограничения
- Применимые SKILL.md: `ai-friendly-code-design`, `csharp-architecture-solid`, `desktop-async-memory-safety`, `avalonia-12-mvvm`, `git-safe-refactoring-workflow`, `mcp-workflow-tool-routing-dotnet-avalonia`.
- Только перечисленные 4 файла. Остальные не трогать.
- Никаких изменений в XAML (`MainWindow.axaml`).
- Не менять публичное API `IMetricsService`.

## Критерии приёмки
- `dotnet build --no-restore -v quiet` — exit 0, 0 errors.
- `Roslyn MCP: diagnostics` по изменённым файлам — 0 errors.
- `dotnet test --no-build -v minimal` — все зелёные (включая существующие `MainViewModel_*`).
- `MainViewModel` больше не содержит `Task`-цикла с `PeriodicTimer`.

## Non-goals
- Не менять `MainWindow.axaml`, `App.axaml`.
- Не менять `IMetricsService` / `MetricsService`.
- Не рефакторить `DataService` (это S5).
- Не менять форматирование нетронутых файлов, не сортировать `using`.

## Инструменты
- **Roslyn MCP:** перед правкой — `Find References` на `MainViewModel.StartMonitoringAsync`; после — `diagnostics`.
- **Avalonia Docs:** не требуется (нет нового UI-API).
- **XamlMcp:** не требуется (XAML не меняется).
````