# UO.MoveBoat

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

Запрашивает направление и скорость движения лодки.

## Параметры

- `Direction` — Integer, младшие 3 бита задают направление 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` — Integer, ограничивается до 0..255 и приводится к byte; 0 — запрос остановки. Код протокола, не скорость в клетках/секунду.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge.MoveBoat вызывает BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Текущая лодка и право управления определяются клиентом/сервером.
- Не перемещает персонажа по Pathfinder, не ждёт шага и не возвращает координаты лодки. Сервер может отклонить запрос.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
