# UO.HighJournal

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.HighJournal();
```

Возвращает максимальный доступный индекс журнала.

## Параметры

Параметров нет.

## Возвращает


## Поведение

- Новые сообщения и очистка изменяют границы. Здесь действует порядок Journal(0) от новой записи к старой.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
