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
