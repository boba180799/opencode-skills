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
