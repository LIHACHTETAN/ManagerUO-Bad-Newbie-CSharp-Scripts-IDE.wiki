# UO.Hex2Int

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
int UO.Hex2Int(object? arg0);
```

Преобразует числовое значение или числовой текст в Integer.

## Параметры

- `value` — Integer, Decimal, decimal-текст либо hex-текст с 0x. Пробелы по краям и знак допускаются. Строки алиасов "self"/"lasttarget" здесь не разрешаются.

## Возвращает

Integer с 32 битами; hex 0xFFFFFFFF даёт -1. Decimal усекается к нулю с проверкой диапазона. Array и Unit в NumberConversions.ToInt дают 0.

## Поведение

- Несмотря на имя, принимается десятичный текст. Неверный текст даёт FormatException, неподдерживаемый тип — InvalidCastException; переполнение Decimal — ошибку преобразования.
- Обратное форматирование — UO.Int2Hex. Преобразование не доказывает существование объекта.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
