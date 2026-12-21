---
name: slnx-solution-scanner
display-name: "SLNX Solution Scanner"
description: Применять при первом знакомстве с решением (.slnx / .sln) для
  быстрого получения Solution Map без чтения всех исходников. ОБЯЗАТЕЛЬНО первым
  шагом перед любым рефакторингом, анализом архитектуры или написанием промтов
  для агента.
---

### Цель
За один проход построить **Solution Map** — компактный Markdown-артефакт
(≤ 200 строк), описывающий все проекты, TFM, зависимости, точки входа и
красные флаги. Артефакт сохраняется в `.ai/solution-map.md` и передаётся
дальше в `codebase-architecture-mapper`.

### Правила (Rules)
- **Метаданные артефакта (обязательно):** Итоговый `.ai/solution-map.md`
  ОБЯЗАН начинаться с YAML-фронтматтера:

  ```yaml
  ---
  generated_at: <ISO-8601 UTC, например 2026-01-15T10:30:00Z>
  generated_from_commit: <40-char git SHA, `git rev-parse HEAD`>
  slnx_sha256: <sha256 hex от содержимого корневого .slnx>
  ---
  ```

  Хэш считать кросс-платформенно: `sha256sum` (Linux/Astra),
  `shasum -a 256` (macOS), `certutil -hashfile <file> SHA256` (Windows).
  Если `.slnx` отсутствует (только `.sln`), использовать хэш `.sln` и
  пометить в отчёте `sln_format: sln`. Фронтматтер обязателен — иначе
  `slnx-scan-report-validator` присвоит статус `Missing-Metadata`.
- **Строгий порядок чтения (не нарушать):**
  1. `.slnx` (или `.sln`) в корне — только `<Project Path>` и `<Folder>`.
  2. `global.json` — версия SDK.
  3. `Directory.Build.props` / `Directory.Build.targets` в корне и подкаталогах.
  4. `Directory.Packages.props` (CPM) — корневой и при наличии — вложенные.
  5. Для каждого проекта: его `.csproj` (TFM, OutputType, ProjectReference,
     PackageReference, `UseWPF`, `UseAvalonia`).
  6. Только затем — точечные запросы в `Roslyn MCP`.
- **Формат `.slnx` (XML):** `<Project Path="..."/>` — плоский список. Учитывать
  вложенные `<Folder>` (Solution Items) — они не проекты, но могут содержать
  `.editorconfig` и др.
- **Запрещено:** Рекурсивно читать `.cs` файлы. Запрещён текстовый `grep` по
  репозиторию — для семантики есть `Roslyn MCP` (см. skill
  `mcp-workflow-tool-routing-dotnet-avalonia`).
- **Запрещено:** Читать `.cs` файл длиной > 300 строк целиком. Для структуры
  использовать `Roslyn MCP` (Get Document Outline / List Types).
- **Точки входа (обязательно найти для каждого `OutputType=Exe|WinExe`):**
  - `Program.cs`, `App.xaml.cs`, `App.axaml.cs`, `MainWindow.xaml.cs`,
    `MainWindow.axaml.cs`, `Main.axaml.cs`.
- **Публичное API библиотек:** Только список публичных типов/методов через
  `Roslyn MCP`, без тел. Для `netstandard2.0` / `net48` — пометить как
  «legacy» (см. `csharp-legacy-net-framework`).
- **Cross-repo ссылки:** Если `ProjectReference` указывает вне текущего
  репозитория — пометить как внешний, зафиксировать путь (может быть
  `$(ReposRoot)...`, см. `multi-repo-projectreferences-solution-links`).
  Если в workspace действует NuGet-only правило для общих контрактов
  (например, `.ai/rules.md` экосистемы PlantViewer2D), внешний
  `ProjectReference` помечать в «Красных флагах» как нарушение, а не
  как штатную схему подключения.
- **Ограничение вывода:** Один проект — один блок. Итоговый артефакт ≤ 200
  строк. Если проектов > 20 — сводная таблица + детали только для
  executable и «главных» библиотек.
- **Идемпотентность:** Если `.ai/solution-map.md` уже существует, проверять актуальность не по дате файла, а по совпадению `generated_from_commit` с `git rev-parse HEAD` и `slnx_sha256` с текущим хэшем `.slnx` (см. `slnx-scan-report-validator`).


### Эталонный код (шаблон артефакта `.ai/solution-map.md`)
````markdown
---
generated_at: 2026-01-15T10:30:00Z
generated_from_commit: a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0
slnx_sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
---
# Solution Map — <SolutionName>

**SDK:** 9.0.xxx (global.json)
**Solution format:** .slnx
**ReposRoot:** из `Directory.Build.props`
**Projects total:** N (executable: X, libraries: Y, tests: Z)
**Legacy projects (net48 / netstandard2.0):** K

## Сводная таблица
| Project | TFM | OutputType | Layer | Ключевые зависимости |
|---|---|---|---|---|
| MyApp.UI | net8.0 | WinExe | UI (Avalonia 12) | Avalonia, CommunityToolkit.Mvvm |
| MyApp.Core | netstandard2.0 | Library | Domain | — |
| MyApp.Services | net8.0 | Library | Application | Microsoft.Extensions.Http |
| MyApp.Tests | net8.0 | Library | Tests | xUnit, NSubstitute |

## Детали по проектам

### MyApp.UI — `src/MyApp.UI/MyApp.UI.csproj`
- TFM: net8.0 | OutputType: WinExe
- UI: Avalonia 12
- ProjectReference: MyApp.Core, MyApp.Services
- PackageReference (top): Avalonia, Avalonia.Themes.Fluent, CommunityToolkit.Mvvm,
  Microsoft.Extensions.DependencyInjection
- Entry points: `Program.cs` (Main), `App.axaml.cs` (OnFrameworkInitializationCompleted)
- Публичные типы (Roslyn): `App`, `MainWindow`, `ViewLocator`

### MyApp.Core — `src/MyApp.Core/MyApp.Core.csproj`
- TFM: netstandard2.0 (legacy) | OutputType: Library
- PackageReference: Microsoft.Extensions.Logging.Abstractions
- Публичные типы: `IUserRepository`, `UserService`, `User`

## Cross-repo ProjectReference
| From | To |
|---|---|
| MyApp.Core | $(ReposRoot)Shared.Core/src/Shared.Core/Shared.Core.csproj |

## CPM
- `Directory.Packages.props` найден в корне: да
- ManagePackageVersionsCentrally: true

## Красные флаги (кандидаты на рефакторинг)
- `MyApp.UI/MainWindow.axaml.cs:45` — бизнес-логика в code-behind (`avalonia-12-mvvm`)
- `MyApp.Services/DataService.cs:88` — `.Result` в async-цепочке (`desktop-async-memory-safety`)
- `MyApp.Core/MyApp.Core.csproj` — netstandard2.0 + `<Nullable>enable</Nullable>` в общем props
  (`csharp-legacy-net-framework`, `csproj-central-package-management`)
````

### Выход
Артефакт ОБЯЗАН содержать фронтматтер (см. п. 1.1) — без него артефакт
считается невалидным для `slnx-scan-report-validator`.
