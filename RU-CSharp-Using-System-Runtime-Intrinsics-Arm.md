[Українська](CSharp-Using-System-Runtime-Intrinsics-Arm) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-Arm) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-Arm) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-Arm) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-Arm) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-Arm)

# `using System.Runtime.Intrinsics.Arm;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Векторные инструкции и возможности ARM.

Основной тип `AdvSimd`.

## Когда использовать

Перед выполнением инструкций ARM Advanced SIMD выбирайте ветку по `AdvSimd.IsSupported` и оставляйте переносимый путь для остального оборудования.

## Подключение в движке

- Явная директива `using System.Runtime.Intrinsics.Arm;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.Intrinsics.Arm;

System.Console.WriteLine(typeof(AdvSimd).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Intrinsics.Arm;
using System;

Console.WriteLine(AdvSimd.IsSupported);
```

## См. также

- [Microsoft Learn · System.Runtime.Intrinsics.Arm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.arm?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
