[Українська](CSharp-Using-System-Runtime-InteropServices-Java) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Java) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Java) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Java) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Java) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Java) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Java) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Java) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Java) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Java)

# `using System.Runtime.InteropServices.Java;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Інфраструктура CLR для взаємодії з Java.

Основний тип `JavaMarshal`.

## Коли використовувати

Вивчайте `JavaMarshal` у платформному коді, коли адаптер має передавати значення між .NET і Java та цільовий рантайм підтримує цей міст.

## Підключення в рушії

- Явна директива `using System.Runtime.InteropServices.Java;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

## Мінімальний приклад · .cs

```csharp
using System.Runtime.InteropServices.Java;

System.Console.WriteLine(typeof(JavaMarshal).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.InteropServices.Java;
using System;

Console.WriteLine(typeof(JavaMarshal).Assembly.GetName().Name);
```

## Дивіться також

- [Microsoft Learn · System.Runtime.InteropServices.Java](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.java?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
