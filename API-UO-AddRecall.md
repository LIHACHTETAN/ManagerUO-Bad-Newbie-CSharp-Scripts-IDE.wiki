# UO.AddRecall

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.AddRecall(object? arg0);
```


## Параметры

- `bookSerial` — значение-идентификатор, которое совместимый скрипт сохраняет как запись legacy-списка. Runtime сериализует переданное значение в строку.

## Возвращает

`Unit`. Вызов не возвращает результат и не подтверждает наличие книги.

## Поведение

- Значение добавляется в список `AddRecall` текущего состояния runtime. В ClassicUO этот compatibility-list сам не отправляет игровые команды и не имеет документированного публичного getter для чтения.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
