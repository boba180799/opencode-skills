---
name: slnx-scan-report-validator
display-name: "SLNX Scan Report Validator"
description: "Применять ПЕРЕД любой передачей .ai/*.md артефактов (solution-map
  / architecture-map / refactoring-plan) агенту-исполнителю, а также при
  возобновлении работы над старым скилом. Проверяет актуальность артефактов
  относительно текущего состояния решения и статус шагов refactoring-plan.
  READ-ONLY: не меняет ни артефакты, ни исходники."
---

### Цель
За один проход дать ответ: **можно ли доверять `.ai/*.md` артефактам прямо
сейчас**, или что-то устарело и какой именно шаг пайплайна надо перезапустить
(`slnx-solution-scanner`, `codebase-architecture-mapper`,
`refactoring-plan-generator`). Результат — `.ai/scan-report.md` (≤ 60 строк).

### Предусловие
- Существуют `.ai/solution-map.md` и хотя бы один из
  `.ai/architecture-map.md` / `.ai/refactoring-plan.md`.
- MCP `Roslyn MCP` доступен для семантических проверок (см.
  `mcp-workflow-tool-routing-dotnet-avalonia`).
- Репозиторий под git (см. `git-safe-refactoring-workflow`).

### Требуемые метаданные в артефактах (frontmatter)
Каждый `.ai/*.md` артефакт ОБЯЗАН содержать во фронтматтере:

```yaml
---
generated_at: 2026-01-15T10:30:00Z
generated_from_commit: <40-char git SHA>
slnx_sha256: <sha256 hex от корневого .slnx>
---
```

- **`generated_from_commit`** — `git rev-parse HEAD` на момент генерации
  артефакта (`slnx-solution-scanner`, `codebase-architecture-mapper`,
  `refactoring-plan-generator` обязаны его писать).
- **`slnx_sha256`** — `sha256sum` корневого `.slnx` на момент генерации
  (кросс-платформенно: `sha256sum` на Linux/Astra, `shasum -a 256` на macOS,
  `certutil -hashfile <file> SHA256` на Windows).
- Если метаданных нет → статус `Missing-Metadata` (см. ниже). Не падать,
  выполнить семантические проверки и пометить артефакт как «требует
  регенерации с метаданными».

### Правила (Rules)

#### 1. Лестница эскалации (строго по порядку, останавливаться на первом
успехе)

| Уровень | Проверка | Если True → |
|---|---|---|
| L0 | `git status --porcelain -- ':(glob)**/*.slnx' ':(glob)**/*.sln' ':(glob)**/*.csproj' ':(glob)**/Directory.Build.props' ':(glob)**/Directory.Build.targets' ':(glob)**/Directory.Packages.props' ':(glob)**/global.json' ':(glob)**/.editorconfig'` пусто **И** `git rev-parse HEAD` == `generated_from_commit` во всех артефактах | `Fresh (git)` — выход |
| L1 | `git diff --name-only <generated_from_commit>..HEAD -- $(тот же набор путей)` пусто **И** рабочее дерево по этим путям чисто | `Fresh (git+filter)` — выход |
| L2 | `sha256(.slnx)` == `slnx_sha256` в артефактах (проектный состав .slnx не менялся) | Запустить **точечную проверку только изменённых `.csproj`** (см. п. 3) |
| L3 | Во всех остальных случаях | Полная семантическая проверка (см. п. 3–5) |

**Запрещено** начинать с L3 — это дорого. **Запрещено** останавливаться на
L0/L1 при грязном рабочем дереве по релевантным путям (mid-refactor).

#### 2. Cross-artifact consistency (проверяется всегда, даже на L0/L1)
- Каждый проект из `architecture-map` присутствует в `solution-map`.
- Каждый символ из `refactoring-plan` присутствует в `architecture-map`.
- TFM проекта в `architecture-map` == TFM в `solution-map`.
- Если существует `.ai/web-chat-brief.md`:
  - `slnx_sha256` и `generated_from_commit` в `web-chat-brief.md` совпадают
    с `solution-map.md`.
  - Размер `.ai/web-chat-brief.md` не превышает 25 КБ (иначе → статус
    `Drift` с рекомендацией пересобрать бриф).
- Нарушение любого из правил → `Broken (cross-artifact)` с указанием
  артефактов.

