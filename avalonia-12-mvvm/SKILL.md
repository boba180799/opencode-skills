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
