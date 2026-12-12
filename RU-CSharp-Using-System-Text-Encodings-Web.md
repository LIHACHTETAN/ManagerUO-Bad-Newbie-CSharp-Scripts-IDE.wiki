[Українська](CSharp-Using-System-Text-Encodings-Web) · [Русский](RU-CSharp-Using-System-Text-Encodings-Web) · [English](EN-CSharp-Using-System-Text-Encodings-Web) · [Deutsch](DE-CSharp-Using-System-Text-Encodings-Web) · [Français](FR-CSharp-Using-System-Text-Encodings-Web) · [Italiano](IT-CSharp-Using-System-Text-Encodings-Web) · [Español](ES-CSharp-Using-System-Text-Encodings-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Encodings-Web) · [日本語](JA-CSharp-Using-System-Text-Encodings-Web) · [한국어](KO-CSharp-Using-System-Text-Encodings-Web)

# `using System.Text.Encodings.Web;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Экранирование текста для HTML, JavaScript и адресов URL.

Основной тип `HtmlEncoder`.

## Когда использовать

Пропускайте обычный текст через `HtmlEncoder`, когда выводите его в HTML и символы наподобие `<` должны остаться видимым текстом.

## Подключение в движке

- Явная директива `using System.Text.Encodings.Web;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Text.Encodings.Web.dll`

## Короткий пример · .cs

```csharp
using System.Text.Encodings.Web;

System.Console.WriteLine(typeof(HtmlEncoder).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text.Encodings.Web;
using System;

Console.WriteLine(HtmlEncoder.Default.Encode("<tag>"));
```

## См. также

- [Microsoft Learn · System.Text.Encodings.Web](https://learn.microsoft.com/dotnet/api/system.text.encodings.web?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
