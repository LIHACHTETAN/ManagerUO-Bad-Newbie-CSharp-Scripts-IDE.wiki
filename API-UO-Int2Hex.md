# UO.Int2Hex

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
string UO.Int2Hex(object? arg0);
```

Форматирует Integer как hexadecimal serial-строку.

## Параметры

- `value` — Integer либо числовой/hex-текст; Decimal усекается к нулю с проверкой переполнения. Не выполняется поиск алиаса объекта.

## Возвращает

String "0xXXXXXXXX": восемь hex-цифр, все 32 бита Integer. Отрицательное значение представлено в дополнительном коде.

## Поведение

- NumberConversions.ToInt выполняет преобразование, затем ToHex использует формат X8. Например -1 даёт "0xFFFFFFFF". Неверный числовой текст вызывает ошибку; это не проверка существования serial.
- Для представления числа достаточно конвертации; наличие объекта проверяется UO.Exists отдельно.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
