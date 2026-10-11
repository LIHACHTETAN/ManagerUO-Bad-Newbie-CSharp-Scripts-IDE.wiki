# UO.Set

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.Set(object? arg0, object? arg1);
```

Меняет одну из трёх legacy-настроек.

## Параметры

- `name` — Строка без учёта регистра: "finddistance", "grabdelay" либо "equipfordress". Неизвестное имя молча игнорируется.
- `value` — Integer либо decimal/0x-текст. Для строковой формы TryStr2Int; неверный текст превращается в 0, не ошибку.
- `valueStr` — Integer либо decimal/0x-текст. Для строковой формы TryStr2Int; неверный текст превращается в 0, не ошибку.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- finddistance вызывает bridge.SetFindDistance, grabdelay — bridge.SetGrabDelay, equipfordress присваивает state.UseEquipForDress. Это три отдельных настройки; универсального setter произвольных свойств нет.
- Строковое значение сначала преобразуется TryStr2Int с fallback=0. Поэтому опечатка может записать 0 в распознанную настройку. Сам Set не ищет предметы и не переодевает.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
