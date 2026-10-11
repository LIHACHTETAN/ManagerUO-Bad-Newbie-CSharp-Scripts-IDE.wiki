# UO.InfoColor

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.InfoColor();
void UO.InfoColor(object? arg0);
```

Печатает известный hue объекта.

## Параметры

- `object` — Необязательный serial/алиас. Без аргумента — bridge.LastTarget, не self.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias читает bridge.GetColor, форматирует 0x с X4 и выводит через SystemMessage. Для значения Integer используйте GetColor; результат этой команды не возвращает hue.
- Читается локальный цвет; неизвестный объект даёт значение GetColor по правилам bridge (обычно 0). Нулевой hue сам по себе не доказывает отсутствие объекта.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
