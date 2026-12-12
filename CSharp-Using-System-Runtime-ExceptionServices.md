[Українська](CSharp-Using-System-Runtime-ExceptionServices) · [Русский](RU-CSharp-Using-System-Runtime-ExceptionServices) · [English](EN-CSharp-Using-System-Runtime-ExceptionServices) · [Deutsch](DE-CSharp-Using-System-Runtime-ExceptionServices) · [Français](FR-CSharp-Using-System-Runtime-ExceptionServices) · [Italiano](IT-CSharp-Using-System-Runtime-ExceptionServices) · [Español](ES-CSharp-Using-System-Runtime-ExceptionServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-ExceptionServices) · [日本語](JA-CSharp-Using-System-Runtime-ExceptionServices) · [한국어](KO-CSharp-Using-System-Runtime-ExceptionServices)

# `using System.Runtime.ExceptionServices;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Перенесення винятку зі збереженням відомостей про виникнення.

Основний тип `ExceptionDispatchInfo`.

## Коли використовувати

Використовуйте `ExceptionDispatchInfo.Capture`, коли виняток потрібно зберегти для подальшого повторного викидання зі збереженням початкового стека.

## Підключення в рушії

- Явна директива `using System.Runtime.ExceptionServices;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Мінімальний приклад · .cs

```csharp
using System.Runtime.ExceptionServices;

System.Console.WriteLine(typeof(ExceptionDispatchInfo).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.ExceptionServices;
using System;

try { throw new InvalidOperationException("example"); }
catch (Exception error)
{
    var captured = ExceptionDispatchInfo.Capture(error);
    Console.WriteLine(captured.SourceException.Message);
}
```

## Дивіться також

- [Microsoft Learn · System.Runtime.ExceptionServices](https://learn.microsoft.com/dotnet/api/system.runtime.exceptionservices?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
