# UO.ReadStaticsXY

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.ReadStaticsXY(object? arg0, object? arg1, object? arg2);
```

Читает плоские static-записи текущей карты в клетке.

## Параметры

- `X` — Integer мировые координаты клетки.
- `Y` — Integer мировые координаты клетки.
- `WorldNum` — Integer номер текущей карты. Другая карта не подгружается и даёт пустой массив.

## Возвращает

Array Integer, тройки [graphic, Z, hue, graphic, Z, hue, ...]. Отсутствие карты/несовпадение WorldNum — пустой массив.

## Поведение

- Bridge.GetStaticTiles включает Static, Multi и Item из TNext-цепочки клетки; Land исключён. Это не Pascal-запись и не массив вложенных трёхэлементных записей.
- Количество записей = GetArrayLength(result)/3. Читаются только загруженные данные; нет запросов неизвестной геометрии серверу.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
