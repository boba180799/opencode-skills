
==================== ./agent-prompt-authoring/SKILL.md ====================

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
- **XamlMcp:** не требуется (XAML не меняется).
````

==================== ./ai-friendly-code-design/SKILL.md ====================

## name: ai-friendly-code-design
display-name: "AI-Friendly Code Design (.NET / Avalonia)"
description: "Применять ВСЕГДА при написании, генерации и рефакторинге C# кода. Гарантирует детерминированный, самодокументируемый и модульный код, который легко анализируется LLM в веб-чате и безопасно редактируется локальной моделью (Qwen4-35B + DFlash2) без переполнения KV-кэша."

### Правила (Rules)

- **Жёсткий лимит размера файла (≤ 250 строк):** 250 строк — целевой лимит для `.cs` файла в `src` (включая `using` и XML-комментарии); это позволяет локальной модели читать файл целиком за один `read` и ускоряет speculative decoding (DFlash2). Превышение до 450 строк допустимо только если тип целостен и его дробление ухудшит читаемость (см. `csharp-architecture-solid`). Крупные классы делить на `partial` по фичам (`ClassName.Feature.cs`) или выносить ответственность в отдельные сервисы.
- **Строгая атомарность (1 публичный тип = 1 файл):** Запрещено объявлять несколько `class`, `interface`, `record`, `struct` или `enum` в одном файле. Имя файла строго совпадает с именем типа.
- **Явная типизация (No Ambiguous `var`):**
  - Использовать `var` **только** когда тип буквально указан в правой части выражения (`var items = new List<Order>();`, `var host = (IMainHost)sender;`).
  - Для результатов вызовов методов, LINQ и `await` всегда указывать **явный тип** (`User? user = await _repo.GetByIdAsync(id, ct);`). Это исключает лишние вызовы Roslyn MCP при чтении кода и диффов.
- **Контрактная XML-документация (`<summary>`):** Каждый `public` интерфейс, `record` DTO и публичный метод сервиса обязаны иметь лаконичный `<summary>` (1–2 предложения) с указанием **инвариантов, единиц измерения, поведения при null и возможных исключений**. Запрещено писать комментарии, пересказывающие имя метода.
- **Запрет неявной «магии»:**
  - Никакого сканирования сборок для DI (`Scrutor`, reflection) — только явная регистрация `services.AddSingleton<IContract, Implementation>()` в `DependencyInjection.cs` слоя.
  - Никаких кортежей `(string, int, bool)` в сигнатурах `public` методов — только именованные `sealed record` DTO.
  - Никаких `dynamic`, скрытых глобальных синглтонов и строковых ключей там, где возможен `enum` или `nameof(...)`.
- **Детерминированный поток данных (Vertical Slice / Feature-first):** Группировать новые фичи по функциональным папкам (`Features/<FeatureName>/`), располагая рядом контракт, реализацию, DTO и ViewModel. Внутри метода соблюдать линейный поток с ранним возвратом (`Guard Clauses`: `ArgumentNullException.ThrowIfNull`, `ArgumentOutOfRangeException`) вместо глубокой вложенности `if/else` (> 2 уровней).
- **Предсказуемые шаблоны под DFlash2:** Использовать стандартные идиоматичные конструкции из скиллов `modern-csharp-net`, `avalonia-12-mvvm` и `dotnet-testing-aaa` (`[ObservableProperty]`, `[RelayCommand]`, `// Arrange`, `// Act`, `// Assert`), чтобы черновая модель максимально точно предсказывала токены.

### Simplicity Contract (Small-Model Safe)

- **No speculative abstractions:** интерфейс вводится только если есть ≥ 2 реализаций в решении или это граница внешнего I/O (БД, HTTP, ФС, время).
- **No pattern without trigger:** руководствоваться Pattern Decision Matrix из `csharp-architecture-solid`.
- **No CoT in prompts:** не требовать «подумай шаг за шагом» в промтах для локальных моделей — давать закрытую задачу и точные диапазоны строк.

### Эталонный код

```csharp
namespace MyApp.Core.Features.SpeedMonitoring;

/// <summary>
/// Измерение текущей скорости генерации токенов за интервал опроса.
/// </summary>
/// <param name="TokensPerSecond">Скорость в токенах в секунду (всегда >= 0).</param>
/// <param name="MeasuredAtUtc">Метка времени замера в UTC.</param>
public sealed record SpeedSample(double TokensPerSecond, DateTimeOffset MeasuredAtUtc);

// В отдельном файле ISpeedMonitor.cs:
/// <summary>
/// Предоставляет актуальные метрики скорости инференса.
/// </summary>
public interface ISpeedMonitor
{
    /// <summary>
    /// Возвращает текущий замер скорости. Бросает <see cref="OperationCanceledException"/> при отмене токена.
    /// </summary>
    Task<SpeedSample> GetCurrentSpeedAsync(CancellationToken ct);
}
```

==================== ./avalonia-12-mvvm/SKILL.md ====================

---
name: avalonia-12-mvvm
display-name: Avalonia 12 MVVM
description: Применять при работе с Avalonia UI версии 12, XAML и Code-behind.
  Использовать для создания и рефакторинга View и ViewModel.
---

### Правила (Rules):
- **MVVM и Source Generators:** Использовать `CommunityToolkit.Mvvm` (`[ObservableProperty]`, `[RelayCommand]`). Класс ViewModel обязан быть `partial`. Запрещено писать бизнес-логику в code-behind (`.axaml.cs` — только `InitializeComponent()` и чисто UI-взаимодействие при необходимости).
- **Compiled Bindings:** Всегда указывать `x:DataType` на корневом элементе View и **обязательно внутри каждого `DataTemplate` / `ItemTemplate`**.
- **Стили:** Использовать `ControlTheme` и `Style Selectors` вместо дублирования inline-свойств. `DynamicResource` для тем, `StaticResource` для констант.
- **Breaking changes Avalonia 12:**
  - `ShowDialog` требует owner: `await dialog.ShowDialog<DialogResult>(parentWindow)`.
  - `DataTrigger` удален -> использовать привязку к классам:
    `Classes.status="{Binding IsActive}"` + `Style Selector="... .status"`.
    `:pseudoclass` (`:pointerover`, `:pressed`, `:disabled`) — замена `Style.Triggers`, но **не** `DataTrigger` по данным. Альтернатива — `Converter` в биндинге свойства.
  - `TextBox.Watermark` -> `PlaceholderText`.
  - `DisplayMemberPath` -> `ItemTemplate` с явным `x:DataType`.
  - **TargetFramework:** поддерживаются `net8.0` и `net10.0` (`netstandard2.0` и `net48` в UI-проектах Avalonia 12 удалены).
  - **Compiled bindings по умолчанию:** `AvaloniaUseCompiledBindingsByDefault=true` включён из коробки; `{Binding}` компилируется, для динамических привязок использовать явный `{ReflectionBinding}`.
  - **Удалённые/заменённые API:** `IBinding` → `BindingBase`; `IDataObject` (Drag&Drop / Clipboard) → `IAsyncDataTransfer`; `TitleBar` / `CaptionButtons` → `WindowDrawnDecorations`; пакет `Avalonia.Diagnostics` → `AvaloniaUI.DiagnosticsSupport`.
- **Структура папок MVVM (1 тип = 1 файл):** View располагаются в `Views/`, ViewModel — в `ViewModels/`, модели и DTO — в `Models/`. Не смешивай несколько DTO или ViewModel в одном `.cs` файле.
- **Перенос DTO и XAML `xmlns`:** При выносе модели/DTO в `Models/` со сменой `namespace` обязательно обновляй директивы `xmlns` в `.axaml` и `using` в code-behind/тестах.
- **Экономия контекста при правке XAML:** В `.axaml` правь только изменяемые блоки (`edit`), не перезаписывай и не переформатируй весь файл. Если `Roslyn MCP` после добавления `[ObservableProperty]`/`[RelayCommand]` не видит сгенерированное свойство/команду — проверь через `dotnet build --no-restore -v quiet`.

### Эталонный код:
```csharp
// ViewModel
public partial class MainViewModel : ObservableObject
{
    [ObservableProperty] private string _userName = "Guest";
    [RelayCommand] private async Task SaveAsync() { /* ... */ }
}
```

```xml
<!-- XAML -->
<Window xmlns:vm="using:MyApp.ViewModels" x:DataType="vm:MainViewModel">
    <TextBox Text="{Binding UserName}" PlaceholderText="Enter name" />
    <Button Command="{Binding SaveCommand}" Content="Save" />
</Window>
```

==================== ./codebase-architecture-mapper/SKILL.md ====================

---
name: codebase-architecture-mapper
display-name: "Codebase Architecture Mapper"
description: Применять после slnx-solution-scanner, когда нужен глубокий анализ
  архитектуры и поиск нарушений существующих правил (SOLID, MVVM, async-safety,
  legacy-net). Результат — Architecture Map для планирования рефакторинга.
---

### Предусловие
- Существует `.ai/solution-map.md` (иначе сначала выполнить
  `slnx-solution-scanner`).
- MCP `Roslyn MCP` доступен (см. `mcp-workflow-tool-routing-dotnet-avalonia`).

