# UO.SetGump

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.SetGump(object? arg0, object? arg1, object? arg2);
void UO.SetGump(object? arg0, object? arg1, object? arg2, object? arg3);
```

Меняет поле существующего серверного gump.

## Параметры

- `gumpId` — Только форма с четырьмя аргументами: serial/id либо нулевой индекс gump. Форма с тремя использует -1 — выбранный/последний gump.
- `identifier` — Строка "checkbox", "radio" либо "textentry", регистр не важен. Неподдерживаемое имя не меняет поле.
- `key` — Integer: сначала LocalSerial/ID элемента, затем нулевой индекс среди элементов указанного вида. Нет элемента — сообщение об ошибке.
- `stateValue` — Для checkbox/radio: "checked", "true" без учёта регистра либо ненулевой распознанный Integer включает; другое выключает. Для textentry — весь текст через ToString.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- SetGumpValue вызывает TrySetGumpValue; при 0 выводит сообщение. Меняет локальное поле уже существующего gump и не регистрирует hook ожидания нового окна.
- Изменение checkbox/textentry не отправляет ответ серверу само по себе. Для ответа выбирайте кнопку через SendGumpSelect/WaitGump; радиокнопки обрабатываются отдельным видом.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
