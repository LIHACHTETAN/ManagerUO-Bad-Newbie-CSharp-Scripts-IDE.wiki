[Українська](CSharp-Using-ClassicUO-Utility-Collections) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Collections) · [English](EN-CSharp-Using-ClassicUO-Utility-Collections) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Collections) · [Français](FR-CSharp-Using-ClassicUO-Utility-Collections) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Collections) · [Español](ES-CSharp-Using-ClassicUO-Utility-Collections) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Collections) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Collections) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Collections)

# `using ClassicUO.Utility.Collections;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Специализированные контейнеры клиента, включая двустороннюю очередь и списки из пула.

Основной тип `Deque<T>`.

## Когда использовать

Двусторонняя очередь полезна, если обслуживание идёт с обоих концов списка.

## Подключение в движке

- Явная директива `using ClassicUO.Utility.Collections;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Utility.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Utility.Collections;

System.Console.WriteLine(typeof(Deque<int>).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Utility.Collections;

var route = new Deque<int>(new[] { 12, 15 });
Console.WriteLine(route.Count);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
