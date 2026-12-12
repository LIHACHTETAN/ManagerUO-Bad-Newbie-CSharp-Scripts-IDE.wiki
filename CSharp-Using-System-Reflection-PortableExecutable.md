[Українська](CSharp-Using-System-Reflection-PortableExecutable) · [Русский](RU-CSharp-Using-System-Reflection-PortableExecutable) · [English](EN-CSharp-Using-System-Reflection-PortableExecutable) · [Deutsch](DE-CSharp-Using-System-Reflection-PortableExecutable) · [Français](FR-CSharp-Using-System-Reflection-PortableExecutable) · [Italiano](IT-CSharp-Using-System-Reflection-PortableExecutable) · [Español](ES-CSharp-Using-System-Reflection-PortableExecutable) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-PortableExecutable) · [日本語](JA-CSharp-Using-System-Reflection-PortableExecutable) · [한국어](KO-CSharp-Using-System-Reflection-PortableExecutable)

# `using System.Reflection.PortableExecutable;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Читання заголовків PE і CLR у EXE й DLL.

Основний тип `PEReader`.

## Коли використовувати

Для перевірки DLL на диску відкрийте її через `PEReader` і подивіться `HasMetadata` перед читанням таблиць .NET.

## Підключення в рушії

- Явна директива `using System.Reflection.PortableExecutable;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Reflection.Metadata.dll`

## Мінімальний приклад · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

## Дивіться також

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
