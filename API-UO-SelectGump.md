# UO.SelectGump

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.SelectGump(object? arg0);
```

Выбирает существующий серверный gump для последующих обращений.

## Параметры

- `id` — Integer: сначала сопоставляется LocalSerial или ServerSerial, затем нулевой индекс в текущем списке gumps. Это не ID кнопки.
- `gumpId` — Integer: сначала сопоставляется LocalSerial или ServerSerial, затем нулевой индекс в текущем списке gumps. Это не ID кнопки.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge.SelectGump сохраняет _selectedServerGump. Если serial не совпал, принимает индекс 0..count-1. Не найден — выбранный gump становится null и выводится сообщение.
- Gump не открывается и ответ серверу не посылается. Индексы меняются при открытии/закрытии окон; для stable выбора используйте актуальный serial/id.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
