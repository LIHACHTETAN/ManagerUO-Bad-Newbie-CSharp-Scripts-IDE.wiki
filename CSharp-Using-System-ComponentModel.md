[Українська](CSharp-Using-System-ComponentModel) · [Русский](RU-CSharp-Using-System-ComponentModel) · [English](EN-CSharp-Using-System-ComponentModel) · [Deutsch](DE-CSharp-Using-System-ComponentModel) · [Français](FR-CSharp-Using-System-ComponentModel) · [Italiano](IT-CSharp-Using-System-ComponentModel) · [Español](ES-CSharp-Using-System-ComponentModel) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel) · [日本語](JA-CSharp-Using-System-ComponentModel) · [한국어](KO-CSharp-Using-System-ComponentModel)

# `using System.ComponentModel;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Відомості про компоненти, описувачі властивостей і перетворювачі значень.

Основний тип `TypeDescriptor`.

## Коли використовувати

Перетворення значення з інтерфейсу через зареєстрований конвертер із явною культурою.

## Підключення в рушії

- Явна директива `using System.ComponentModel;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `Microsoft.Win32.Primitives.dll`, `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Мінімальний приклад · .cs

```csharp
using System.ComponentModel;

System.Console.WriteLine(typeof(TypeDescriptor).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.ComponentModel;

var converter = TypeDescriptor.GetConverter(typeof(int));
Console.WriteLine(converter.ConvertFromInvariantString("42"));
```

## Дивіться також

- [Microsoft Learn · System.ComponentModel](https://learn.microsoft.com/dotnet/api/system.componentmodel?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel?view=net-10.0`
