[Українська](CSharp-Using-System-Runtime-InteropServices-Swift) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Swift) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Swift) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Swift) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Swift) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Swift) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Swift) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Swift) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Swift) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Swift)

# `using System.Runtime.InteropServices.Swift;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Значення для викликів за угодою Swift.

Основний тип `SwiftError`.

## Коли використовувати

Використовуйте `SwiftError` на межі Swift ABI, коли декларація нативної функції повинна представити спеціальний аргумент помилки Swift.

## Підключення в рушії

- Явна директива `using System.Runtime.InteropServices.Swift;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

## Мінімальний приклад · .cs

```csharp
using System.Runtime.InteropServices.Swift;

System.Console.WriteLine(typeof(SwiftError).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.InteropServices.Swift;
using System;

Console.WriteLine(typeof(SwiftError).IsValueType);
```

## Дивіться також

- [Microsoft Learn · System.Runtime.InteropServices.Swift](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.swift?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
