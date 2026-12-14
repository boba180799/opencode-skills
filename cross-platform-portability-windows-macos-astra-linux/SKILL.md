---
name: cross-platform-portability-windows-macos-astra-linux
display-name: "Cross-Platform Portability (Windows, macOS, Astra Linux)"
description: Применять при создании и изменении кода, .csproj, ресурсов, шрифтов
  и системных вызовов для обеспечения компиляции на Windows/macOS и работы без
  доработок на Windows, macOS и Astra Linux.
---

### Целевая матрица:
- **Сборка и разработка:** Windows и macOS (из коробки после `git clone` в общую папку репозиториев, без ручной предсборки DLL и установки внешних утилит).
- **Рантайм (запуск):** Windows, macOS и Astra Linux (Debian-based Linux).

### Правила (Rules):
- **Пути в MSBuild (`Directory.Build.props` / `.csproj`):** Использовать ТОЛЬКО прямые слеши `/` и функцию нормализации MSBuild: `<ReposRoot Condition="'$(ReposRoot)' == ''">$([MSBuild]::NormalizeDirectory('$(MSBuildThisFileDirectory)', '..'))</ReposRoot>`. В `<ProjectReference>` писать `$(ReposRoot)RepoName/src/Project/Project.csproj`. Запрещены обратные слеши `\` и жесткие локальные пути (`/Users/...`, `C:\...`).
- **Строгий Case-Sensitivity (критично для Astra Linux):** Файловая система Linux чувствительна к регистру. Имена всех файлов на диске (`.axaml`, `.cs`, `.png`, `.ttf`), ссылки в `.csproj` и URI ресурсов (`avares://...`) должны совпадать по регистру символ в символ.
- **Шрифты и UI для Astra Linux:** Не полагаться на системные шрифты Windows (`Segoe UI`) или macOS (`San Francisco`) — в Astra Linux их нет, что приведет к поломке верстки или падению рендера. Всегда встраивать нужные шрифты (например, Inter / JetBrains Mono / PT Astra Sans) как `AvaloniaResource` или использовать стандартные шрифты Avalonia (`DefaultFontFamily`).
- **Системные директории и права в Linux:** Для хранения настроек, кэша и логов использовать только `Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData)` или `LocalApplicationData` (на Linux корректно резолвится в `~/.config` / `~/.local/share`). Запрещено писать рядом с исполняемым файлом (`AppContext.BaseDirectory`), так как в Linux директория установки может быть доступна только на чтение.
- **Изоляция платформенного API без поломок компиляции:** Все проекты кросс-платформенного приложения должны компилироваться на обеих машинах разработчика (Windows и macOS). Платформенную логику (Windows, macOS, Linux) разделять в рантайме через `OperatingSystem.IsWindows()`, `OperatingSystem.IsMacOS()`, `OperatingSystem.IsLinux()` за общими интерфейсами в DI. Не использовать Windows-only API (реестр, `System.Drawing.Common`, `net48` библиотеки) в кросс-платформенных проектах.
- **Платформенное API (.NET 5+):** `OperatingSystem.IsWindows()` / `IsMacOS()` / `IsLinux()` доступны только в .NET 5+. Для netstandard2.0 использовать `RuntimeInformation.IsOSPlatform(OSPlatform.Windows)` из `System.Runtime.InteropServices`.
- **Автономность сборки (Zero-Setup):** После клонирования нужных репозиториев в одну родительскую папку любая команда `dotnet build` или `dotnet test` должна сама подтягивать все зависимости через `ProjectReference` и копировать нужные нативные библиотеки/ассеты в выходную папку (`bin/`) без предварительных скриптов.

### Эталонный код:
```xml
<!-- Directory.Build.props — единый для Windows и macOS -->
<Project>
  <PropertyGroup>
    <ReposRoot Condition="'$(ReposRoot)' == ''">$([MSBuild]::NormalizeDirectory('$(MSBuildThisFileDirectory)', '..'))</ReposRoot>
  </PropertyGroup>
</Project>
// Кросс-платформенная регистрация сервисов (Windows / macOS / Astra Linux)
public static class PlatformServiceExtensions
{
    public static IServiceCollection AddPlatformServices(this IServiceCollection services)
    {
        if (OperatingSystem.IsWindows())
            services.AddSingleton<ISystemHost, WindowsSystemHost>();
        else if (OperatingSystem.IsMacOS())
            services.AddSingleton<ISystemHost, MacOsSystemHost>();
        else if (OperatingSystem.IsLinux())
            services.AddSingleton<ISystemHost, LinuxSystemHost>(); // Для Astra Linux
        else
            throw new PlatformNotSupportedException();

        return services;
    }
}
```
