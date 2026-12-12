[Українська](CSharp-Using-System-Text-Encodings-Web) · [Русский](RU-CSharp-Using-System-Text-Encodings-Web) · [English](EN-CSharp-Using-System-Text-Encodings-Web) · [Deutsch](DE-CSharp-Using-System-Text-Encodings-Web) · [Français](FR-CSharp-Using-System-Text-Encodings-Web) · [Italiano](IT-CSharp-Using-System-Text-Encodings-Web) · [Español](ES-CSharp-Using-System-Text-Encodings-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Encodings-Web) · [日本語](JA-CSharp-Using-System-Text-Encodings-Web) · [한국어](KO-CSharp-Using-System-Text-Encodings-Web)

# `using System.Text.Encodings.Web;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Екранування тексту для HTML, JavaScript й адрес URL.

Основний тип `HtmlEncoder`.

## Коли використовувати

Пропускайте звичайний текст через `HtmlEncoder`, коли виводите його в HTML і символи на кшталт `<` мають залишитися видимим текстом.

## Підключення в рушії

- Явна директива `using System.Text.Encodings.Web;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Text.Encodings.Web.dll`

## Мінімальний приклад · .cs

```csharp
using System.Text.Encodings.Web;

System.Console.WriteLine(typeof(HtmlEncoder).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text.Encodings.Web;
using System;

Console.WriteLine(HtmlEncoder.Default.Encode("<tag>"));
```

## Дивіться також

- [Microsoft Learn · System.Text.Encodings.Web](https://learn.microsoft.com/dotnet/api/system.text.encodings.web?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
