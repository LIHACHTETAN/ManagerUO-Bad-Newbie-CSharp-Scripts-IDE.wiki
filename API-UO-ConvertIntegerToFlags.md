# UO.ConvertIntegerToFlags

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.ConvertIntegerToFlags(object? arg0, object? arg1);
```

Разбирает числовую маску tile flags в массив имён перечисления TileFlag.

## Параметры

- `Group` — Integer: только 1 или 2 включают преобразование; любое другое значение даёт пустой массив.
- `Value` — Маска, которую Arg преобразует в знаковый 32-битный Integer, затем bridge приводит к ulong. Для высоких 64-битных флагов эта форма не сохраняет полную маску.

## Возвращает

Array строк с именами ненулевых TileFlag, чьи биты полностью присутствуют в маске. Маска 0 даёт пустой массив.

## Поведение

- Group 1 и 2 используют один и тот же Enum.GetValues<TileFlag>, а не разные каталоги. Это локальное преобразование маски; данные tiledata не запрашиваются.
- API-регистрация использует Any, но диспетчер Arg(1) передаёт int. Отрицательный int sign-extends при приведении к ulong. GetTileFlags также возвращает лишь младшие 32 бита как signed Integer: эта совместимая пара не предоставляет полный 64-битный контракт tiledata.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
