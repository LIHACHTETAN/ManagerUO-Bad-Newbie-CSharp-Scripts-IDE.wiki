# UO.WaitingForMenu

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Ограниченно ждёт нужное количество появлений server menu.

## Параметры

- `delay` — Integer timeout в миллисекундах, отрицательный становится 0. Даже при 0 выполняется одна проверка.
- `delayValue` — Integer timeout в миллисекундах, отрицательный становится 0. Даже при 0 выполняется одна проверка.
- `menuCount` — Необязательное число появлений, минимум 1; по умолчанию 1. Это не число пунктов меню.
- `menuCountValue` — Необязательное число появлений, минимум 1; по умолчанию 1. Это не число пунктов меню.
- `blockMenu` — Необязательное ненулевое число закрывает menu, когда условие достигнуто; 0 оставляет его.
- `blockMenuValue` — Необязательное ненулевое число закрывает menu, когда условие достигнуто; 0 оставляет его.
- `menuName` — Необязательный точный заголовок с учётом регистра; пустой допускает любой.
- `menuNameValue` — Необязательный точный заголовок с учётом регистра; пустой допускает любой.
- `skillOrSerial` — Необязательный последний аргумент: TriggerWaitAction может сначала использовать навык по имени либо объект по serial. По умолчанию 0 — без действия.

## Возвращает

Integer Boolean: 1 — замечены минимум menuCount разных появлений и последнее имеет нужный заголовок; 0 — timeout. Существующее меню может засчитываться сразу.

## Поведение

- После TriggerWaitAction читает GetLastMenuIdentity; новое identity увеличивает счётчик. Пустое identity сбрасывает память предыдущего, поэтому то же меню после закрытия/переоткрытия может засчитаться снова.
- Граница count проверяется только при новом identity. При совпадении и blockMenu закрывает menu. Между проверками Wait до 25 ms; заголовок проверяется Ordinal, не substring.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
