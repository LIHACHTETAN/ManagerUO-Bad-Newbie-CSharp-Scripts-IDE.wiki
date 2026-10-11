[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# Книги

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Чтение и изменение игровых книг: заголовок, страницы и текст. Допустимые номера страниц и эффект записи смотрите в карточке.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Read Page | [UO.BookGetPageText](RU-API-UO-BookGetPageText) |
| Set Page | [UO.BookSetPageText](RU-API-UO-BookSetPageText) |
| Set Header | [UO.BookSetHeader](RU-API-UO-BookSetHeader) |
| Set Text | [UO.BookSetText](RU-API-UO-BookSetText) |
| Clear Text | [UO.BookClearText](RU-API-UO-BookClearText) |

<a id="все-команды-темы"></a>
## Все команды темы

### Страницы книги

[UO.BookGetPageText](RU-API-UO-BookGetPageText) · [UO.BookSetPageText](RU-API-UO-BookSetPageText) · [UO.BookSetHeader](RU-API-UO-BookSetHeader) · [UO.BookSetText](RU-API-UO-BookSetText) · [UO.BookClearText](RU-API-UO-BookClearText)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.BookGetPageText

[Параметры, результат и все сценарии](RU-API-UO-BookGetPageText)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[Параметры, результат и все сценарии](RU-API-UO-BookSetPageText)

```csharp
UO.BookSetPageText(2, "Camp A");
```
