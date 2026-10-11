# UO.AddGumpIgnoreByID

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.AddGumpIgnoreByID(object? arg0);
```

Добавляет числовой ID gump в локальный список исключений, используемый `UO.GetGumpInfo`.

## Параметры

- `ID` — числовой ID gump, который возвращает `UO.GetGumpInfo`.

## Возвращает

`Unit`. Добавление ID не закрывает окно и не подтверждает его обработку сервером.

## Поведение


[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
