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
- **Лимит размера файла (≤ 400–450 строк):** Не допускай разрастания класса сверх 450 строк. Крупные классы разбивай через `partial` по зонам ответственности (`ClassName.Feature.cs`). Помни: список параметров primary constructor в C# 12+ разрешён только в одном `partial`-объявлении (`CS8863`).
- **Чистота импортов (`IDE0005`):** В проектах с `TreatWarningsAsErrors` лишние `using` ломают сборку — добавляй только фактически используемые пространства имён.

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
