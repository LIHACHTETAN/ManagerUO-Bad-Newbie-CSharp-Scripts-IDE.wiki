# UO.GetLandTileData

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.GetLandTileData(object? arg0);
```

Читает расширенную справочную запись земли из tiledata.

## Параметры

- `Tile` — Graphic/type записи, не serial и не индекс внутри клетки. Таблица земли выбрана самим именем команды.

## Возвращает

Array из 7 полей для допустимого graphic. Все поля Integer, кроме name (String):

- `[0] graphic` — graphic/type записи.
- `[1] flags` — младшие 32 бита флагов.
- `[2] name` — название из tiledata (String).
- `[3] texId` — ID текстуры земли.
- `[4] wet` — 1 если установлен wet, иначе 0.
- `[5] impassable` — 1 если impassable, иначе 0.
- `[6] noDiagonal` — 1 если noDiagonal, иначе 0.

Для недопустимого graphic справочные свойства отсутствуют: возвращается короткий массив `[переданный graphic, 0, ""]`. Проверяйте полную длину перед чтением свойств. Это не Pascal record и не список объектов.

## Поведение

- Команда читает tiledata и не требует предмета с этим graphic в мире. Флаги описывают ресурс; результат не заменяет полноценную проверку маршрута.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