### Правила (Rules)
- **Метаданные артефакта (обязательно):** Итоговый
  `.ai/architecture-map.md` ОБЯЗАН начинаться с YAML-фронтматтера:

  ```yaml
  ---
  generated_at: <ISO-8601 UTC>
  generated_from_commit: <40-char git SHA>
  slnx_sha256: <скопировать из .ai/solution-map.md без изменений>
  ---
  ```

  `slnx_sha256` НЕ пересчитывается заново — копируется из
  `solution-map.md`, чтобы гарантировать, что оба артефакта относятся к
  одному состоянию решения. Если `solution-map.md` не содержит
  фронтматтер (старая версия) — прервать выполнение и потребовать
  перезапустить `slnx-solution-scanner`.
- **Только Roslyn MCP для семантики.** Никаких `grep` по `services.Add`,
  `new HttpClient`, `.Result`. Всё через symbol/reference-запросы.
- **DI-граф:** Найти точку `ConfigureServices`/`ServiceCollection` в entry
  points. Пройти по `AddSingleton/AddScoped/AddTransient` рекурсивно до
  конечных типов. Зафиксировать lifetimes.
- **MVVM-пары:** Найти `DataTemplate`/`ViewLocator`-пары View↔ViewModel. Если
  ViewLocator отсутствует — использовать naming convention (`*View` ↔
  `*ViewModel`).
- **Проверка нарушений (обязательный чек-лист, по одному проходу на скилл):**

  | Skill | Что искать | Инструмент |
  |---|---|---|
  | `csharp-legacy-net-framework` | `#nullable enable`, `record`, `using var`, `switch expr` в net48/netstandard2.0 | Roslyn MCP: reference на NRT-аннотации, `LangVersion` из props |
  | `avalonia-12-mvvm` | `x:Name` используется в `.cs`; отсутствует `x:DataType`; `TextBox.Watermark` вместо `PlaceholderText` | Roslyn MCP (C#) + текстовый поиск по `.axaml` только для `x:Name`/`x:DataType` (Roslyn не парсит XAML) |
  | `wpf-mvvm` | `x:Name` в code-behind; отсутствует `INotifyPropertyChanged`; обращение к UI из фонового потока без `Dispatcher.InvokeAsync` | Roslyn MCP: Find References на поля с `x:Name` |
  | `desktop-async-memory-safety` | `.Result`/`.Wait()`/`.GetAwaiter().GetResult()`; `new HttpClient()`; `async void` (кроме event handlers); неотписанные `+=` на долгоживущих объектах | Roslyn MCP: Find References на `HttpClient` ctors, `.Result` (member access) |
  | `csharp-architecture-solid` | `new` для сервисов с интерфейсами; Service Locator (`GetService<T>()` в конструкторе); статические синглтоны; файлы в src с > 1 верхнеуровневым типом или > 450 строк кода | Roslyn MCP: object creation → IsInterface; подсчёт top-level declarations и строк на файл |
  | `dotnet-testing-aaa` | Тесты без `// Arrange`/`// Act`/`// Assert`; тесты на ViewModel без моков | Roslyn MCP: обход методов с `[Fact]` |
  | `csharp-legacy-net-framework` + `dotnet-testing-aaa` | `TimeProvider` в net48/netstandard2.0 (не скомпилируется) | Roslyn MCP: reference на `System.TimeProvider` |

- **Ограничение:** По каждому нарушению — не более 10 примеров в артефакте
  (первый + самое критичное место). Полный список — по запросу.
- **Приоритизация:** High — блокирует сборку/тесты или ломает legacy TFM;
  Med — нарушает SOLID/MVVM; Low — стиль.
- **Обязательно фиксировать Impact** — сколько файлов затронет исправление
  (через `Find References`), чтобы план был реалистичным.

### Эталонный код (шаблон `.ai/architecture-map.md`)
````markdown
---
generated_at: 2026-01-15T10:35:00Z
generated_from_commit: a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0
slnx_sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
---
# Architecture Map — <SolutionName>

## Слои
- **Domain (MyApp.Core):** netstandard2.0, без внешних зависимостей (кроме Logging)
- **Application (MyApp.Services):** net8.0, регистрируется в DI, зависит от Domain
- **UI (MyApp.UI):** Avalonia 12, MVVM через CommunityToolkit.Mvvm
- **Tests (MyApp.Tests):** xUnit + NSubstitute, Avalonia.Headless.XUnit

## DI Container
- **Entry:** `Program.cs:Main` → `App.axaml.cs:OnFrameworkInitializationCompleted`
- **Registration:** `App.axaml.cs` → `BuildServiceProvider()`
- **Singletons:** `IUserRepository`, `IHttpClientFactory`, `ISpeedMonitor` (уже есть)
- **Scoped:** —
- **Transient:** `UserService`
- **Cross-cutting:** `ILogger<T>`, `IHttpClientFactory`, `TimeProvider` (только в net8.0 — ок)

## MVVM структура
| View | ViewModel | x:DataType | code-behind |
|---|---|---|---|
| MainWindow.axaml | MainViewModel | ✅ | только InitializeComponent |
| SettingsDialog.axaml | SettingsViewModel | ❌ отсутствует | бизнес-логика в `OnOkClick` |

## Найденные нарушения
| Skill | Файл:Символ | Нарушение | Impact | Приоритет |
|---|---|---|---|---|
| avalonia-12-mvvm | SettingsDialog.axaml.cs:OnOkClick | логика сохранения в code-behind | 2 файла | High |
| avalonia-12-mvvm | SettingsDialog.axaml (root) | нет `x:DataType` | 1 файл | Med |
| desktop-async-memory-safety | Services/DataService.cs:FetchAsync | `.Result` в await-цепочке | 1 файл, 3 вызова | High |
| desktop-async-memory-safety | Services/DataService.cs:ctor | `new HttpClient()` | 1 файл | High |
| csharp-architecture-solid | ViewModels/MainViewModel.cs:ctor | `new UserService()` вместо DI | 2 файла | High |
| dotnet-testing-aaa | Tests/UserServiceTests.cs:Test1 | нет блоков AAA | 12 тестов | Low |

## Приоритетный список точек для рефакторинга
1. **[High]** Вынести `DataService.FetchAsync` на `IHttpClientFactory`
   (impact: 1 файл + 3 вызова).
2. **[High]** Разделить `MainViewModel`: вынести speed-monitoring в
   `ISpeedMonitor` (impact: 2 файла, из них 1 новый).
3. **[Med]** Перенести логику `SettingsDialog` в `SettingsViewModel`
   (impact: 2 файла).
4. **[Low]** Привести тесты `UserServiceTests` к AAA (impact: 1 файл).
````

### Выход
Артефакт ОБЯЗАН содержать фронтматтер с `slnx_sha256`, идентичным
`solution-map.md` (см. раздел «Правила — Метаданные артефакта»).

==================== ./component-diagram-generator/SKILL.md ====================

---
name: component-diagram-generator
display-name: "Component Diagram Generator (PlantUML)"
description: "Применять при создании или обновлении архитектурной диаграммы компонентов (docs/component-diagram.puml и .png). Строит чистую, читаемую пользователем схему слоёв, процессов и потоков данных без перегрузки тестами, DTO и мелкими утилитами."
---

### Предусловие
- Существуют актуальные `.ai/solution-map.md` и `.ai/architecture-map.md` (проверены через `slnx-scan-report-validator`).
- Для рендера изображения в системе установлена утилита `plantuml` (`which plantuml`).

### Правила (Rules)

#### 1. Защита от перегрузки (Clean & User-Readable)
- **Только продакшен-архитектура:** Категорически запрещено включать на диаграмму тестовые проекты (`*.Tests`), тестовые фейки/стабы, миграции, папки `.ai/`, `bin/`/`obj/` и вспомогательные утилиты.
- **Бюджет узлов (≤ 12–14 компонентов):** Группировать классы по логическим подсистемам (2–3 ключевых класса на блок), а не рисовать по прямоугольнику на каждый `.cs` файл.
- **Лаконичность внутри блока:** Внутри компонента — заголовок, краткий подзаголовок-роль (1 строка) и **не более 3–4 коротких буллетов** (до 65–75 символов на строку), описывающих *ответственность* и *потоки данных*, а не список всех методов или параметров.
- **Чистые связи (≤ 18–20 стрелок):** Показывать только архитектурно значимые потоки управления, IPC, внешние интеграции и ключевые инверсии зависимостей (DIP). Не дублировать очевидные транзитивные ссылки и не рисовать отдельные стрелки к каждому `ILogger`/`IOptions`.
- **Обязательная легенда:** Внизу справа (`legend right`) кратко расшифровать типы стрелок (прямой вызов/ссылка, IPC/внешний I/O, DIP) и цветовую кодировку слоёв.
- **Запрет на AI-артефакты:** Никаких упоминаний AI-агентов, промтов, `Roslyn MCP` и папки `.ai/` на диаграмме.

#### 2. Оформление и кросс-платформенный рендер PlantUML
- **Имя заголовка = имя файла:** В первой строке писать `@startuml component-diagram` (совпадает с именем `docs/component-diagram.puml`), чтобы `plantuml` всегда генерировал `component-diagram.png` без ручного переименования.
- **Стиль и читаемость:**
  - `!theme plain`, `top to bottom direction`, `skinparam linetype ortho`, `skinparam shadowing false`, `skinparam roundcorner 6`, `skinparam packageStyle rectangle`.
  - Шрифт: `skinparam defaultFontName SansSerif` (гарантированно есть на macOS, Windows и Astra Linux, в отличие от `Segoe UI`).
  - Разводить параллельные блоки нижнего яруса через `PkgA -[hidden]right- PkgB`, чтобы диаграмма не вытягивалась в узкую «колбасу».
- **Команда рендера (строго без `-o` с относительным путём):**
  - Запускать с увеличенным лимитом размера, чтобы схема не обрезалась:
    ```bash
    PLANTUML_LIMIT_SIZE=8192 plantuml -tpng docs/component-diagram.puml
    ```
  - Без флага `-o` `plantuml` кладёт `docs/component-diagram.png` строго рядом с `.puml` (флаг `-o docs` создаёт вложенную папку `docs/docs/`).
  - После генерации проверить, что `docs/component-diagram.png` существует и его `mtime` обновился.

### Эталонный код (`docs/component-diagram.puml`)
````plantuml
@startuml component-diagram
!theme plain
top to bottom direction
skinparam linetype ortho
skinparam shadowing false
skinparam roundcorner 6
skinparam nodesep 35
skinparam ranksep 45
skinparam defaultFontName SansSerif
skinparam packageStyle rectangle

title Архитектура <ProjectName> (Слои, процессы и потоки данных)\n<size:11><i><Краткий стек: .NET 10 · Avalonia 12 · IPC></i></size>

package "Точки входа" as EntryPkg #EFF6FF {
  component CliApp [
    <b>Project.Cli</b>
    <size:10><i>Exe · Generic Host</i></size>
    ----
    <size:10>• Разбор аргументов и запуск конвейера</size>
    <size:10>• Коды возврата: 0 / 1 / 2</size>
  ]

  component UiApp [
    <b>Project.Ui</b>
    <size:10><i>WinExe · Avalonia 12 · MVVM</i></size>
    ----
    <size:10>• MainWindow / MainWindowViewModel</size>
    <size:10>• Управление жизненным циклом запуска</size>
  ]
}

