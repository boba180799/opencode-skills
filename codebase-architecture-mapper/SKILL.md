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
