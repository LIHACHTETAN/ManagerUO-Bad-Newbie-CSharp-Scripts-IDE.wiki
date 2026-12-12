[Українська](CSharp-Using-InjectionScript-Debugging) · [Русский](RU-CSharp-Using-InjectionScript-Debugging) · [English](EN-CSharp-Using-InjectionScript-Debugging) · [Deutsch](DE-CSharp-Using-InjectionScript-Debugging) · [Français](FR-CSharp-Using-InjectionScript-Debugging) · [Italiano](IT-CSharp-Using-InjectionScript-Debugging) · [Español](ES-CSharp-Using-InjectionScript-Debugging) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Debugging) · [日本語](JA-CSharp-Using-InjectionScript-Debugging) · [한국어](KO-CSharp-Using-InjectionScript-Debugging)

# `using InjectionScript.Debugging;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Снимки переменных, наблюдаемые вызовы и точки останова отладчика.

Основной тип `DebugVariableSnapshot`.

## Когда использовать

Используйте `DebugVariableSnapshot` в окне отладчика, когда нужно показать значение переменной, зафиксированное в точке останова.

## Подключение в движке

- Явная директива `using InjectionScript.Debugging;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `InjectionScript.dll`

## Короткий пример · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
