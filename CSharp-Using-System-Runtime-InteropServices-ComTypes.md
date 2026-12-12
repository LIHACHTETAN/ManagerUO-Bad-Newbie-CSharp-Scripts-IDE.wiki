[Українська](CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [English](EN-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-ComTypes)

# `using System.Runtime.InteropServices.ComTypes;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

COM-інтерфейси й структури для взаємодії з Windows.

Основний тип `STATSTG`.

## Коли використовувати

Коли Windows-компонент повертає `IStream.Stat`, читайте розмір його потоку з `STATSTG.cbSize`.

## Підключення в рушії

- Явна директива `using System.Runtime.InteropServices.ComTypes;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`

## Мінімальний приклад · .cs

```csharp
using System.Runtime.InteropServices.ComTypes;

System.Console.WriteLine(typeof(STATSTG).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.InteropServices.ComTypes;
using System;

var storage = new STATSTG { cbSize = 128 };
Console.WriteLine(storage.cbSize);
```

## Дивіться також

- [Microsoft Learn · System.Runtime.InteropServices.ComTypes](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.comtypes?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