package "Оркестрация: Project.Engine [ Library ]" as EnginePkg #FDF6EC {
  component EngineOrch [
    <b>ConversionEngine</b>
    <size:10><i>Координатор конвейера</i></size>
    ----
    <size:10>• Фазы: Load → Process → Publish</size>
    <size:10>• Повторы при транзиентных сбоях</size>
  ]
}

package "Домен: Project.Core [ Library ]" as CorePkg #ECFDF5 {
  component CoreDomain [
    <b>Генераторы и валидатор</b>
    <size:10><i>Чистая бизнес-логика без I/O</i></size>
    ----
    <size:10>• Формирование выходных артефактов</size>
    <size:10>• Порты: IDataSource, IGeometryExtractor</size>
  ]
}

cloud ExternalSystems #F3F4F6 [
  <b>Внешние системы</b>
  ----
  <size:10>• СУБД / Внешний сервис</size>
]

artifact OutputPackage #F3F4F6 [
  <b>Выходной пакет</b>
  ----
  <size:10>• Итоговые файлы результата</size>
]

ExternalSystems -[hidden]right- OutputPackage

CliApp --> EngineOrch : ExecuteAsync
UiApp --> EngineOrch : ExecuteAsync
EngineOrch --> CoreDomain : маппинг и валидация
EngineOrch .down.> ExternalSystems : I/O запросы
CoreDomain --> OutputPackage : атомарная запись

legend right
  <b>Условные обозначения</b>
  ----
  ──▶  Прямая зависимость / вызов в процессе
  ╌╌▶  Межпроцессный IPC или внешний поток I/O
  ╌╌▷  DIP: реализация порта Core внешним слоем
  ----
  <back:#EFF6FF>   </back> Точки входа (CLI и Desktop UI)
  <back:#FDF6EC>   </back> Оркестрация (Engine)
  <back:#ECFDF5>   </back> Чистое ядро (Core)
endlegend

@enduml
````

==================== ./cross-platform-portability-windows-macos-astra-linux/SKILL.md ====================

---
name: cross-platform-portability-windows-macos-astra-linux
display-name: "Cross-Platform Portability (Windows, macOS, Astra Linux)"
description: Применять при создании и изменении кода, .csproj, ресурсов, шрифтов
  и системных вызовов для обеспечения компиляции на Windows/macOS и работы без
  доработок на Windows, macOS и Astra Linux.
---

### Целевая матрица:
- **Сборка и разработка:** Windows и macOS (из коробки после `git clone` в общую папку репозиториев, без ручной предсборки DLL и установки внешних утилит).
- **Рантайм (запуск):** Windows, macOS и Astra Linux (Debian-based Linux).

### Правила (Rules):
- **Пути в MSBuild (`Directory.Build.props` / `.csproj`):** Использовать ТОЛЬКО прямые слеши `/` и функцию нормализации MSBuild: `<ReposRoot Condition="'$(ReposRoot)' == ''">$([MSBuild]::NormalizeDirectory('$(MSBuildThisFileDirectory)', '..'))</ReposRoot>`. В `<ProjectReference>` писать `$(ReposRoot)RepoName/src/Project/Project.csproj`. Запрещены обратные слеши `\` и жесткие локальные пути (`/Users/...`, `C:\...`).
- **Строгий Case-Sensitivity (критично для Astra Linux):** Файловая система Linux чувствительна к регистру. Имена всех файлов на диске (`.axaml`, `.cs`, `.png`, `.ttf`), ссылки в `.csproj` и URI ресурсов (`avares://...`) должны совпадать по регистру символ в символ.
- **Шрифты и UI для Astra Linux:** Не полагаться на системные шрифты Windows (`Segoe UI`) или macOS (`San Francisco`) — в Astra Linux их нет, что приведет к поломке верстки или падению рендера. Всегда встраивать нужные шрифты (например, Inter / JetBrains Mono / PT Astra Sans) как `AvaloniaResource` или использовать стандартные шрифты Avalonia (`DefaultFontFamily`).
- **Системные директории и права в Linux:** Для хранения настроек, кэша и логов использовать только `Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData)` или `LocalApplicationData` (на Linux корректно резолвится в `~/.config` / `~/.local/share`). Запрещено писать рядом с исполняемым файлом (`AppContext.BaseDirectory`), так как в Linux директория установки может быть доступна только на чтение.
- **Изоляция платформенного API без поломок компиляции:** Все проекты кросс-платформенного приложения должны компилироваться на обеих машинах разработчика (Windows и macOS). Платформенную логику (Windows, macOS, Linux) разделять в рантайме через `OperatingSystem.IsWindows()`, `OperatingSystem.IsMacOS()`, `OperatingSystem.IsLinux()` за общими интерфейсами в DI. Не использовать Windows-only API (реестр, `System.Drawing.Common`, `net48` библиотеки) в кросс-платформенных проектах.
- **Платформенное API (.NET 5+):** `OperatingSystem.IsWindows()` / `IsMacOS()` / `IsLinux()` доступны только в .NET 5+. Для netstandard2.0 использовать `RuntimeInformation.IsOSPlatform(OSPlatform.Windows)` из `System.Runtime.InteropServices`.
- **Автономность сборки (Zero-Setup):** После клонирования нужных репозиториев в одну родительскую папку любая команда `dotnet build` или `dotnet test` должна сама подтягивать все зависимости через `ProjectReference` и копировать нужные нативные библиотеки/ассеты в выходную папку (`bin/`) без предварительных скриптов.

### Эталонный код:
```xml
<!-- Directory.Build.props — единый для Windows и macOS -->
<Project>
  <PropertyGroup>
    <ReposRoot Condition="'$(ReposRoot)' == ''">$([MSBuild]::NormalizeDirectory('$(MSBuildThisFileDirectory)', '..'))</ReposRoot>
  </PropertyGroup>
</Project>
// Кросс-платформенная регистрация сервисов (Windows / macOS / Astra Linux)
public static class PlatformServiceExtensions
{
    public static IServiceCollection AddPlatformServices(this IServiceCollection services)
    {
        if (OperatingSystem.IsWindows())
            services.AddSingleton<ISystemHost, WindowsSystemHost>();
        else if (OperatingSystem.IsMacOS())
            services.AddSingleton<ISystemHost, MacOsSystemHost>();
        else if (OperatingSystem.IsLinux())
            services.AddSingleton<ISystemHost, LinuxSystemHost>(); // Для Astra Linux
        else
            throw new PlatformNotSupportedException();

        return services;
    }
}
```

==================== ./csharp-architecture-solid/SKILL.md ====================

---
name: csharp-architecture-solid
display-name: C# Architecture & SOLID
description: Применять при проектировании новых классов, сервисов, слоев
  приложения или рефакторинге. Использовать для проверки соблюдения SOLID, DI и
  изоляции логики от UI.
---

