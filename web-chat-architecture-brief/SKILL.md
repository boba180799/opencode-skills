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
