# Books

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Чтение и изменение игровых книг: заголовок, страницы и текст. Допустимые номера страниц и эффект записи смотрите в карточке.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Read Page | [UO.BookGetPageText](API-UO-BookGetPageText) |
| Set Page | [UO.BookSetPageText](API-UO-BookSetPageText) |
| Set Header | [UO.BookSetHeader](API-UO-BookSetHeader) |
| Set Text | [UO.BookSetText](API-UO-BookSetText) |
| Clear Text | [UO.BookClearText](API-UO-BookClearText) |


<a id="все-команды-темы"></a>
## Все команды темы


### Book Pages


[UO.BookGetPageText](API-UO-BookGetPageText) · [UO.BookSetPageText](API-UO-BookSetPageText) · [UO.BookSetHeader](API-UO-BookSetHeader) · [UO.BookSetText](API-UO-BookSetText) · [UO.BookClearText](API-UO-BookClearText)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.BookGetPageText

[Полная карточка: параметры, возврат и разбор](API-UO-BookGetPageText)

```vb
SUB Main()
    VAR page1 = UO.BookGetPageText(1)
    UO.Print(page1)
END SUB
```

### UO.BookSetPageText

[Полная карточка: параметры, возврат и разбор](API-UO-BookSetPageText)

```vb
SUB Main()
    UO.BookSetPageText(1, 'Line one' + Chr(10) + 'Line two')
END SUB
```
