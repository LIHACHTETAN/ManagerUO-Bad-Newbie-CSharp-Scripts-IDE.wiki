[Українська](CSharp-Using-System-Diagnostics-SymbolStore) · [Русский](RU-CSharp-Using-System-Diagnostics-SymbolStore) · [English](EN-CSharp-Using-System-Diagnostics-SymbolStore) · [Deutsch](DE-CSharp-Using-System-Diagnostics-SymbolStore) · [Français](FR-CSharp-Using-System-Diagnostics-SymbolStore) · [Italiano](IT-CSharp-Using-System-Diagnostics-SymbolStore) · [Español](ES-CSharp-Using-System-Diagnostics-SymbolStore) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-SymbolStore) · [日本語](JA-CSharp-Using-System-Diagnostics-SymbolStore) · [한국어](KO-CSharp-Using-System-Diagnostics-SymbolStore)

# `using System.Diagnostics.SymbolStore;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Контракты и токены хранилищ отладочных символов.

Основной тип `SymbolToken`.

## Когда использовать

Передача или отображение токена метаданных в инструментах обработки отладочных символов.

## Подключение в движке

- Явная директива `using System.Diagnostics.SymbolStore;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Diagnostics.SymbolStore;

System.Console.WriteLine(typeof(SymbolToken).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Diagnostics.SymbolStore;

var token = new SymbolToken(0x06000001);
Console.WriteLine($"0x{token.GetToken():X8}");
```

## См. также

- [Microsoft Learn · System.Diagnostics.SymbolStore](https://learn.microsoft.com/dotnet/api/system.diagnostics.symbolstore?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.symbolstore?view=net-10.0`
