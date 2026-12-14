---
name: csproj-central-package-management
display-name: "Csproj & Central Package Management"
description: Применять при создании или редактировании .csproj,
  Directory.Build.props, Directory.Packages.props и добавлении NuGet-пакетов в
  решениях .NET.
---

### Правила (Rules):
- **Формат проекта:** Использовать ТОЛЬКО современный SDK-style `.csproj`. Категорически запрещено создавать или использовать `packages.config` и старый громоздкий формат `.csproj` (даже для `net48`).
- **Один TargetFramework на проект:** Каждый проект в решении имеет один конкретный `<TargetFramework>` (`net48`, `netstandard2.0`, `net8.0`, `net10.0` и т.д.). Запрещено объединять их в `<TargetFrameworks>` без явного запроса пользователя.
- **Central Package Management (CPM):** Всегда проверять наличие `Directory.Packages.props` в корне решения. Если он есть — добавлять `<PackageVersion Include="..." Version="..." />` в `Directory.Packages.props`, а в `.csproj` указывать ТОЛЬКО `<PackageReference Include="..." />` БЕЗ атрибута `Version`.
- **Совместимость версий:** Строго проверять совместимость версий NuGet-пакетов с `<TargetFramework>` конкретного проекта (например, не ставить пакеты версии 9.x/10.x, требующие .NET 8+, в проекты `net48` без проверки поддержки `netstandard2.0`).
- **Общие настройки:** Выносить общие свойства в `Directory.Build.props`. Для `Nullable` учитывать TFM: для `net48` / `netstandard2.0` — `disable` (см. skill `csharp-legacy-net-framework`), для `net8.0+` — `enable`.
  - В смешанных решениях задавать через условие по `TargetFramework` в корневом `Directory.Build.props`, во вложенных `Directory.Build.props` по подкаталогам или переопределять в `.csproj`:
    ```xml
    <PropertyGroup>
      <Nullable Condition="'$(TargetFramework)' == 'net48' Or '$(TargetFramework)' == 'netstandard2.0'">disable</Nullable>
      <Nullable Condition="'$(Nullable)' == ''">enable</Nullable>
    </PropertyGroup>
    ```

### Эталонный код:
```xml
<!-- Directory.Packages.props -->
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="CommunityToolkit.Mvvm" Version="8.4.0" />
    <PackageVersion Include="xunit" Version="2.9.3" />
  </ItemGroup>
</Project>

<!-- MyApp.ViewModels.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="CommunityToolkit.Mvvm" />
  </ItemGroup>
</Project>
```
