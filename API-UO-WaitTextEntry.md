# UO.WaitTextEntry

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.WaitTextEntry(object? arg0);
```

Пытается записать текст в textentry текущего gump.

## Параметры

- `Value` — Текст через ToString; сохраняется как передан.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteClientApiCompatibility вызывает SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не является обычным нулевым индексом: запись возможна только если существующее поле сопоставляется с таким ID в реализации gump.
- Не ждёт будущий gump, не открывает prompt и не регистрирует hook. Если подходящего поля нет, SetGumpValue выводит сообщение. Для известного поля используйте SetGump с явным ID/индексом.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
