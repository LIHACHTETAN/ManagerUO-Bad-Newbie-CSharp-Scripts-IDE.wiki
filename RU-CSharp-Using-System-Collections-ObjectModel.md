[Українська](CSharp-Using-System-Collections-ObjectModel) · [Русский](RU-CSharp-Using-System-Collections-ObjectModel) · [English](EN-CSharp-Using-System-Collections-ObjectModel) · [Deutsch](DE-CSharp-Using-System-Collections-ObjectModel) · [Français](FR-CSharp-Using-System-Collections-ObjectModel) · [Italiano](IT-CSharp-Using-System-Collections-ObjectModel) · [Español](ES-CSharp-Using-System-Collections-ObjectModel) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-ObjectModel) · [日本語](JA-CSharp-Using-System-Collections-ObjectModel) · [한국어](KO-CSharp-Using-System-Collections-ObjectModel)

# `using System.Collections.ObjectModel;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Обёртки коллекций, в том числе уведомляющие об изменении списка.

Основной тип `ObservableCollection<T>`.

## Когда использовать

Привязка изменяемого списка к интерфейсу и наблюдение за добавлениями.

## Подключение в движке

- Явная директива `using System.Collections.ObjectModel;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.Collections.ObjectModel;

System.Console.WriteLine(typeof(ObservableCollection<int>).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Collections.ObjectModel;

var lines = new ObservableCollection<string>();
lines.CollectionChanged += (_, change) => Console.WriteLine(change.Action);
lines.Add("Ready");
```

## См. также

- [Microsoft Learn · System.Collections.ObjectModel](https://learn.microsoft.com/dotnet/api/system.collections.objectmodel?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel?view=net-10.0`
