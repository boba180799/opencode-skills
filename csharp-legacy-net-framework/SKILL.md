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
