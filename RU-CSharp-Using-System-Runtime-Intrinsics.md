[Українська](CSharp-Using-System-Runtime-Intrinsics) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics) · [English](EN-CSharp-Using-System-Runtime-Intrinsics) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics)

# `using System.Runtime.Intrinsics;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Векторы фиксированной ширины для параллельной обработки данных.

Основной тип `Vector128`.

## Когда использовать

Берите `Vector128`, когда оптимизированный цикл обрабатывает несколько однотипных элементов за раз и выигрыш подтверждён замерами.

## Подключение в движке

- Явная директива `using System.Runtime.Intrinsics;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.Intrinsics;

System.Console.WriteLine(typeof(Vector128).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Intrinsics;
using System;

var vector = Vector128.Create(4);
Console.WriteLine(vector.GetElement(0));
```

## См. также

- [Microsoft Learn · System.Runtime.Intrinsics](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
