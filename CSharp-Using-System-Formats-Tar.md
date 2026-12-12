[Українська](CSharp-Using-System-Formats-Tar) · [Русский](RU-CSharp-Using-System-Formats-Tar) · [English](EN-CSharp-Using-System-Formats-Tar) · [Deutsch](DE-CSharp-Using-System-Formats-Tar) · [Français](FR-CSharp-Using-System-Formats-Tar) · [Italiano](IT-CSharp-Using-System-Formats-Tar) · [Español](ES-CSharp-Using-System-Formats-Tar) · [繁體中文](ZH-TW-CSharp-Using-System-Formats-Tar) · [日本語](JA-CSharp-Using-System-Formats-Tar) · [한국어](KO-CSharp-Using-System-Formats-Tar)

# `using System.Formats.Tar;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Читання й запис заголовків і вмісту архівів TAR.

Основний тип `TarWriter`.

## Коли використовувати

Створення невеликого архіву в пам’яті перед передаванням у сховище.

## Підключення в рушії

- Явна директива `using System.Formats.Tar;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Formats.Tar.dll`

## Мінімальний приклад · .cs

```csharp
using System.Formats.Tar;

System.Console.WriteLine(typeof(TarWriter).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Formats.Tar;

using var archive = new System.IO.MemoryStream();
using var data = new System.IO.MemoryStream("42"u8.ToArray());
using (var writer = new TarWriter(archive, leaveOpen: true))
    writer.WriteEntry(new PaxTarEntry(TarEntryType.RegularFile, "count.txt") { DataStream = data });
archive.Position = 0;
using var reader = new TarReader(archive);
Console.WriteLine(reader.GetNextEntry()!.Name);
```

## Дивіться також

- [Microsoft Learn · System.Formats.Tar](https://learn.microsoft.com/dotnet/api/system.formats.tar?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.tar?view=net-10.0`
