[Українська](CSharp-Using-System-Collections-Immutable) · [Русский](RU-CSharp-Using-System-Collections-Immutable) · [English](EN-CSharp-Using-System-Collections-Immutable) · [Deutsch](DE-CSharp-Using-System-Collections-Immutable) · [Français](FR-CSharp-Using-System-Collections-Immutable) · [Italiano](IT-CSharp-Using-System-Collections-Immutable) · [Español](ES-CSharp-Using-System-Collections-Immutable) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Immutable) · [日本語](JA-CSharp-Using-System-Collections-Immutable) · [한국어](KO-CSharp-Using-System-Collections-Immutable)

# `using System.Collections.Immutable;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Незмінні колекції, які повертають нове значення при оновленні.

Основний тип `ImmutableArray<T>`.

## Коли використовувати

Публікація знімка ідентифікаторів і створення наступного знімка без зміни першого.

## Підключення в рушії

- Явна директива `using System.Collections.Immutable;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Collections.Immutable.dll`

## Мінімальний приклад · .cs

```csharp
using System.Collections.Immutable;

System.Console.WriteLine(typeof(ImmutableArray<int>).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Collections.Immutable;

var before = ImmutableArray.Create(12, 18);
var after = before.Add(25);
Console.WriteLine($"{before.Length} -> {after.Length}");
```

## Дивіться також

- [Microsoft Learn · System.Collections.Immutable](https://learn.microsoft.com/dotnet/api/system.collections.immutable?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable?view=net-10.0`