#### 3. Семантические проверки (Roslyn MCP)

**solution-map:**
- Список проектов в `.slnx` == таблица «Сводная таблица» (порядок не важен).
- Для каждого проекта: `TFM`, `OutputType`, `UseWPF`/`UseAvalonia` — совпадают.
- Каждый `ProjectReference` существует на диске (включая
  `$(ReposRoot)…` — путь резолвится, см.
  `multi-repo-projectreferences-solution-links`).
- Поле `CPM` совпадает с фактическим наличием `Directory.Packages.props`.
- Точки входа для `Exe|WinExe` существуют (см. `slnx-solution-scanner`).

**architecture-map:**
- Каждый `View↔ViewModel`-пары существует (обе стороны).
- Каждый DI-символ (`ISpeedMonitor`, `IUserRepository`…) — `Roslyn MCP:
  Find References` возвращает ≥ 1.
- Каждое нарушение (строка «Skill / File:Symbol / Нарушение») — существует
  файл **и** символ.
  - Если файл есть, символа нет → **`Resolved`** (violation починили,
    plan должен быть обновлён — это `Info`, не ошибка).
  - Если файла нет → `Broken` (файл переименован/удалён).

**refactoring-plan:**
- Для каждого шага (S1..SN) читается поле `Status` (`Pending|InProgress|Done`).
  - `Status` отсутствует в старом плане → считать `Pending`.
- Ожидание файлов по `Status`:

  | Пометка файла | `Pending` | `InProgress` | `Done` |
  |---|---|---|---|
  | `NEW <path>` | файла **не должно** быть | файл должен быть **или** отсутствовать | файл должен быть |
  | `MODIFY <path>` | существует | существует | существует |
  | `DELETE <path>` | существует | существует **или** отсутствует | отсутствует |

  Нарушение → `Broken (step-file)`.
- Для каждого символа из `Symbols:` шага — `Roslyn MCP: Find References`:
  - `Pending` → символ существует (иначе `Broken`).
  - `Done` → символа может не быть (удалён по плану), но если есть —
    проверить, что упоминается в `architecture-map` (иначе `Info:
    architecture-map out of date`).

#### 4. Разрешение конфликтов «пользователь правил вручную»
- Если фронтматтер `generated_from_commit` содержит SHA, которого нет в
  истории (`git cat-file -e <sha>^{commit}` → false) → `Broken
  (history-rewritten)` — требуется полный ре-скан, ручная правка артефактов
  без метаданных не валидируется.
- Если артефакт правился вручную после `generated_at` (`git log -1 --format=%H
  -- .ai/<file>` != `generated_from_commit` для этого файла) → пометить
  `Hand-Edited` в отчёте (Info). Ручные правки допустимы в
  `architecture-map` (добавление бизнес-контекста) и в `refactoring-plan`
  (смена `Status`), но **не в `solution-map`** (только регенерация).

#### 5. Ограничения
- **READ-ONLY.** Запрещено модифицировать `.ai/*.md` и исходники. Если нужна
  регенерация — вернуть рекомендацию, не делать.
- **Запрещён `grep`** по `.cs` — только `Roslyn MCP` (см.
  `mcp-workflow-tool-routing-dotnet-avalonia`).
- **Запрещено** открывать `.cs` файлы длиной > 300 строк целиком.
- **Запрещено** запускать `dotnet build` / `dotnet test` в этом скилле —
  проверка статическая. Сборка — задача следующего шага (см.
  `git-safe-refactoring-workflow`).
- **Один проход = один отчёт.** Если статус `Drift`/`Broken` — **не
  регенерировать автоматически**, отдать пользователю отчёт и дождаться
  решения.
- **Small-model safe:** Каждая проверка — конкретная команда/вызов MCP.
  Запрещены «проверь, что всё ок» без явного критерия.

#### 6. Статусы (закрытый enum)
- `Fresh` — можно передавать артефакты агенту, L0/L1.
- `Fresh-Partial` — L2, `.slnx` не менялся, но изменились отдельные
  `.csproj` (перечень — в отчёте). Допустимо передавать с оговоркой.
- `Drift` — решение изменилось так, что артефакты формально валидны, но
  содержание устарело. Рекомендуется перезапуск соответствующего шага.
