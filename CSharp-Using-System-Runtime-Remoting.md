[Українська](CSharp-Using-System-Runtime-Remoting) · [Русский](RU-CSharp-Using-System-Runtime-Remoting) · [English](EN-CSharp-Using-System-Runtime-Remoting) · [Deutsch](DE-CSharp-Using-System-Runtime-Remoting) · [Français](FR-CSharp-Using-System-Runtime-Remoting) · [Italiano](IT-CSharp-Using-System-Runtime-Remoting) · [Español](ES-CSharp-Using-System-Runtime-Remoting) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Remoting) · [日本語](JA-CSharp-Using-System-Runtime-Remoting) · [한국어](KO-CSharp-Using-System-Runtime-Remoting)

# `using System.Runtime.Remoting;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Сумісні типи старого .NET Remoting, зокрема ObjectHandle.

Основний тип `ObjectHandle`.

## Коли використовувати

Викликайте `ObjectHandle.Unwrap` лише в коді сумісності, де старий інтерфейс активації досі повертає обгорнуте значення.

## Підключення в рушії

- Явна директива `using System.Runtime.Remoting;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

## Мінімальний приклад · .cs

```csharp
using System.Runtime.Remoting;

System.Console.WriteLine(typeof(ObjectHandle).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Remoting;
using System;

var handle = new ObjectHandle("hello");
Console.WriteLine(handle.Unwrap());
```

## Дивіться також

- [Microsoft Learn · System.Runtime.Remoting](https://learn.microsoft.com/dotnet/api/system.runtime.remoting?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
