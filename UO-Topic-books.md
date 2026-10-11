[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# Книги

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Читання та зміна ігрових книг: заголовок, сторінки та текст. Допустимі номери сторінок та ефект запису дивіться у картці.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Read Page | [UO.BookGetPageText](API-UO-BookGetPageText) |
| Set Page | [UO.BookSetPageText](API-UO-BookSetPageText) |
| Set Header | [UO.BookSetHeader](API-UO-BookSetHeader) |
| Set Text | [UO.BookSetText](API-UO-BookSetText) |
| Clear Text | [UO.BookClearText](API-UO-BookClearText) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Сторінки книги

[UO.BookGetPageText](API-UO-BookGetPageText) · [UO.BookSetPageText](API-UO-BookSetPageText) · [UO.BookSetHeader](API-UO-BookSetHeader) · [UO.BookSetText](API-UO-BookSetText) · [UO.BookClearText](API-UO-BookClearText)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.BookGetPageText

[Параметри, результат та всі сценарії](API-UO-BookGetPageText)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[Параметри, результат та всі сценарії](API-UO-BookSetPageText)

```csharp
UO.BookSetPageText(2, "Camp A");
```
