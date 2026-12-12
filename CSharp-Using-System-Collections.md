[Українська](CSharp-Using-System-Collections) · [Русский](RU-CSharp-Using-System-Collections) · [English](EN-CSharp-Using-System-Collections) · [Deutsch](DE-CSharp-Using-System-Collections) · [Français](FR-CSharp-Using-System-Collections) · [Italiano](IT-CSharp-Using-System-Collections) · [Español](ES-CSharp-Using-System-Collections) · [繁體中文](ZH-TW-CSharp-Using-System-Collections) · [日本語](JA-CSharp-Using-System-Collections) · [한국어](KO-CSharp-Using-System-Collections)

# `using System.Collections;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Неузагальнені інтерфейси й контейнери.

Основний тип `ArrayList`.

## Коли використовувати

Адаптація колишнього API, який приймає IList і повертає елементи як object.

## Підключення в рушії

- Явна директива `using System.Collections;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Мінімальний приклад · .cs

```csharp
using System.Collections;

System.Console.WriteLine(typeof(ArrayList).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Collections;

IList oldList = new ArrayList { "iron", "copper" };
Console.WriteLine(oldList.Count);
```

## Дивіться також

- [Microsoft Learn · System.Collections](https://learn.microsoft.com/dotnet/api/system.collections?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-10.0`
