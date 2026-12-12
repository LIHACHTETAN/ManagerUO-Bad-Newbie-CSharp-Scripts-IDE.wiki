[Українська](CSharp-Using-System-Reflection-Metadata) · [Русский](RU-CSharp-Using-System-Reflection-Metadata) · [English](EN-CSharp-Using-System-Reflection-Metadata) · [Deutsch](DE-CSharp-Using-System-Reflection-Metadata) · [Français](FR-CSharp-Using-System-Reflection-Metadata) · [Italiano](IT-CSharp-Using-System-Reflection-Metadata) · [Español](ES-CSharp-Using-System-Reflection-Metadata) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Metadata) · [日本語](JA-CSharp-Using-System-Reflection-Metadata) · [한국어](KO-CSharp-Using-System-Reflection-Metadata)

# `using System.Reflection.Metadata;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Чтение и создание метаданных без запуска целевой сборки.

Основной тип `BlobBuilder`.

## Когда использовать

Используйте `BlobBuilder`, когда инструмент анализа сборок должен собрать точную последовательность байтов для блока метаданных.

## Подключение в движке

- Явная директива `using System.Reflection.Metadata;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Reflection.Metadata.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Reflection.Metadata;

System.Console.WriteLine(typeof(BlobBuilder).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Reflection.Metadata;
using System;

var blob = new BlobBuilder();
blob.WriteByte(42);
Console.WriteLine(blob.Count);
```

## См. также

- [Microsoft Learn · System.Reflection.Metadata](https://learn.microsoft.com/dotnet/api/system.reflection.metadata?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