- `Resolved` — нарушения из `architecture-map` устранены (info). Требуется
  обновление `architecture-map` и `Status` в `refactoring-plan`.
- `Broken` — артефакт содержит ссылки на несуществующие файлы/символы.
  **Блокирует** работу агента до регенерации.
- `Missing-Metadata` — нет фронтматтера. Рекомендуется регенерация.
- `Hand-Edited` — info, не блокирует.

Приоритет в отчёте: `Broken` > `Drift` > `Resolved` > `Hand-Edited` >
`Missing-Metadata` > `Fresh-Partial` > `Fresh`.

### Эталонный код

**Шаблон отчёта `.ai/scan-report.md`:**

````markdown
# Scan Report — <SolutionName>

**Generated at:** 2026-01-15T12:00:00Z
**HEAD:** a1b2c3d…
**Working tree:** clean по релевантным путям
**Escalation level reached:** L2

## Артефакты

| Артефакт | Статус | Причина | Действие |
|---|---|---|---|
| `.ai/solution-map.md` | Fresh-Partial | изменён `MyApp.UI.csproj` (TFM не тронут) | отметить регенерацию UI-секции |
| `.ai/architecture-map.md` | Resolved | нарушение `DataService.FetchAsync` больше не воспроизводится | обновить `architecture-map` (Info), отметить S5 в plan как Done |
| `.ai/refactoring-plan.md` | Drift | S1 `Status: Pending`, но `ISpeedMonitor.cs` уже существует | обновить `Status` на `Done` вручную или регенерировать план |

## Найденные drift-события

### solution-map (L2)
- `MyApp.UI/MyApp.UI.csproj` — изменился, TFM/OutputType/PackageReference
  совпадают с артефактом. Требуется перегенерировать только секцию MyApp.UI.

### architecture-map
- `DataService.FetchAsync` — `Roslyn MCP: Find References` → 0
  результатов → **Resolved**.

### refactoring-plan
- S1 `Extract ISpeedMonitor` — `ISpeedMonitor.cs` уже существует в
  `src/MyApp.Core/ISpeedMonitor.cs`, а `MainViewModel.StartMonitoringAsync`
  отсутствует → шаг выполнен, `Status` не обновлён.

## Рекомендуемый порядок действий
1. Обновить `architecture-map` (Info) — отметить `DataService.FetchAsync` как
   resolved.
2. Обновить `refactoring-plan`: S1 `Status: Done`.
3. Перегенерировать `solution-map` (только секция MyApp.UI).
4. После — статус `Fresh`, можно передавать промты S2 агенту.

## Блокирующие проблемы
— нет.
````

**Минимальный пример команд проверки:**

```bash
# L0: рабочее дерево по релевантным путям
# ВАЖНО: `**` в git-pathspec работает только с префиксом :(glob).
# Без него `**/*.csproj` эквивалентен `*/*.csproj` (один уровень вложенности)
# и НЕ матчит ни корневые `.csproj`, ни `src/A/B/B.csproj`.
git status --porcelain -- \
  ':(glob)**/*.slnx' ':(glob)**/*.sln' \
  ':(glob)**/*.csproj' \
  ':(glob)**/Directory.Build.props' \
  ':(glob)**/Directory.Build.targets' \
  ':(glob)**/Directory.Packages.props' \
  ':(glob)**/global.json' \
  ':(glob)**/.editorconfig'

# L1: изменения между коммитами (те же pathspec, что в L0)
git diff --name-only <generated_from_commit>..HEAD -- \
  ':(glob)**/*.slnx' ':(glob)**/*.sln' \
  ':(glob)**/*.csproj' \
  ':(glob)**/Directory.Build.props' \
  ':(glob)**/Directory.Build.targets' \
  ':(glob)**/Directory.Packages.props' \
  ':(glob)**/global.json' \
  ':(glob)**/.editorconfig'

# L2: хэш .slnx / .sln (кросс-платформенно)
# Linux/Astra:
sha256sum MyApp.slnx
# macOS:
shasum -a 256 MyApp.slnx
# Windows (cmd):
certutil -hashfile MyApp.slnx SHA256
```

Если `.slnx` отсутствует и используется `.sln` — в командах L2 подставить
имя `.sln`-файла.
