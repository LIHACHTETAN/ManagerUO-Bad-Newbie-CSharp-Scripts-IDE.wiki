[Українська](API-UO-FollowAccuracyZ) · [Русский](RU-API-UO-FollowAccuracyZ) · [English](EN-API-UO-FollowAccuracyZ) · [Deutsch](DE-API-UO-FollowAccuracyZ) · [Français](FR-API-UO-FollowAccuracyZ) · [Italiano](IT-API-UO-FollowAccuracyZ) · [Español](ES-API-UO-FollowAccuracyZ) · [繁體中文](ZH-TW-API-UO-FollowAccuracyZ) · [日本語](JA-API-UO-FollowAccuracyZ) · [한국어](KO-API-UO-FollowAccuracyZ)

# UO.FollowAccuracyZ

[UO API](Runtime-API-Alphabetical-Index) · [UO.Follow](UO-Topic-movement#uo-follow)

Читає або задає максимальну різницю висоти Z для `Follow` за ID персонажа чи моба.

Доступно починаючи з V65.0.6.

```csharp
int UO.FollowAccuracyZ();
int UO.FollowAccuracyZ(int accuracyZ);
```

## Параметри

- `accuracyZ` — Ціле число від `0` до `255`. Значення `0` вимагає однакової висоти. Початкове значення — `16`.

## Повернене значення

Без аргументів команда читає допуск. Виклик з аргументом задає допуск і повертає встановлене значення.

## Поведінка

Допуск використовується під час наступних запусків `Follow` за ID у цьому виконанні скрипту. Маршрут, який уже запущено, зберігає свій допуск. Для `Follow` за координатами числова Z означає точну висоту, а `"all"` дозволяє будь-яку прохідну висоту. Параметр `distance` і далі визначає допуск по X/Y.

Щоб застосувати новий допуск до поточної цілі, після зміни викличте `UO.Follow(serial, distance, running)` один раз для того самого ID. Значення поза діапазоном `0`–`255` спричиняє помилку скрипту. Попередній допуск зберігається.

## Приклади

```csharp
// Read and temporarily set the maximum Z difference for Follow by ID.
int savedAccuracyZ = UO.FollowAccuracyZ();
try
{
    UO.Print($"FollowAccuracyZ = {UO.FollowAccuracyZ(5)}");
}
finally
{
    UO.FollowAccuracyZ(savedAccuracyZ);
}
```

Щоб запустити `Follow` із допуском Z = 5, спочатку виберіть персонажа чи моба, за яким потрібно йти.

```csharp
int serial = UO.LastTarget();
if (serial != 0)
{
    UO.FollowAccuracyZ(5);
    UO.Print($"Follow = {UO.Follow(serial, 1, true)}");
}
```

[UO.Follow](UO-Topic-movement#uo-follow) · [UO.FollowState](API-UO-FollowState)
