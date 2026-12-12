[Українська](CSharp-Using-System-Collections-Immutable) · [Русский](RU-CSharp-Using-System-Collections-Immutable) · [English](EN-CSharp-Using-System-Collections-Immutable) · [Deutsch](DE-CSharp-Using-System-Collections-Immutable) · [Français](FR-CSharp-Using-System-Collections-Immutable) · [Italiano](IT-CSharp-Using-System-Collections-Immutable) · [Español](ES-CSharp-Using-System-Collections-Immutable) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Immutable) · [日本語](JA-CSharp-Using-System-Collections-Immutable) · [한국어](KO-CSharp-Using-System-Collections-Immutable)

# `using System.Collections.Immutable;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Неизменяемые коллекции, возвращающие новое значение при изменении.

Основной тип `ImmutableArray<T>`.

## Когда использовать

Публикация снимка идентификаторов и создание следующего снимка без изменения первого.

## Подключение в движке

- Явная директива `using System.Collections.Immutable;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Collections.Immutable.dll`

## Короткий пример · .cs

```csharp
using System.Collections.Immutable;

System.Console.WriteLine(typeof(ImmutableArray<int>).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Collections.Immutable;

var before = ImmutableArray.Create(12, 18);
var after = before.Add(25);
Console.WriteLine($"{before.Length} -> {after.Length}");
```

## См. также

- [Microsoft Learn · System.Collections.Immutable](https://learn.microsoft.com/dotnet/api/system.collections.immutable?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable?view=net-10.0`