### Правила (Rules):
- **SRP (Single Responsibility):** Класс должен иметь только одну причину для изменения. UI-компоненты не должны содержать бизнес-логику. Сервисы бизнес-логики не должны знать о UI-фреймворках.
- **DI (Dependency Injection):** Запрещено использовать Service Locator. Запрещено инстанцировать зависимости через `new` внутри классов (кроме value-объектов и DTO). Все зависимости передаются через конструктор (Primary или явный).
- **Интерфейсы:** Любое внешнее взаимодействие (БД, файловая система, сеть, UI-сервисы) должно быть абстрагировано через интерфейс.
- **Тестируемость:** Внедряйте `TimeProvider` (только .NET 8+) или абстракцию `IClock` / `ISystemClock` для legacy-фреймворков. Изолируйте файловые операции (`System.IO.Abstractions` или свои обертки).
- **Гранулярность файлов (1 тип = 1 файл):** В `src` каждый `.cs` файл должен содержать строго один верхнеуровневый тип (`class`, `interface`, `record`, `struct` или `enum`). Мелкие `private`/`internal` вложенные типы (< 50 строк), нужные только родителю, допускается оставлять внутри.
- **Лимит размера файла (≤ 400–450 строк):** 250 строк — рекомендуемый целевой лимит для AI-friendly кода (согласовано с `ai-friendly-code-design`); 400–450 строк — жёсткий предел, после которого файл обязательно дробится. Не допускай разрастания класса сверх 450 строк. Крупные классы разбивай через `partial` по зонам ответственности (`ClassName.Feature.cs`). Помни: список параметров primary constructor в C# 12+ разрешён только в одном `partial`-объявлении (`CS8863`).
- **Чистота импортов (`IDE0005`):** В проектах с `TreatWarningsAsErrors` лишние `using` ломают сборку — добавляй только фактически используемые пространства имён.

### Pattern Decision Matrix (Small-Model Safe)

**Правило первого порядка:** паттерн вводится только при наличии конкретного триггера в коде. «На будущее» и «для расширяемости» — не триггеры.

| Триггер в коде | Паттерн | Избыточно, когда |
|---|---|---|
| `if/else` или `switch` по типу/строковому ключу ≥ 3 веток с выбором в runtime | **Strategy** | ≤ 2 ветки или compile-time `switch` expression |
| Создание объекта требует ≥ 3 шагов или выбора типа по условию | **Factory Method / Simple Factory** | `new` в одном месте |
| Добавление поведения поверх интерфейса без изменения вызывающего кода (логирование, кэш, retry) | **Decorator** | единственная реализация |
| Операция может завершиться ожидаемым провалом с ветвлением у вызывающего | **Result / Either** (`sealed record`) | исключительные ситуации → `throw` |
| Уведомление ≥ 2 независимых подписчиков об изменении состояния | **Observer** (`event` / `IObservable<T>`) | 1 подписчик |
| Пошаговый алгоритм с фиксированным скелетом и вариативными шагами | **Template Method** | все шаги одинаковы |
| Адаптация несовместимого внешнего API к внутреннему интерфейсу | **Adapter** | API уже совпадает |
| Конечный автомат с переходами, зависящими от текущего состояния | **State** | ≤ 2 линейных состояний → `enum` + `switch` |

#### Anti-Over-Engineering Guards

Перед введением паттерна проверить:
1. Реализаций/веток ≥ 3.
2. Выбор выполняется в runtime (не на этапе компиляции).
3. Если паттерн уже есть в решении — следовать его стилю.
4. Файл после введения паттерна останется в пределах лимита строк.

### Эталонный код:
```csharp
// Бизнес-логика полностью изолирована от UI
public interface IUserRepository
{
    Task<User> GetByIdAsync(Guid id, CancellationToken ct);
}

public class UserService
{
    private readonly IUserRepository _repo;
    
    public UserService(IUserRepository repo) => _repo = repo;

    public async Task<string> GetFormattedNameAsync(Guid id, CancellationToken ct)
    {
        var user = await _repo.GetByIdAsync(id, ct);
        return $"{user.LastName}, {user.FirstName}";
    }
}
```

==================== ./csharp-legacy-net-framework/SKILL.md ====================

---
name: csharp-legacy-net-framework
display-name: C# Legacy & .NET Framework
description: Применять при работе с .NET Framework 4.8, .NET Standard 2.0/2.1
  или при необходимости писать код на C# версии 7.3 и ниже. Использовать, если в
  проекте нет встроенного DI или запрещены современные фичи.
---

### Правила (Rules):
- **Запрещено:** Использовать `Nullable Reference Types` (`?`), `record`, `switch expressions`, `using` declarations, индексы/диапазоны (`^`, `..`), `Primary Constructors`, `TimeProvider`.
- **Асинхронность:** Использовать только `Task`. Запрещено `ValueTask` (без явного NuGet `System.Threading.Tasks.Extensions`) и `async void` (кроме обработчиков событий).
- **Ресурсы:** Использовать блоки `using { ... }`. Запрещены однострочные `using var`.
- **DI и Конфигурация:** Для .NET Standard 2.0+ использовать NuGet `Microsoft.Extensions.DependencyInjection`. Для net48 использовать `ConfigurationManager` (не `IConfiguration`), учитывать binding redirects.
- **Строки и память:** Использовать `StringBuilder` или `string.Format`. Запрещен `string.Create`. `Span<T>` использовать только через NuGet `System.Memory`.

### Эталонный код:
```csharp
// .NET Standard 2.0 / C# 7.3
// Требуется NuGet: Microsoft.Extensions.Logging.Abstractions (для ILogger)
public class FileProcessor : IDisposable
{
    private readonly ILogger _logger; // Microsoft.Extensions.Logging.ILogger

    public FileProcessor(ILogger logger)
    {
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }

    public Task ProcessAsync(string path, CancellationToken ct)
    {
        using (var stream = new FileStream(path, FileMode.Open))
        {
            // Логика
        }
        return Task.CompletedTask;
    }

    public void Dispose()
    {
        // Освобождение ресурсов
    }
}
```

==================== ./csproj-central-package-management/SKILL.md ====================

---
name: csproj-central-package-management
display-name: "Csproj & Central Package Management"
description: Применять при создании или редактировании .csproj,
  Directory.Build.props, Directory.Packages.props и добавлении NuGet-пакетов в
  решениях .NET.
---

### Правила (Rules):
- **Формат проекта:** Использовать ТОЛЬКО современный SDK-style `.csproj`. Категорически запрещено создавать или использовать `packages.config` и старый громоздкий формат `.csproj` (даже для `net48`).
- **Один TargetFramework на проект:** Каждый проект в решении имеет один конкретный `<TargetFramework>` (`net48`, `netstandard2.0`, `net8.0`, `net10.0` и т.д.). Запрещено объединять их в `<TargetFrameworks>` без явного запроса пользователя.
- **Central Package Management (CPM):** Всегда проверять наличие `Directory.Packages.props` в корне решения. Если он есть — добавлять `<PackageVersion Include="..." Version="..." />` в `Directory.Packages.props`, а в `.csproj` указывать ТОЛЬКО `<PackageReference Include="..." />` БЕЗ атрибута `Version`.
- **Совместимость версий:** Строго проверять совместимость версий NuGet-пакетов с `<TargetFramework>` конкретного проекта (например, не ставить пакеты версии 9.x/10.x, требующие .NET 8+, в проекты `net48` без проверки поддержки `netstandard2.0`).
- **Общие настройки:** Выносить общие свойства в `Directory.Build.props`. Для `Nullable` учитывать TFM: для `net48` / `netstandard2.0` — `disable` (см. skill `csharp-legacy-net-framework`), для `net8.0+` — `enable`.
  - В смешанных решениях задавать через условие по `TargetFramework` в корневом `Directory.Build.props`, во вложенных `Directory.Build.props` по подкаталогам или переопределять в `.csproj`:
    ```xml
    <PropertyGroup>
      <Nullable Condition="'$(TargetFramework)' == 'net48' Or '$(TargetFramework)' == 'netstandard2.0'">disable</Nullable>
      <Nullable Condition="'$(Nullable)' == ''">enable</Nullable>
    </PropertyGroup>
    ```

### Эталонный код:
```xml
<!-- Directory.Packages.props -->
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="CommunityToolkit.Mvvm" Version="8.4.0" />
    <PackageVersion Include="xunit" Version="2.9.3" />
  </ItemGroup>
</Project>

<!-- MyApp.ViewModels.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="CommunityToolkit.Mvvm" />
  </ItemGroup>
</Project>
```

==================== ./desktop-async-memory-safety/SKILL.md ====================

---
name: desktop-async-memory-safety
display-name: "Desktop Async & Memory Safety"
description: Применять при написании асинхронного кода, таймеров, фоновых задач,
  сетевых запросов и подписок на события в десктопных приложениях Avalonia и
  WPF.
---

