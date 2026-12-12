[Українська](CSharp-Using-System-Runtime-InteropServices-Swift) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Swift) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Swift) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Swift) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Swift) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Swift) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Swift) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Swift) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Swift) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Swift)

# `using System.Runtime.InteropServices.Swift;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Значения для вызовов по соглашению Swift.

Основной тип `SwiftError`.

## Когда использовать

Используйте `SwiftError` на границе Swift ABI, когда объявление нативной функции должно представить специальный аргумент ошибки Swift.

## Подключение в движке

- Явная директива `using System.Runtime.InteropServices.Swift;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.InteropServices.Swift;

System.Console.WriteLine(typeof(SwiftError).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.InteropServices.Swift;
using System;

Console.WriteLine(typeof(SwiftError).IsValueType);
```

## См. также

- [Microsoft Learn · System.Runtime.InteropServices.Swift](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.swift?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
