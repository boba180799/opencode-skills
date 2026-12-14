---
name: ilspy-decompile
description: Decompile .NET assemblies (.dll/.exe) and NuGet packages using
  ilspycmd to inspect internal implementations when documentation is missing or
  web access is unavailable.
---

# Decompiling .NET Assemblies with ilspycmd

Use `ilspycmd` whenever you need to inspect the actual C# implementation of third-party libraries, NuGet packages, or framework internals instead of writing reflection scripts.

## Tool Path & Assemblies
- **Binary:** `ilspycmd` (fallback: `~/.dotnet/tools/ilspycmd`)
- **NuGet cache:** `~/.nuget/packages/<package-name-lowercase>/<version>/lib/<tfm>/<AssemblyName>.dll`
- **Build output:** `./bin/Debug/<tfm>/<AssemblyName>.dll`

## Common Commands
1. List types in an assembly (`c` classes, `i` interfaces, `s` structs, `e` enums):
   `ilspycmd -l c /path/to/Assembly.dll`
2. Decompile a specific class/type to stdout (preferred to save context):
   `ilspycmd -t Namespace.ClassName /path/to/Assembly.dll`
3. Decompile a single member:
   `ilspycmd -m "M:Namespace.ClassName.MethodName" /path/to/Assembly.dll`
4. Decompile entire assembly to a temp folder (only if searching across many types):
   `ilspycmd -o /tmp/decompiled /path/to/Assembly.dll`

## Rules
- Always prefer `-t <FullTypeName>` over decompiling the whole assembly to keep context clean.
- Never write F# or C# reflection scripts to inspect types when `ilspycmd` is available.
