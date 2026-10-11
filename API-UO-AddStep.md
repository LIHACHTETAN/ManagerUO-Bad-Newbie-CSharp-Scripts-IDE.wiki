# UO.AddStep

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.AddStep(object? arg0);
```


## Параметры

- `directions` — значение, которое runtime преобразует в текст и добавляет в compatibility-список `AddStep`. Направление само по себе не интерпретируется.

## Возвращает

`Unit`. Вызов не возвращает значение и не подтверждает перемещение.

## Поведение

- Каждый вызов добавляет строковое представление аргумента в список `AddStep` текущего состояния runtime. Эта legacy-запись не отправляет команду движения и не имеет публичного getter в текущей реализации.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
