# Сборка из исходников

Нужны Windows x64, .NET SDK из `global.json`, NuGet и Python для проверок проекта. При изменении оболочки Theia требуются её закреплённые Node/npm и зависимости.

## Проверка нового движка

Из `Project_Full`:

```powershell
dotnet run --project tools/CSharpRuntimeProbe/CSharpRuntimeProbe.csproj -c Release
dotnet build src/ClassicUO.Client/ClassicUO.Client.csproj -c Release
```

Новый проект движка: `src/ClassicUO.CSharp`. Пакеты Roslyn закреплены в его `.csproj`.

Полная сборка менеджера и двух клиентов выполняется верхним `BUILD_WINDOWS.cmd` после обновления всех проверок и упаковки для 60.0.1. Пока не завершён перенос сборочных сценариев, успешная отдельная компиляция не означает готовый полный комплект.
