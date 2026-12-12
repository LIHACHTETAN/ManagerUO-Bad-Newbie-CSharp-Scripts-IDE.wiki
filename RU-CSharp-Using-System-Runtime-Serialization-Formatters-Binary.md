[Українська](CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters-Binary)

# `using System.Runtime.Serialization.Formatters.Binary;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Устаревший BinaryFormatter, важный при миграции старого кода.

Основной тип `BinaryFormatter`.

## Когда использовать

Ищите упоминания `BinaryFormatter` при миграции старого формата и планируйте замену на поддерживаемую сериализацию со схемой.

В .NET 10 штатные методы сериализации BinaryFormatter завершаются PlatformNotSupportedException.

## Подключение в движке

- Явная директива `using System.Runtime.Serialization.Formatters.Binary;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Runtime.Serialization.Formatters.dll`
- Сборка перенаправляет типы в другую DLL `System.Runtime.Serialization.Formatters.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

## См. также

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
