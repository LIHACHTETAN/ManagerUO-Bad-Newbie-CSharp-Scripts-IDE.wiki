[Українська](CSharp-Using-System-IO-Packaging) · [Русский](RU-CSharp-Using-System-IO-Packaging) · [English](EN-CSharp-Using-System-IO-Packaging) · [Deutsch](DE-CSharp-Using-System-IO-Packaging) · [Français](FR-CSharp-Using-System-IO-Packaging) · [Italiano](IT-CSharp-Using-System-IO-Packaging) · [Español](ES-CSharp-Using-System-IO-Packaging) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Packaging) · [日本語](JA-CSharp-Using-System-IO-Packaging) · [한국어](KO-CSharp-Using-System-IO-Packaging)

# `using System.IO.Packaging;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Контейнери з частин і зв’язків, наприклад документи Open XML.

Основний тип `Package`.

## Коли використовувати

Використовуйте `Package`, коли документ Open XML складається з окремих частин і потрібно знайти або додати зв’язки між ними.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.IO.Packaging;`
- Збірки `System.IO.Packaging.dll`
- Збірка перенаправляє типи до іншої DLL `System.IO.Packaging.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

## Дивіться також

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