### Правила (Rules):
- **Защита от Deadlock:** Категорически запрещено вызывать `.Result`, `.Wait()` или `.GetAwaiter().GetResult()` в UI-потоке или ViewModel. Использовать только `async/await`.
- **ConfigureAwait:** В библиотечном коде (Core, Services, Infrastructure, `netstandard2.0`, `net48`) всегда использовать `.ConfigureAwait(false)` на каждом `await`. В коде ViewModel (где после `await` идет обновление свойств UI) `ConfigureAwait(false)` НЕ ставить.
- **Отмена и жизненный цикл:** Любая фоновая задача во ViewModel или окне должна принимать `CancellationToken` и корректно отменяться при закрытии окна или вызове `Dispose()`.
- **Ожидание задачи при Dispose (обязательно):** Если класс запускает фоновую
  задачу, `Dispose()`/`DisposeAsync()` ОБЯЗАН дождаться её завершения **до**
  `_cts.Dispose()`. Иначе между `Cancel()` и фактическим завершением задачи
  остаётся окно, в котором `_cts.Dispose()` освободит `CancellationTokenSource`,
  а задача всё ещё будет обращаться к токену → `ObjectDisposedException` вместо
  ожидаемого `OperationCanceledException`. Предпочтительный паттерн —
  `IAsyncDisposable` + `await _task` перед `_cts.Dispose()`.
- **Fire-and-forget:** При запуске задачи «без ожидания» (`_ = MethodAsync(ct)`) сама задача обязана обрабатывать ВСЕ исключения: `catch (OperationCanceledException)` для штатной остановки и общий `catch (Exception)` для логирования или проброса в UI-поток. Иначе любое другое исключение станет unobserved task exception и молча потеряется.
- **Таймеры:** В проектах `.NET 6+` использовать `PeriodicTimer` в цикле `while (await timer.WaitForNextTickAsync(ct))` вместо `System.Timers.Timer`. В `net48` использовать `DispatcherTimer` или `System.Threading.Timer` с обязательной отпиской в `Dispose()`.
- **Сеть и сокеты:** Запрещено создавать `new HttpClient()` внутри методов или сервисов (приводит к исчерпанию сокетов). Всегда внедрять `HttpClient` или `IHttpClientFactory` через DI.
- **Утечки памяти:** Обязательно отписываться (`-=`) от всех событий долгоживущих сервисов и статических объектов при уничтожении View/ViewModel.
- **JSON и Native AOT (.NET 10):** Если проект использует `<PublishAot>true</PublishAot>`, запрещён вызов `JsonSerializer.Serialize`/`Deserialize` без `JsonSerializerContext`. Обязательно объявлять `partial` класс, наследующий `JsonSerializerContext` с атрибутами `[JsonSerializable(typeof(...))]`, и передавать его через `TypeInfoResolver` без предупреждений `IL2026` / `IL3050`.

### Эталонный код:
```csharp
// Безопасный фоновый мониторинг в ViewModel (.NET 8+)
public partial class MonitorViewModel : ObservableObject, IAsyncDisposable
{
    private readonly IMetricsService _metricsService;
    private readonly ILogger? _logger;
    private readonly CancellationTokenSource _cts = new();
    private readonly Task _monitoringTask;

    [ObservableProperty] private double _currentSpeed;

    public MonitorViewModel(IMetricsService metricsService, ILogger? logger = null)
    {
        _metricsService = metricsService;
        _logger = logger;
        _monitoringTask = StartMonitoringAsync(_cts.Token);
    }

    private async Task StartMonitoringAsync(CancellationToken ct)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(1));
        try
        {
            while (await timer.WaitForNextTickAsync(ct))
            {
                CurrentSpeed = await _metricsService.GetSpeedAsync(ct);
            }
        }
        catch (OperationCanceledException)
        {
            // Штатная остановка при закрытии
        }
        catch (Exception ex)
        {
            _logger?.LogError(ex, "Monitoring failed");
        }
    }

    public async ValueTask DisposeAsync()
    {
        _cts.Cancel();
        try
        {
            await _monitoringTask.ConfigureAwait(false);
        }
        catch (OperationCanceledException)
        {
            // Ожидаемо после Cancel()
        }
        _cts.Dispose();
    }
}
```

==================== ./dotnet-testing-aaa/SKILL.md ====================

---
name: dotnet-testing-aaa
display-name: Dotnet Testing AAA
description: Применять при написании unit-тестов, интеграционных тестов или при
  проектировании кода с учетом тестируемости. Обязательно для Avalonia и WPF.
---

### Правила (Rules):
- **Паттерн AAA:** Тест должен состоять строго из трех блоков, разделенных пустыми строками: `// Arrange`, `// Act`, `// Assert`. Один тест = одна проверка (логическая).
- **Нейминг:** `MethodName_StateUnderTest_ExpectedBehavior`.
- **Avalonia:** Использовать `Avalonia.Headless.XUnit` для UI-тестов. Запрещено использовать реальные окна. Для ViewModel-тестов мокировать зависимости ViewModel (`NSubstitute`/`Moq`), а не сам ViewModel.
- **WPF:** Тестировать только ViewModel. UI-тесты WPF сложны в CI, поэтому вся логика должна быть вынесена из code-behind во ViewModel.
- **Моки:** Использовать `NSubstitute` или `Moq`. Изолировать файловую систему и время.
  - Для .NET 8+ — `TimeProvider`.
  - Для net48 / netstandard2.0 — `ISystemClock` (Microsoft.Extensions) или собственный интерфейс `IClock`.

### Эталонный код:
```csharp
[Fact]
public async Task CalculateTotal_EmptyCart_ReturnsZero()
{
    // Arrange
    var cart = new ShoppingCart();
    
    // Act
    var result = await cart.CalculateTotalAsync();
    
    // Assert
    Assert.Equal(0m, result);
}
```

==================== ./git-safe-refactoring-workflow/SKILL.md ====================

---
name: git-safe-refactoring-workflow
display-name: "Git & Safe Refactoring Workflow"
description: Применять при рефакторинге архитектуры, изменении нескольких
  файлов, работе с git и подготовке коммитов.
---

