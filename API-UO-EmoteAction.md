# UO.EmoteAction

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.EmoteAction(object? arg0);
```

Отправляет строковое имя действия/анимации персонажа в GameActions.EmoteAction.

## Параметры

- `action` — Имя действия, например bow или salute; преобразуется в String. Распознавание действия выполняет GameActions.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Это действие персонажа, не печать фразы в журнал. Команда не возвращает подтверждение сервера и не ждёт анимации.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
