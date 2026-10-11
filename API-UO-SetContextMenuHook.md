# UO.SetContextMenuHook

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

Регистрирует одноразовый выбор пункта контекстного меню.

## Параметры

- `MenuID` — Serial объекта меню, приводится к uint; 0 подходит любому serial. Это не server gump ID.
- `EntryNumber` — Нулевой индекс пункта; отрицательное значение выключает ожидающий context hook. 0..GetArrayLength(UO.GetContextMenu())-1.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge передаёт данные _manager.SetContextMenuHook, где сохраняются _contextMenuSerial/_contextMenuEntry. Обработчик ProcessMenuHooks ждёт существующее подходящее context menu.
- Если SelectYokoItem успешен, поля очищаются до 0/-1. Меню не запрашивается этим setter: используйте RequestContextMenu отдельно. Сам вызов не блокирует и не подтверждает серверное действие.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
