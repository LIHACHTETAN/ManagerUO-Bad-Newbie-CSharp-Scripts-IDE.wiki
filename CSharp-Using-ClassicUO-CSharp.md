[Українська](CSharp-Using-ClassicUO-CSharp) · [Русский](RU-CSharp-Using-ClassicUO-CSharp) · [English](EN-CSharp-Using-ClassicUO-CSharp) · [Deutsch](DE-CSharp-Using-ClassicUO-CSharp) · [Français](FR-CSharp-Using-ClassicUO-CSharp) · [Italiano](IT-CSharp-Using-ClassicUO-CSharp) · [Español](ES-CSharp-Using-ClassicUO-CSharp) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-CSharp) · [日本語](JA-CSharp-Using-ClassicUO-CSharp) · [한국어](KO-CSharp-Using-ClassicUO-CSharp)

# `using ClassicUO.CSharp;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Контекст скрипту, інтерфейс UO, повідомлення компілятора й типи виконання.

Основний тип `CSharpScriptContext`.

## Коли використовувати

Типізована допоміжна функція з поточним контекстом. Приклад пише у вивід скрипту.

## Підключення в рушії

- Явна директива `using ClassicUO.CSharp;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.CSharp.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.CSharp;

System.Console.WriteLine(typeof(CSharpScriptContext).Name);
```

## Практичний приклад · .csx

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.CSharp;

var context = CSharpScriptContext.Current;
context.UO.Print("Started");
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- [C# Scripts IDE](CSharp-IDE)
