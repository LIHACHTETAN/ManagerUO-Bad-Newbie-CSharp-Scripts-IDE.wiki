[Українська](CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [English](EN-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-ObjectiveC)

# `using System.Runtime.InteropServices.ObjectiveC;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Отслеживание объектов Objective-C на платформах Apple.

Основной тип `ObjectiveCTrackedTypeAttribute`.

## Когда использовать

Сверяйте `ObjectiveCTrackedTypeAttribute` в платформенном слое Apple, когда нужно проверить типы, которые рантайм отслеживает при взаимодействии с Objective-C.

## Подключение в движке

- Явная директива `using System.Runtime.InteropServices.ObjectiveC;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.InteropServices.ObjectiveC;

System.Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices.ObjectiveC;
using System;

Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

## См. также

- [Microsoft Learn · System.Runtime.InteropServices.ObjectiveC](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.objectivec?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
