[Українська](CSharp-Using-System-IO-MemoryMappedFiles) · [Русский](RU-CSharp-Using-System-IO-MemoryMappedFiles) · [English](EN-CSharp-Using-System-IO-MemoryMappedFiles) · [Deutsch](DE-CSharp-Using-System-IO-MemoryMappedFiles) · [Français](FR-CSharp-Using-System-IO-MemoryMappedFiles) · [Italiano](IT-CSharp-Using-System-IO-MemoryMappedFiles) · [Español](ES-CSharp-Using-System-IO-MemoryMappedFiles) · [繁體中文](ZH-TW-CSharp-Using-System-IO-MemoryMappedFiles) · [日本語](JA-CSharp-Using-System-IO-MemoryMappedFiles) · [한국어](KO-CSharp-Using-System-IO-MemoryMappedFiles)

# `using System.IO.MemoryMappedFiles;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Відображення ділянок файлу в пам’ять для доступу за зміщенням.

Основний тип `MemoryMappedFile`.

## Коли використовувати

Для повторного читання полів бінарного файлу за відомими зміщеннями створіть представлення карти пам’яті та перевіряйте межі перед операцією.

## Підключення в рушії

- Явна директива `using System.IO.MemoryMappedFiles;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.IO.MemoryMappedFiles.dll`
- Збірка перенаправляє типи до іншої DLL `System.IO.MemoryMappedFiles.dll`

## Мінімальний приклад · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

## Дивіться також

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
