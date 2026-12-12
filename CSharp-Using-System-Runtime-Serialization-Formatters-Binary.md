[Українська](CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters-Binary)

# `using System.Runtime.Serialization.Formatters.Binary;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Застарілий BinaryFormatter, важливий під час міграції старого коду.

Основний тип `BinaryFormatter`.

## Коли використовувати

Згадки про `BinaryFormatter` шукайте під час міграції старого формату та плануйте заміну на підтримувану серіалізацію зі схемою.

У .NET 10 штатні методи серіалізації BinaryFormatter завершуються PlatformNotSupportedException.

## Підключення в рушії

- Явна директива `using System.Runtime.Serialization.Formatters.Binary;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Runtime.Serialization.Formatters.dll`
- Збірка перенаправляє типи до іншої DLL `System.Runtime.Serialization.Formatters.dll`

## Мінімальний приклад · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

## Дивіться також

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
