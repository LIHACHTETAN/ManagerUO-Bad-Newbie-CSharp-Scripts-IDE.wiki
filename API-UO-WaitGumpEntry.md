# UO.WaitGumpEntry

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.WaitGumpEntry(object? arg0, object? arg1);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Меняет до трёх полей textentry у текущего gump.

## Параметры

- `index` — Integer ID элемента либо нулевой индекс, как у SetGump. Аргументы идут парами: selector, value.
- `index2` — Integer ID элемента либо нулевой индекс, как у SetGump. Аргументы идут парами: selector, value.
- `index3` — Integer ID элемента либо нулевой индекс, как у SetGump. Аргументы идут парами: selector, value.
- `state` — Значение поля через ToString. Checkbox включает "checked"/"true"/ненулевое число; textentry принимает текст.
- `text` — Значение поля через ToString. Checkbox включает "checked"/"true"/ненулевое число; textentry принимает текст.
- `state2` — Значение поля через ToString. Checkbox включает "checked"/"true"/ненулевое число; textentry принимает текст.
- `text2` — Значение поля через ToString. Checkbox включает "checked"/"true"/ненулевое число; textentry принимает текст.
- `state3` — Значение поля через ToString. Checkbox включает "checked"/"true"/ненулевое число; textentry принимает текст.
- `text3` — Значение поля через ToString. Checkbox включает "checked"/"true"/ненулевое число; textentry принимает текст.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias проходит аргументы по парам и для каждой вызывает SetGumpValue(-1, "textentry", selector, value). Все зарегистрированные формы — 2, 4 или 6 аргументов.
- Название Wait не означает ожидание: здесь нет блокировки и нет очереди для будущего gump. При отсутствии поля выводится ошибка. Ответ кнопкой не отправляется.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
