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
