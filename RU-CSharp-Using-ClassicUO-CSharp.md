[Українська](CSharp-Using-ClassicUO-CSharp) · [Русский](RU-CSharp-Using-ClassicUO-CSharp) · [English](EN-CSharp-Using-ClassicUO-CSharp) · [Deutsch](DE-CSharp-Using-ClassicUO-CSharp) · [Français](FR-CSharp-Using-ClassicUO-CSharp) · [Italiano](IT-CSharp-Using-ClassicUO-CSharp) · [Español](ES-CSharp-Using-ClassicUO-CSharp) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-CSharp) · [日本語](JA-CSharp-Using-ClassicUO-CSharp) · [한국어](KO-CSharp-Using-ClassicUO-CSharp)

# `using ClassicUO.CSharp;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Контекст скрипта, интерфейс UO, сообщения компилятора и типы выполнения.

Основной тип `CSharpScriptContext`.

## Когда использовать

Типизированная вспомогательная функция с текущим контекстом. Пример пишет в вывод скрипта.

## Подключение в движке

- Явная директива `using ClassicUO.CSharp;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.CSharp.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.CSharp;

System.Console.WriteLine(typeof(CSharpScriptContext).Name);
```

## Практический пример · .csx

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.CSharp;

var context = CSharpScriptContext.Current;
context.UO.Print("Started");
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- [C# Scripts IDE](RU-CSharp-IDE)
