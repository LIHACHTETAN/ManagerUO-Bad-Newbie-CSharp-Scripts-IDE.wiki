# UO.Specmove

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.Specmove(object? arg0);
void UO.Specmove(object? arg0, object? arg1);
```

Передаёт один запрос шага напрямую bridge.

## Параметры

- `direction` — Integer; direction & 7 даёт 0..7 N,NE,E,SE,S,SW,W,NW.
- `running` — Необязательный Integer Boolean: 0/отсутствие — ходьба, ненулевое — бег.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает bridge.Step(direction & 7, running != 0) и отбрасывает весь код результата 0/2/3/4/5/7; наружу возвращается Unit. Это один шаг/поворот, не маршрут. Ожидание внутри Step до 10000 мс сохраняется, но скрипт не получает код подтверждения, отказа или тайм-аута.
- Ветка не выполняет runtime-условия MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor из UO.Step. Сам bridge/Player.Walk и сервер всё равно проверяют движение.
- QueueStep на игровом потоке проверяет игрока, соединение, направление, очередь, темп и локальную проходимость. Перед Player.Walk каждый вызов отдельно фиксирует поколения Confirm/Deny своего sequence и Walker; затем возвращает Result вместе с этим снимком. Step и ожидающий StepControlled проверяют только эту сохранённую пару, а не общие поля следующего запроса; замена игрока/Walker прекращает ожидание общим отказом. Подтверждение другой очередной команды не подтверждает этот шаг. Поворот без перемещения остаётся отдельным случаем.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
