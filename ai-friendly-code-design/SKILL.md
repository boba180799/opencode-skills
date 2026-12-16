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
