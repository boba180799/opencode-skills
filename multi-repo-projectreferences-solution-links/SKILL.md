---
name: multi-repo-projectreferences-solution-links
display-name: "Multi-Repo ProjectReferences & Solution Links"
description: Применять при подключении проектов из соседних локальных
  репозиториев через ProjectReference, настройке .sln, Directory.Build.props и
  межрепозиторных зависимостей. НЕ применять к репозиториям экосистемы
  PlantViewer2D (ESG.PlantViewer2D, ESG.PlantViewer2D.SceneModel,
  ESG.PlantViewer2D.Extension*): там общие контракты подключаются только
  через NuGet PackageReference, ProjectReference между репозиториями запрещён.
---

### Исключения (priority):
- **Экосистема PlantViewer2D — ЗАПРЕЩENA:** в репозиториях `ESG.PlantViewer2D`,
  `ESG.PlantViewer2D.SceneModel`, `ESG.PlantViewer2D.Extension*` (и любых других
  репозиториях, где локальные инструкции `.ai/rules.md` задают NuGet-only) скилл
  НЕ применяется: общие контракты (`ESG.PlantViewer2D.SceneModel`,
  `ESG.PlantViewer2D.Extension`) подключаются исключительно как NuGet-пакеты
  (`PackageReference` + `PackageVersion` в `Directory.Packages.props`, фид
  `local-packages`). Прямые `ProjectReference` на соседние репозитории,
  `$(ReposRoot)` в `Directory.Build.props` и папка `/External/` в `.slnx`
  запрещены (целевая архитектура `model.c4`).

### Правила (Rules):
- **Только ProjectReference (без локальных NuGet):** Между проектами из разных локальных репозиториев всегда использовать `<ProjectReference>` вместо генерации `.nupkg` и локальных NuGet-фидов.
- **Никаких жестких и обратных слешей в путях:** В `.csproj` и `Directory.Build.props` использовать ТОЛЬКО прямые слеши `/`. Выносить путь к общему родительскому каталогу репозиториев в `Directory.Build.props` через `$([MSBuild]::NormalizeDirectory('$(MSBuildThisFileDirectory)', '..'))` и подключать проекты как `$(ReposRoot)RepoName/src/Project/Project.csproj`.
- **Автономная сборка без предшагов:** При подключении проекта по `ProjectReference` решение должно собираться одной командой `dotnet build` на Windows и macOS сразу после `git clone` нужных репозиториев, без предварительной ручной сборки зависимых DLL.
- **Добавление в solution-файл для Roslyn MCP:** При добавлении
  `ProjectReference` на проект из соседнего репозитория ОБЯЗАТЕЛЬНО
  добавлять этот внешний `.csproj` в текущий solution-файл (`.slnx` или
  `.sln` — `dotnet sln add` поддерживает оба) в виртуальную папку `External`
  через `dotnet sln <solution> add --solution-folder External <path>`,
  чтобы `Roslyn MCP` видел все ссылки при семантическом рефакторинге и
  переименовании символов.
- **Совместимость Central Package Management (CPM):** При подключении внешнего проекта убедиться, что у внешнего репозитория есть свой `Directory.Packages.props` в его дереве папок (MSBuild резолвит CPM отдельно для каждого `.csproj` от его собственной директории вверх).
- **Проверка TargetFramework:** Перед добавлением `ProjectReference` проверять совместимость `TargetFramework` (например, кросс-платформенные библиотеки должны быть на `netstandard2.0`, `net8.0` или `net10.0`, а не на Windows-only `net48`).
- **Git-дисциплина в Multi-Repo:** Если рефакторинг затрагивает проект из соседнего репозитория, явно предупреждать пользователя, что изменения затронули несколько репозиториев и коммиты нужно сделать в каждом из них.

### Эталонный код:
```xml
<!-- Directory.Build.props в корне текущего репозитория -->
<Project>
  <PropertyGroup>
    <!-- Общий родительский каталог всех локальных репозиториев (кросс-платформенно) -->
    <ReposRoot Condition="'$(ReposRoot)' == ''">$([MSBuild]::NormalizeDirectory('$(MSBuildThisFileDirectory)', '..'))</ReposRoot>
  </PropertyGroup>
</Project>
<!-- MyApp.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <!-- Прямая кросс-платформенная ссылка на проект из соседнего репозитория -->
    <ProjectReference Include="$(ReposRoot)Shared.Core/src/Shared.Core/Shared.Core.csproj" />
  </ItemGroup>
</Project>
```
