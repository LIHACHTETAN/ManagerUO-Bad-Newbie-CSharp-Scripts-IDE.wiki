# UO.DressSpeed

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? arg0);
```

Читает или задаёт паузу между операциями одевания/раздевания в текущем runtime. Помогает не отправлять серию действий слишком быстро для правил сервера.

## Параметры

- `value` — Необязательные миллисекунды. Без аргумента — чтение; с аргументом значение ограничивается 10..10000. Исходное значение runtime может быть 0, если задержка ещё не задавалась; записать 0 через эту команду нельзя.

## Возвращает

Без аргумента: Integer, текущие миллисекунды. С аргументом: Unit, возвращаемого значения нет; затем отдельно прочитайте UO.DressSpeed(). Это не Boolean.

## Поведение

- EquipItems/UnequipItems применяют DressSpeed после принятой операции перед следующим элементом; Disarm/Undress — после каждого занятого слоя. Снятие дополнительно соблюдает DropDelay при принятом переносе. Одноимённые настройки других runtime не меняются; ускорение не отменяет ограничения сервера.
- [UO.EquipItems](API-UO-EquipItems) · [UO.UnequipItems](API-UO-UnequipItems) · [UO.DressSpeed](API-UO-DressSpeed) · [UO.DropDelay](API-UO-DropDelay) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx)

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
