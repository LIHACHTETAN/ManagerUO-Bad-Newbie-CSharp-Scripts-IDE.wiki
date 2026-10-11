# UO.PrivateGetTile

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Ищет первый graphic в заданном диапазоне в локальной клетке.

## Параметры

- `x` — Integer мировые координаты текущей карты.
- `y` — Integer мировые координаты текущей карты.
- `unknown` — Legacy-параметр Integer сохраняется в синтаксисе, но bridge его не использует.
- `minTile` — Integer включительные границы graphic. Порядок не меняется автоматически; minTile>maxTile не даёт совпадения.
- `maxTile` — Integer включительные границы graphic. Порядок не меняется автоматически; minTile>maxTile не даёт совпадения.

## Возвращает

String "0xXXXX" первого подходящего graphic; "0x0000" — нет совпадения или карта не загружена. Настоящий graphic=0 также имеет это представление.

## Поведение

- PrivateGetTile обходит TNext-цепочку всех объектов клетки в порядке карты и сравнивает graphic>=minTile && graphic<=maxTile. Не фильтрует только Static и не учитывает hue/высоту.
- Нет Pathfinder/серверного запроса. Для точной структурированной геометрии используйте GetWorldCell/ReadStaticsXY. Guard отсутствующей карты возвращает прежний no-match sentinel.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
