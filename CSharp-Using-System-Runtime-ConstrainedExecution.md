[Українська](CSharp-Using-System-Runtime-ConstrainedExecution) · [Русский](RU-CSharp-Using-System-Runtime-ConstrainedExecution) · [English](EN-CSharp-Using-System-Runtime-ConstrainedExecution) · [Deutsch](DE-CSharp-Using-System-Runtime-ConstrainedExecution) · [Français](FR-CSharp-Using-System-Runtime-ConstrainedExecution) · [Italiano](IT-CSharp-Using-System-Runtime-ConstrainedExecution) · [Español](ES-CSharp-Using-System-Runtime-ConstrainedExecution) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-ConstrainedExecution) · [日本語](JA-CSharp-Using-System-Runtime-ConstrainedExecution) · [한국어](KO-CSharp-Using-System-Runtime-ConstrainedExecution)

# `using System.Runtime.ConstrainedExecution;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Застарілі контракти надійності й позначки обмеженого виконання.

Основний тип `Cer`.

## Коли використовувати

У коді сумісності переглядайте `Cer` і старі атрибути надійності під час перенесення бібліотеки з .NET Framework та перевіряйте гарантії цільового рантайму.

## Підключення в рушії

- Явна директива `using System.Runtime.ConstrainedExecution;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Мінімальний приклад · .cs

```csharp
using System.Runtime.ConstrainedExecution;

System.Console.WriteLine(typeof(Cer).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.ConstrainedExecution;
using System;

Console.WriteLine(Cer.Success);
```

## Дивіться також

- [Microsoft Learn · System.Runtime.ConstrainedExecution](https://learn.microsoft.com/dotnet/api/system.runtime.constrainedexecution?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
