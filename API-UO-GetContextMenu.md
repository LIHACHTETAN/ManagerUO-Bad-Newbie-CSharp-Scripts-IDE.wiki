# UO.GetContextMenu

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.GetContextMenu();
```

Читает строки пунктов текущей модели контекстного меню.

## Параметры

Параметров нет.

## Возвращает

Array строк из ServerMenus.Context.GetYokoItems(); при отсутствии модели — пустой массив.

## Поведение

- Не отправляет RequestContextMenu и не ждёт серверный ответ. Чтобы получить новое меню, сначала отдельно запросите его и дождитесь появления модели. ClearContextMenu удаляет модель после чтения.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
