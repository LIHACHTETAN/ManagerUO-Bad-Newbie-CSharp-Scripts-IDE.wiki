[Українська](CSharp-Using-System-Net-Mime) · [Русский](RU-CSharp-Using-System-Net-Mime) · [English](EN-CSharp-Using-System-Net-Mime) · [Deutsch](DE-CSharp-Using-System-Net-Mime) · [Français](FR-CSharp-Using-System-Net-Mime) · [Italiano](IT-CSharp-Using-System-Net-Mime) · [Español](ES-CSharp-Using-System-Net-Mime) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mime) · [日本語](JA-CSharp-Using-System-Net-Mime) · [한국어](KO-CSharp-Using-System-Net-Mime)

# `using System.Net.Mime;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

MIME-типы, параметры вложений и кодировки передачи.

Основной тип `ContentType`.

## Когда использовать

Используйте `ContentType`, чтобы разобрать MIME-тип текстовой части письма и хранить значение `charset` отдельно.

## Подключение в движке

- Явная директива `using System.Net.Mime;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Mail.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Mail.dll`

## Короткий пример · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

## См. также

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
