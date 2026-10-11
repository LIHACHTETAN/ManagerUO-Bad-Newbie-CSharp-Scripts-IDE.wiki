# UO.PartyCanLootMe

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.PartyCanLootMe(object? arg0);
```

Меняет разрешение участникам группы снимать вещи с трупа.

## Параметры

- `Value` — 0 выключает; любое ненулевое целое включает.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- PartyCanLoot локально задаёт Party.CanLoot и вызывает RequestPartyLootState(enabled). Ненулевой Value включает, 0 выключает. Сервер всё равно проверяет правила.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
