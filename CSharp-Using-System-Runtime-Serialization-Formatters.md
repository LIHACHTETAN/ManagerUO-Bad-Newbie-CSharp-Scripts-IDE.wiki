[Українська](CSharp-Using-System-Runtime-Serialization-Formatters) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters)

# `using System.Runtime.Serialization.Formatters;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Сумісні переліки старих форматерів.

Основний тип `TypeFilterLevel`.

## Коли використовувати

Трактуйте `TypeFilterLevel` як частину історичних налаштувань форматера під час міграції старих даних.

## Підключення в рушії

- Явна директива `using System.Runtime.Serialization.Formatters;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Runtime.Serialization.Formatters.dll`
- Збірка перенаправляє типи до іншої DLL `System.Runtime.Serialization.Formatters.dll`

## Мінімальний приклад · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## Дивіться також

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