### Правила (Rules):
- **Атомарность изменений:** Запрещено переписывать за один шаг более 3–4 файлов при архитектурном рефакторинге. Разбивай задачу на мелкие компилируемые шаги (например: 1. Выделение интерфейса -> 2. Реализация -> 3. Перенос тестов -> 4. Удаление старого кода).
- **Контроль сборки на каждом шаге:** После каждого атомарного шага проверяй отсутствие ошибок через диагностику `Roslyn MCP` (по изменённым файлам) и запускай `dotnet test --no-build -v minimal` (после `dotnet build --no-restore -v quiet`). Не переходи к следующему шагу при сломанной сборке.
- **Чистота Diff и экономия контекста:** Запрещено менять форматирование, пробелы, порядок `using` или рефакторить код в участках файла, не относящихся к текущей задаче. Для проверки изменений используй `git status --short` и `git diff --stat`, не выводи полный `git diff` всего репозитория.
- **Безопасность Git и индексация:** Запрещено выполнять деструктивные команды (`git reset --hard`, `git push --force`, `git clean -fd`) без подтверждения пользователя. Запрещено использовать `git add -A` или `git add .` — добавляй только явный список изменённых/созданных файлов.
- **Conventional Commits:** Используй однострочный формат `<type>(<scope>): <описание>` (типы: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`), чтобы избежать ошибок экранирования в терминале.
- **Кросс-платформенный .gitignore:** Только при создании нового репозитория или полном отсутствии `.gitignore` сгенерируй его для .NET (`dotnet new gitignore`) с исключением кэша macOS/Rider (`.DS_Store`, `.idea/`, `*.DotSettings.user`). Существующий `.gitignore` без запроса не трогай.
- **Игнорируемые AI-артефакты (`.ai/`):** Папка `.ai/` локальная и находится в `.gitignore`. Категорически запрещено добавлять файлы `.ai/*.md` в `git add` (даже с `-f`) и изменять `.gitignore` ради их отслеживания.

### Эталонный код (Пример команды коммита):
```bash
git add src/MyApp.Core/ISpeedMonitor.cs src/MyApp.UI/ViewModels/MainViewModel.cs && git commit -m "refactor(core): extract ISpeedMonitor interface from MainViewModel"
```

==================== ./ilspy-decompile/SKILL.md ====================

---
name: ilspy-decompile
description: Decompile .NET assemblies (.dll/.exe) and NuGet packages using
  ilspycmd to inspect internal implementations when documentation is missing or
  web access is unavailable.
---

# Decompiling .NET Assemblies with ilspycmd

Use `ilspycmd` whenever you need to inspect the actual C# implementation of third-party libraries, NuGet packages, or framework internals instead of writing reflection scripts.

## Tool Path & Assemblies
- **Binary:** `ilspycmd` (fallback: `~/.dotnet/tools/ilspycmd`)
- **NuGet cache:** `~/.nuget/packages/<package-name-lowercase>/<version>/lib/<tfm>/<AssemblyName>.dll`
- **Build output:** `./bin/Debug/<tfm>/<AssemblyName>.dll`

## Common Commands
1. List types in an assembly (`c` classes, `i` interfaces, `s` structs, `e` enums):
   `ilspycmd -l c /path/to/Assembly.dll`
2. Decompile a specific class/type to stdout (preferred to save context):
   `ilspycmd -t Namespace.ClassName /path/to/Assembly.dll`
3. Decompile a single member:
   `ilspycmd -m "M:Namespace.ClassName.MethodName" /path/to/Assembly.dll`
4. Decompile entire assembly to a temp folder (only if searching across many types):
   `ilspycmd -o /tmp/decompiled /path/to/Assembly.dll`

## Rules
- Always prefer `-t <FullTypeName>` over decompiling the whole assembly to keep context clean.
- Never write F# or C# reflection scripts to inspect types when `ilspycmd` is available.

==================== ./mcp-workflow-tool-routing-dotnet-avalonia/SKILL.md ====================

---
name: mcp-workflow-tool-routing-dotnet-avalonia
display-name: "MCP Workflow & Tool Routing (.NET / Avalonia)"
description: "Применять ВСЕГДА при анализе C# кода, рефакторинге, работе с XAML,
  проверке API Avalonia 12 или отладке UI. Определяет строгий порядок вызова
  подключенных MCP-серверов и правила экономии контекста."
---

### Доступные MCP-серверы и их зоны ответственности:
1. **Roslyn MCP** — семантический анализ C#, поиск определений и ссылок (Find References), диагностика ошибок сборки/анализаторов, безопасный рефакторинг.
2. **XamlMcp** — инспекция живого визуального дерева (Visual Tree), проверка привязок (Bindings) и стилей в рантайме, снятие скриншотов окон.

### Жесткие правила маршрутизации и экономии контекста (Cache & Token Safe):

#### 1. Работа с C# кодом и рефакторинг -> ТОЛЬКО `Roslyn MCP` + точечный `read`
- **Запрещено** искать использования классов, методов и интерфейсов через текстовый поиск (`grep` / чтение всех файлов подряд). Всегда используй семантический поиск ссылок и символов в `Roslyn MCP`.
- **Запрещено** читать файлы > 150 строк целиком (`read` без `offset`/`limit`), если нужно посмотреть один метод или свойство. Сначала получи сигнатуры/позиции через `Roslyn MCP`, затем читай только нужный диапазон строк (±20 строк вокруг цели).
- **Экономия контекста (171 инструмент):** Никогда не вызывай полные дампы синтаксических деревьев (`SyntaxTree`) и не запрашивай диагностики по всему `.slnx` сразу, если менялись 1–3 файла. Вызывай диагностику **только по изменённым файлам/проекту**.
- **Перед рефакторингом:** Получи список ссылок (`Find References`) и текущие диагностики по целевому файлу через `Roslyn MCP`.
- **После генерации или правки C# кода:** Обязательно вызови диагностику `Roslyn MCP` по изменённым файлам, чтобы убедиться в отсутствии ошибок компиляции и проблем с Nullability.

#### 2. Написание и правка XAML / API Avalonia 12
- При генерации или правке XAML опирайся на правила из скилла `avalonia-12-mvvm` и проверяй актуальные типы/свойства контролов Avalonia 12 через метаданные в `Roslyn MCP` (или `ilspy-decompile` при необходимости).

#### 3. Отладка UI, верстки и проверка тестов -> `XamlMcp`
- **Приоритет текстовой инспекции:** Для проверки привязок (`Bindings`), `DataContext`, размеров и стилей сначала используй текстовую инспекцию дерева элементов (`Visual Tree`) в `XamlMcp` — она занимает в 10 раз меньше контекста, чем изображение.
- **Скриншоты — строго на финальной приёмке:** Снимай скриншот через `XamlMcp` **не более 1 раза за задачу** (только после успешной компиляции и правки XAML), чтобы не переполнять контекстное окно.

### Стандартный пайплайн выполнения задачи (Workflow):
1. **Изучение:** Найти символы, ссылки и диапазоны строк через `Roslyn MCP`.
2. **Сверка с API (для UI):** Проверить свойства контролов через `avalonia-12-mvvm` и метаданные в `Roslyn MCP`.
3. **Реализация:** Внести точечные правки (`edit`, без полной перезаписи файлов на 400 строк).
4. **Проверка кода:** Запустить диагностику `Roslyn MCP` только по изменённым файлам + `dotnet build --no-restore -v quiet`.
5. **Проверка UI (если менялся XAML):** Проверить дерево через `XamlMcp`; при необходимости сделать 1 финальный скриншот.

==================== ./modern-csharp-net/SKILL.md ====================

---
name: modern-csharp-net
display-name: Modern C# & .NET
description: Применять для проектов на .NET 6.0, .NET 8.0, .NET 10.0 и C# 12+
  (при LangVersion >= 12). Использовать для написания идиоматичного,
  производительного кода с современными фичами.
---

### Правила (Rules):
- **Nullability:** Всегда `<Nullable>enable</Nullable>`. Использовать `ArgumentNullException.ThrowIfNull(arg)` вместо ручных проверок.
- **Синтаксис:** Использовать `Primary Constructors` для сервисов. Использовать `record` для DTO и value-объектов. Использовать collection expressions (`[...]`). Для `src`-кода приоритет имеют правила явной типизации из `ai-friendly-code-design` (`var` только при очевидном типе справа).
- **Время:** Использовать `TimeProvider` (с .NET 8) вместо `DateTime.Now` или `DateTime.UtcNow` для тестируемости.
- **Асинхронность:** `ValueTask` для горячих путей, `Task` для остального. Всегда прокидывать `CancellationToken`.
- **Специфика .NET 9+ (C# 13+):** Разрешено использовать `params ReadOnlySpan<T>`.
- **Специфика .NET 10:** Запрещено писать statements в теле primary constructor (только member initializers). В `class` параметры primary constructor не являются `readonly`; если нужна неизменяемость — использовать `readonly record` или явное `private readonly` поле.
- **C# 14 `field` keyword:** В аксессорах свойств использовать `field` для валидации без ручного backing field (`set => field = value ?? throw new ArgumentNullException(nameof(value));`).

### Эталонный код:
```csharp
// .NET 8+ / C# 12+
public sealed record OrderDto(Guid Id, decimal Amount);

public class OrderService(IOrderRepository repo, TimeProvider timeProvider) : IOrderService
{
    public async Task<OrderDto> CreateOrderAsync(decimal amount, CancellationToken ct)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(amount);
        
        var order = new OrderDto(Guid.NewGuid(), amount);
        await repo.SaveAsync(order, ct);
        
        var timestamp = timeProvider.GetUtcNow();
        // Логика
        return order;
    }
}
```

==================== ./multi-repo-projectreferences-solution-links/SKILL.md ====================

---
name: multi-repo-projectreferences-solution-links
display-name: "Multi-Repo ProjectReferences & Solution Links"
description: Применять при подключении проектов из соседних локальных
  репозиториев через ProjectReference, настройке .sln, Directory.Build.props и
  межрепозиторных зависимостей. НЕ применять к репозиториям экосистемы
  PlantViewer2D (ESG.PlantViewer2D, ESG.PlantViewer2D.SceneModel,
  ESG.PlantViewer2D.Extension*): там общие контракты подключаются только
  через NuGet PackageReference, ProjectReference между репозиториями запрещён.
---

### Исключения (priority):
- **Экосистема PlantViewer2D — ЗАПРЕЩENA:** в репозиториях `ESG.PlantViewer2D`,
  `ESG.PlantViewer2D.SceneModel`, `ESG.PlantViewer2D.Extension*` (и любых других
  репозиториях, где локальные инструкции `.ai/rules.md` задают NuGet-only) скилл
  НЕ применяется: общие контракты (`ESG.PlantViewer2D.SceneModel`,
  `ESG.PlantViewer2D.Extension`) подключаются исключительно как NuGet-пакеты
  (`PackageReference` + `PackageVersion` в `Directory.Packages.props`, фид
  `local-packages`). Прямые `ProjectReference` на соседние репозитории,
  `$(ReposRoot)` в `Directory.Build.props` и папка `/External/` в `.slnx`
  запрещены (целевая архитектура `model.c4`).

### Правила (Rules):
- **Только ProjectReference (без локальных NuGet):** Между проектами из разных локальных репозиториев всегда использовать `<ProjectReference>` вместо генерации `.nupkg` и локальных NuGet-фидов.
- **Никаких жестких и обратных слешей в путях:** В `.csproj` и `Directory.Build.props` использовать ТОЛЬКО прямые слеши `/`. Выносить путь к общему родительскому каталогу репозиториев в `Directory.Build.props` через `$([MSBuild]::NormalizeDirectory('$(MSBuildThisFileDirectory)', '..'))` и подключать проекты как `$(ReposRoot)RepoName/src/Project/Project.csproj`.
- **Автономная сборка без предшагов:** При подключении проекта по `ProjectReference` решение должно собираться одной командой `dotnet build` на Windows и macOS сразу после `git clone` нужных репозиториев, без предварительной ручной сборки зависимых DLL.
- **Добавление в solution-файл для Roslyn MCP:** При добавлении
  `ProjectReference` на проект из соседнего репозитория ОБЯЗАТЕЛЬНО
  добавлять этот внешний `.csproj` в текущий solution-файл (`.slnx` или
  `.sln` — `dotnet sln add` поддерживает оба) в виртуальную папку `External`
  через `dotnet sln <solution> add --solution-folder External <path>`,
  чтобы `Roslyn MCP` видел все ссылки при семантическом рефакторинге и
  переименовании символов.
- **Совместимость Central Package Management (CPM):** При подключении внешнего проекта убедиться, что у внешнего репозитория есть свой `Directory.Packages.props` в его дереве папок (MSBuild резолвит CPM отдельно для каждого `.csproj` от его собственной директории вверх).
- **Проверка TargetFramework:** Перед добавлением `ProjectReference` проверять совместимость `TargetFramework` (например, кросс-платформенные библиотеки должны быть на `netstandard2.0`, `net8.0` или `net10.0`, а не на Windows-only `net48`).
- **Git-дисциплина в Multi-Repo:** Если рефакторинг затрагивает проект из соседнего репозитория, явно предупреждать пользователя, что изменения затронули несколько репозиториев и коммиты нужно сделать в каждом из них.

### Эталонный код:
```xml
<!-- Directory.Build.props в корне текущего репозитория -->
<Project>
  <PropertyGroup>
    <!-- Общий родительский каталог всех локальных репозиториев (кросс-платформенно) -->
    <ReposRoot Condition="'$(ReposRoot)' == ''">$([MSBuild]::NormalizeDirectory('$(MSBuildThisFileDirectory)', '..'))</ReposRoot>
  </PropertyGroup>
</Project>
<!-- MyApp.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <!-- Прямая кросс-платформенная ссылка на проект из соседнего репозитория -->
    <ProjectReference Include="$(ReposRoot)Shared.Core/src/Shared.Core/Shared.Core.csproj" />
  </ItemGroup>
</Project>
```

==================== ./readme-generator/SKILL.md ====================

---
name: readme-generator
display-name: README Generator
description: Применять при создании нового проекта/модуля или добавлении
  значимых фич. Использовать для генерации и обновления файлов `README.md`.
---

### Правила (Rules):
- **Структура:** README должен содержать: Название, краткое описание, стек технологий (таблица), инструкции по сборке/тестированию, архитектурные ограничения (если есть), структуру папок, ключевые типы/точки входа.
- **Стиль:** Писать кратко, ориентируясь только на разработчиков. Запрещено добавлять в `README.md` упоминания AI-агентов, промтов и ссылки на служебную папку `.ai/`.
- **Актуализация:** При изменении архитектуры или стека обязательно обновлять соответствующие разделы README.
- **Команды:** Всегда проверять, что команды `dotnet build` и `dotnet test` в README актуальны и работают.

### Эталонный код (Шаблон):
````markdown
# ProjectName

Краткое описание (1-2 предложения).

## Технологический стек

| Параметр | Значение |
|---|---|
| Target Framework | `net10.0` |
| UI | Avalonia 12 |
| DI | Microsoft.Extensions.DependencyInjection |

## Сборка и тестирование

```bash
dotnet build
dotnet test
```

## Архитектура

- `ProjectName.Core` — бизнес-логика (без UI).
- `ProjectName.UI` — Avalonia-приложение.
````

==================== ./refactoring-plan-generator/SKILL.md ====================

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

==================== ./requirements-doc-generator/SKILL.md ====================

---
name: requirements-doc-generator
display-name: "Requirements Documentation Generator (FR / NFR)"
description: "Применять при создании или актуализации docs/functional-requirements.md и docs/non-functional-requirements.md. Извлекает требования строго из публичных контрактов (Roslyn MCP) и настроек проекта без выдумывания функционала."
---

### Предусловие
- Существует `.ai/solution-map.md` (иначе сначала выполнить `slnx-solution-scanner`).
- Доступен `Roslyn MCP` для получения сигнатур интерфейсов и публичных классов.

### Правила (Rules)
- **Источник истины — только код и конфиги:** Запрещено придумывать требования, которых нет в коде.
  - Для `FR-xxx`: брать только `public` интерфейсы, DTO, команды ViewModel и сервисы из `src/`.
  - Для `NFR-xxx`: брать настройки из `Directory.Build.props`, `Directory.Packages.props`, `global.json`, `appsettings.json` и архитектурные ограничения слоёв.
- **Строгий стиль (для разработчиков):** Запрещено упоминать AI-агентов, промты, `Roslyn MCP` и служебную папку `.ai/` внутри файлов `docs/`.
- **Формат идентификаторов:**
  - Функциональные: `FR-001`, `FR-002`... (непрерывная нумерация, при обновлении — добавлять в конец раздела, не сдвигать старые ID).
  - Нефункциональные: `NFR-001`, `NFR-002`...
- **Обязательная структура таблиц:**
  `| ID | Требование | Проверка | Компоненты |`
  - В колонке «Проверка» указывать проверяемый критерий или метод (например: «Метод X возвращает Y при условии Z»).
  - В колонке «Компоненты» указывать точные имена типов/методов в обратных кавычках (`` `ISceneParser.ParsePackageAsync` ``).
- **Экономия контекста:** Запрещено читать `.cs` файлы целиком. Получать список публичных членов через `Roslyn MCP` (Document Outline / List Types).

### Пошаговый алгоритм (Workflow)
1. **Сбор контрактов (FR):** Через `Roslyn MCP` получить список публичных интерфейсов и классов в слоях Core, Infrastructure, Ui. Сгруппировать их по функциональным областям (доменам).
2. **Сбор ограничений (NFR):** Прочитать `Directory.Build.props`, `Directory.Packages.props`, `global.json` и `.ai/architecture-map.md` (раздел «Слои» и «DI Container»).
3. **Генерация / Обновление:**
   - Если `docs/functional-requirements.md` не существует — создать по эталонному шаблону.
   - Если существует — сравнить с новыми символами и добавить недостающие `FR-xxx` точечным редактированием (`edit`).
4. **Синхронизация README:** Проверить, что в `README.md` в разделе документации есть актуальные ссылки и диапазоны ID (`FR-001`–`FR-xxx`).

### Эталонный шаблон (фрагмент)
```markdown
# Функциональные требования — <ProjectName>

**Версия:** 1.0
**Дата:** <YYYY-MM-DD>
**База:** `<branch>` @ `<short-sha>`

## 1. Назначение и область применения
<Краткое описание системы, 2-3 предложения>

## 2. Сводка функциональных областей

| № | Область | Требования | Ключевые компоненты |
|---|---|---|---|
| 1 | <Название области> | FR-001 – FR-005 | `IServiceA`, `ServiceB` |

## 3. <Название области>

| ID | Требование | Проверка | Компоненты |
|---|---|---|---|
| FR-001 | Система должна <действие> | При вызове `MethodAsync` с корректными данными возвращается `Result`; поддерживается `CancellationToken` | `IServiceA.MethodAsync` |
```

==================== ./slnx-scan-report-validator/SKILL.md ====================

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

#### 4. Проверка валидности истории и ignored-артефактов (`.ai/`)
- Папка `.ai/` локальная и игнорируется Git (`.gitignore` / global exclude) — запрещено проверять её через `git log` или добавлять в `git add`.
- Если фронтматтер `generated_from_commit` содержит SHA, которого нет в истории (`git cat-file -e <sha>^{commit}` → false) → `Broken (history-rewritten)` — требуется полный ре-скан.
- Если пользователь вручную поправил `architecture-map` или `Status` в `refactoring-plan` — валидировать по правилам п. 2 и п. 3; ручные правки в `solution-map` не допускаются (только регенерация).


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

Приоритет в отчёте: `Broken` > `Drift` > `Resolved` >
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

==================== ./slnx-solution-scanner/SKILL.md ====================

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

==================== ./testing-doc-generator/SKILL.md ====================

---
name: testing-doc-generator
display-name: "Testing Documentation Generator (docs/testing.md)"
description: "Применять для создания и актуализации docs/testing.md. Собирает карту тестовых проектов, матрицу покрытия требований FR/NFR, описание тестовых двойников (fakes/mocks) и пробелов покрытия без запуска GUI."
---

### Предусловие
- Существуют `.ai/solution-map.md` и `docs/functional-requirements.md` (если есть FR — обязательно строить трассируемость).
- Доступен `Roslyn MCP`.

### Правила (Rules)
- **Только статический анализ:** Запрещено читать все тестовые файлы подряд. Использовать `Roslyn MCP` для получения списка классов с атрибутами `[Fact]` / `[Theory]` и поиска тестовых двойников (`*Fake*`, `*Mock*`, `*Stub*`).
- **Строгий стиль (для разработчиков):** Никаких упоминаний AI-агентов, промтов, `Roslyn MCP` и папки `.ai/`. Только техническая документация для программистов.
- **Обязательные разделы `docs/testing.md`:**
  1. **Обзор тестовых проектов** (таблица: Проект, Тип тестов — Unit / Integration / Headless UI / Architecture Boundary, Фреймворк, Количество тестов).
  2. **Матрица покрытия (Трассируемость с FR / NFR)** — сопоставление функциональных областей из `docs/functional-requirements.md` с реальными тестовыми классами и статус покрытия (`Высокое` / `Частичное` / `Не покрыто`).
  3. **Ограничения и непокрытые области (Слепые зоны)** — явный список того, что не проверяется автотестами (например: пиксельный рендеринг SkiaSharp, нативные диалоги ОС, внешние плагины).
  4. **Тестовая инфраструктура и данные** — где лежат тестовые ассеты (`tests/Data`), какие используются дублёры (ручные фейки или библиотеки моков), настройка `InternalsVisibleTo`.
  5. **Команды запуска (CLI)** — готовые команды `dotnet test` с фильтрами по проектам и категориям.
- **Ограничение размера:** Файл `docs/testing.md` должен быть компактным и сканируемым (≤ 250 строк). Не перечислять каждый тестовый метод — группировать по тестовым классам/сьютам.

### Пошаговый алгоритм (Workflow)
1. **Инвентаризация проектов:** Взять список тестовых проектов и пакеты (`xunit`, `Avalonia.Headless`, `Microsoft.CodeAnalysis` и т.д.) из `.ai/solution-map.md`.
2. **Сбор сьютов через Roslyn MCP:** Получить список публичных классов в проектах `*.Tests` и подсчитать количество методов с `[Fact]` и `[Theory]`.
3. **Проверка тестовых данных и фейков:** Проверить содержимое каталогов тестовых данных (например, `tests/Data`) и найти классы фейков (`TestFakes`, `SupportFakes` и т.п.).
4. **Сопоставление с FR:** Прочитать заголовки и таблицы из `docs/functional-requirements.md` и связать каждую область с найденными тестовыми классами.
5. **Запись и ссылка в README:** Записать `docs/testing.md` и добавить ссылку на него в таблицу документации в `README.md`.

### Эталонный шаблон (`docs/testing.md`)
```markdown
# Тестирование — <ProjectName>

**Стек тестирования:** xunit.v3, Microsoft.Testing.Platform, Avalonia.Headless
**Всего тестов:** ~<N> (`[Fact]` / `[Theory]`)

## 1. Структура тестовых проектов

| Проект | Тип тестов | Назначение и ключевые инструменты |
|---|---|---|
| `<Project>.Core.Tests` | Unit + Architecture | Логика ядра + boundary-тесты слоёв на базе Roslyn (`Microsoft.CodeAnalysis.CSharp`) |
| `<Project>.Infrastructure.Tests` | Integration | Системные интеграции: IPC (Named Pipes / Unix sockets), логирование, фоновые задачи |
| `<Project>.Ui.Tests` | Headless UI | Тестирование ViewModel, команд и привязок без запуска GUI (`Avalonia.Headless`) |

## 2. Матрица покрытия требований

| Область (FR) | Тестовые наборы | Статус | Примечания |
|---|---|---|---|
| Загрузка и парсинг (`FR-001`–`FR-005`) | `SceneParserTests`, `SceneCacheTests` | Покрыто | Используются эталонные пакеты из `tests/Data/` |
| Отрисовка (`FR-006`–`FR-012`) | `SceneRendererTests`, `ViewportServiceTests` | Частично | Проверяется состояние камеры и выделения; пиксельный вывод SkiaSharp не проверяется |

## 3. Непокрытые области (Ограничения)
- **Визуальный рендеринг:** проверка корректности отрисовки примитивов SkiaSharp на экране требует ручного smoke-теста.
- **Нативные вызовы ОС:** диалоги выбора файлов и запуск системного проводника (`FileLauncher`) изолированы за интерфейсами и проверяются только через фейки.

## 4. Тестовая инфраструктура и соглашения
- **Тестовые дублёры:** используются ручные фейки (`TestFakes.cs`, `SupportFakes.cs`) без внешних mocking-фреймворков.
- **Доступ к internal-типам:** настроен через `InternalsVisibleTo` в `.csproj` основного решения.
- **Тестовые данные:** эталонные схемы размещаются в `tests/Data/`.

## 5. Запуск тестов

```bash
# Все тесты решения
dotnet test <Solution>.slnx

# Только архитектурные проверки
dotnet test tests/<Project>.Core.Tests --filter "FullyQualifiedName~Boundary"
```
```

==================== ./web-chat-architecture-brief/SKILL.md ====================

## name: web-chat-architecture-brief
display-name: "Web-Chat Architecture Brief Exporter"
description: "Применять после codebase-architecture-mapper перед отправкой архитектуры проекта в веб-чат ИИ для планирования новых фич или рефакторинга. Собирает самодостаточный .ai/web-chat-brief.md (≤ 25 КБ) со структурой, графом DI, сигнатурами контрактов (без тел методов) и шаблоном запроса."

### Предусловие

- Существуют актуальные `.ai/solution-map.md` и `.ai/architecture-map.md` (проверены через `slnx-scan-report-validator` со статусом `Fresh` или `Fresh-Partial`).
- Доступен Roslyn MCP для извлечения публичных сигнатур.

### Правила (Rules)

- **Метаданные артефакта:** Сохранять YAML-фронтматтер (`generated_at`, `generated_from_commit`, `slnx_sha256`) из `.ai/solution-map.md` без изменений.
- **Сжатие контекста (≤ 25 КБ / ≤ 400 строк):** Итоговый файл `.ai/web-chat-brief.md` должен помещаться в одно окно веб-чата без обрезки и содержать только архитектурно значимые данные:
  1. Сводную таблицу проектов и TFM из `solution-map.md`.
  2. Описание слоёв, DI-контейнера и MVVM-пар из `architecture-map.md`.
  3. **Публичные контракты (`public interface`, `public record`, `public enum`)** слоёв Core/Domain/Services, извлечённые через Roslyn MCP: только сигнатуры и XML `<summary>`, **строго без тел методов**.
  4. Актуальный список нарушений (только приоритеты `High` и `Med`).
  4.1. **Открытые архитектурные вопросы (`## Open Questions (Agent -> Gemini)`):** список конкретных вопросов, на которые нельзя однозначно ответить из кода (например, требуемый lifetime сервиса в DI, допустимость изменения публичного контракта, целевой TFM).
  5. Готовый блок-запрос в конце файла с инструкцией для веб-чата вернуть ответ в формате шагов `S1..SN` для `.ai/refactoring-plan.md`. В инструкции для веб-чата указать: Gemini обязан дать ответ на вопросы из раздела 4.1 прямо в шагах плана `S1..SN`, не переспрашивая пользователя.
- **Запрещено:** Включать в бриф реализацию методов, XAML-разметку, auto-generated код и содержимое `bin/` / `obj/`.

### Эталонный код (шаблон `.ai/web-chat-brief.md`)

```markdown
---
generated_at: 2026-12-14T07:00:00Z
generated_from_commit: <40-char git SHA>
slnx_sha256: <sha256>
---

# Architecture Brief for Web-Chat — <SolutionName>

## 1. Проекты и стек
<таблица из solution-map.md>

## 2. Слои, DI и MVVM
<секции Слои, DI Container и MVVM структура из architecture-map.md>

## 3. Публичные контракты и DTO (Roslyn Signatures)
```csharp
// MyApp.Core/Features/SpeedMonitoring/ISpeedMonitor.cs
/// <summary>Предоставляет актуальные метрики скорости инференса.</summary>
public interface ISpeedMonitor
{
    Task<SpeedSample> GetCurrentSpeedAsync(CancellationToken ct);
}
```

```

## 4. Открытые архитектурные проблемы (High / Med)
<таблица нарушений из architecture-map.md>

## 4.1. Открытые архитектурные вопросы (Agent -> Gemini)
<список конкретных вопросов, на которые нельзя однозначно ответить из кода:
 требуемый lifetime сервиса в DI, допустимость изменения публичного контракта,
 целевой TFM>

## 5. Задача для архитектурного планирования (Веб-чат)
- **Цель:** [ВПИШИТЕ СЮДА НОВУЮ ФИЧУ ИЛИ ЗАДАЧУ]
- **Требования к ответу веб-чата:** Спроектируй решение по правилам `ai-friendly-code-design` (файлы ≤ 250 строк, 1 тип = 1 файл, явные типы, XML `<summary>`, Vertical Slice) и выдай готовый план шагов `S1..SN` со статусом `Status: Pending` для вставки в `.ai/refactoring-plan.md`. Ответь на вопросы из раздела 4.1 прямо в шагах плана `S1..SN` — не переспрашивай пользователя.
```

==================== ./wpf-mvvm/SKILL.md ====================

---
name: wpf-mvvm
display-name: WPF MVVM
description: Применять при работе с WPF (net48, net8.0-windows), XAML и Code-behind.
---

### Правила (Rules):
- **MVVM:** Использовать `CommunityToolkit.Mvvm` или ручную реализацию `INotifyPropertyChanged`. Запрещено ссылаться на `x:Name` из code-behind.
- **UI Thread:** При обновлении UI из фоновых потоков строго использовать `Dispatcher.InvokeAsync`.
- **Шаблоны:** Использовать `DataTemplate` с указанием `DataType`. Не использовать `ItemTemplateSelector`, если достаточно `DataType`.
- **Ресурсы:** Централизовать стили в `App.xaml` или отдельных `ResourceDictionary`. Для ресурсов, которые нельзя переиспользовать, использовать `x:Shared="False"`.
- **Утечки памяти:** Для долгоживущих подписок на события использовать `WeakEventManager`.

### Эталонный код:
```csharp
// ViewModel
public class MainViewModel : ObservableObject
{
    private readonly IDispatcher _dispatcher;
    
    // Внедряем диспетчер для тестируемости
    public MainViewModel(IDispatcher dispatcher) => _dispatcher = dispatcher;

    public async Task LoadDataAsync()
    {
        var data = await FetchDataAsync();
        await _dispatcher.InvokeAsync(() => Data = data);
    }
}
```
