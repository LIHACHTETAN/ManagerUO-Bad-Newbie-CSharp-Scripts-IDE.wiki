# UO.moveHiddenObstacleRadius

[Код и назначение внутренних функций](RU-Runtime-Movement-Internals#hidden-radius)

[Українська](API-UO-moveHiddenObstacleRadius) · [English](EN-API-UO-moveHiddenObstacleRadius) · [Русский](RU-API-UO-moveHiddenObstacleRadius) · [Deutsch](DE-API-UO-moveHiddenObstacleRadius) · [Français](FR-API-UO-moveHiddenObstacleRadius) · [Italiano](IT-API-UO-moveHiddenObstacleRadius) · [Español](ES-API-UO-moveHiddenObstacleRadius) · [繁體中文](ZH-TW-API-UO-moveHiddenObstacleRadius) · [日本語](JA-API-UO-moveHiddenObstacleRadius) · [한국어](KO-API-UO-moveHiddenObstacleRadius)

```csharp
int UO.moveHiddenObstacleRadius();
int UO.moveHiddenObstacleRadius(int cells);
```

## Параметры

- `cells` — Целое положительное число клеток. Без аргументов команда читает радиус. Начальное значение — 10.

## Возвращает

int — Текущий радиус после вызова.

## Поведение

Задайте радиус перед началом движения. Отсчёт начинается с клетки, из которой сервер отклонил шаг. Движок учитывает границы карты. Команда меняет настройку текущего запуска.

## Внутренние вызовы

- `InjectionApiUO.Register` → `NumberConversions.ToInt` → `InjectionRuntimeState.MoveHiddenObstacleRadius`
- [`Pathfinder.GetHiddenRecoveryRadius(x, y)`](RU-Runtime-Movement-Internals#hidden-radius) ← `InjectionRuntimeState.MoveHiddenObstacleRadius`

[Вызовы движка и внутренние функции](RU-Runtime-Call-Flow)

## Примеры

### Прочитать и временно изменить радиус

```csharp
int previousRadius = UO.moveHiddenObstacleRadius();
try
{
    int radius = UO.moveHiddenObstacleRadius(30);
    UO.Print(radius.ToString());
    UO.MoveXY(1200, 930, true, 1, true);
}
finally
{
    UO.moveHiddenObstacleRadius(previousRadius);
}
```

[UO.MoveXY](RU-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](RU-UO-Topic-movement#uo-movexyz) · [UO.FollowState](RU-API-UO-FollowState)
