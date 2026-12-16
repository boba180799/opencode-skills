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
