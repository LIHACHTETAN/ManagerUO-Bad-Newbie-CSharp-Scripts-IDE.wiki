[Українська](CSharp-Using-System) · [Русский](RU-CSharp-Using-System) · [English](EN-CSharp-Using-System) · [Deutsch](DE-CSharp-Using-System) · [Français](FR-CSharp-Using-System) · [Italiano](IT-CSharp-Using-System) · [Español](ES-CSharp-Using-System) · [繁體中文](ZH-TW-CSharp-Using-System) · [日本語](JA-CSharp-Using-System) · [한국어](KO-CSharp-Using-System)

# `using System;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Базові типи й операції для чисел, часу, винятків та звичайних значень.

Основний тип `DateTimeOffset`.

## Коли використовувати

Зберігання міток часу з явним зміщенням від UTC для журналів.

## Підключення в рушії

- Автоматично імпортується в .csx `using System;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.Console.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Private.Uri.dll`
- Збірка перенаправляє типи до іншої DLL `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.Configuration.ConfigurationManager.dll`, `System.Console.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Private.Uri.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`, `System.Threading.Thread.dll`

## Мінімальний приклад · .cs

```csharp
using System;

System.Console.WriteLine(typeof(DateTimeOffset).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;

var ready = new DateTimeOffset(2026, 11, 1, 8, 0, 0, TimeSpan.Zero);
Console.WriteLine(ready.AddMinutes(15).ToString("O"));
```

## Дивіться також

- [Microsoft Learn · System](https://learn.microsoft.com/dotnet/api/system?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system?view=net-10.0`
