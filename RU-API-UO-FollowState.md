[Українська](API-UO-FollowState) · [Русский](RU-API-UO-FollowState) · [English](EN-API-UO-FollowState) · [Deutsch](DE-API-UO-FollowState) · [Français](FR-API-UO-FollowState) · [Italiano](IT-API-UO-FollowState) · [Español](ES-API-UO-FollowState) · [繁體中文](ZH-TW-API-UO-FollowState) · [日本語](JA-API-UO-FollowState) · [한국어](KO-API-UO-FollowState)

# UO.FollowState

[UO API](RU-Runtime-API-Alphabetical-Index) · [UO.Follow](RU-UO-Topic-movement#uo-follow)

Читает состояние фонового маршрута `UO.Follow`, запущенного текущим экземпляром скрипта.

Доступно в Rev17 с обновлением движения.

## Сигнатура C#

```csharp
int UO.FollowState();
```

## Параметры

Команда вызывается без параметров.

## Результат

- `0` — У текущего запуска скрипта нет активного маршрута `Follow`.
- `1` — Маршрут активен. Клиент может строить путь, двигаться или ждать подтверждения шага.
- `2` — На текущем маршруте выполняется обход невидимого препятствия.

При перестроении маршрута после 2 секунд готовности без добавления шага в исходящую очередь сохраняется состояние `1`. Состояние `2` означает обход невидимого препятствия.

При результате `0` отдельно проверьте координаты персонажа и допустимое расстояние до точки, чтобы подтвердить прибытие.

## Примеры скриптов

Для движения укажите координаты точки на текущей карте.

### 1. Вывести текущее состояние

```csharp
UO.Print("FollowState = " + UO.FollowState());
```

### 2. Запустить маршрут и следить за состоянием

Один раз вызовите `UO.Follow` для выбранной точки и проверяйте `UO.FollowState()` до завершения маршрута.

```csharp
if (UO.Follow(1430, 1660, "all", 1, false) == 0)
{
    UO.Print("Не удалось запустить Follow.");
    return;
}

int previous = 0;
for (int state = UO.FollowState(); state != 0; state = UO.FollowState())
{
    if (state == 2 && previous != 2)
        UO.Print("Выполняется обход невидимого препятствия.");

    previous = state;
    UO.Wait(100);
}

UO.Print("Follow завершён.");
```

### 3. Остановить Follow

Вызовите `UO.Follow(0)`, чтобы остановить маршрут.

```csharp
if (UO.FollowState() != 0)
    UO.Follow(0);
```

## Связанные команды

- [UO.Follow](RU-UO-Topic-movement#uo-follow)
