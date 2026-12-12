[Українська](CSharp-Using-System-Runtime-Intrinsics-X86) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-X86) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-X86) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-X86) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-X86) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-X86) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-X86) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-X86) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-X86) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-X86)

# `using System.Runtime.Intrinsics.X86;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Векторные команды и возможности x86 и x64.

Основной тип `Avx2`.

## Когда использовать

Проверяйте `Avx2.IsSupported`, когда цикл обработки данных имеет отдельную ускоренную реализацию AVX2 и переносимый вариант.

## Подключение в движке

- Явная директива `using System.Runtime.Intrinsics.X86;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.Intrinsics.X86;

System.Console.WriteLine(typeof(Avx2).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Intrinsics.X86;
using System;

Console.WriteLine(Avx2.IsSupported);
```

## См. также

- [Microsoft Learn · System.Runtime.Intrinsics.X86](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.x86?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
