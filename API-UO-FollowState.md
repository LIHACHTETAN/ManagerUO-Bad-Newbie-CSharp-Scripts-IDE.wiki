[Українська](API-UO-FollowState) · [Русский](RU-API-UO-FollowState) · [English](EN-API-UO-FollowState) · [Deutsch](DE-API-UO-FollowState) · [Français](FR-API-UO-FollowState) · [Italiano](IT-API-UO-FollowState) · [Español](ES-API-UO-FollowState) · [繁體中文](ZH-TW-API-UO-FollowState) · [日本語](JA-API-UO-FollowState) · [한국어](KO-API-UO-FollowState)

# UO.FollowState

[Код і призначення внутрішніх функцій](Runtime-Movement-Internals#follow-state)

[UO API](Runtime-API-Alphabetical-Index) · [UO.Follow](UO-Topic-movement#uo-follow)

Читає стан `UO.Follow` поточного запуску скрипту. Виклик лише повертає стан маршруту.

## Сигнатура C#

```csharp
int UO.FollowState();
```

## Параметри

Команда викликається без аргументів.

## Повернене значення

- `0` — У поточного запуску немає активного `Follow`.
- `1` — `Follow` активний. Рушій може прокладати шлях, рухатися або чекати на продовження руху.
- `2` — Рушій обходить невидиму перешкоду на цьому маршруті.

Під час перебудови маршруту після 2 секунд готовності без додавання кроку до вихідної черги стан залишається `1`. Стан `2` означає обхід невидимої перешкоди.

Після стану `0` перевірте координати окремо, якщо скрипту важливо знати, чи персонаж дістався точки.

## Самостійні C#-скрипти

Перші два приклади можна зберегти окремими файлами `.csx` і запустити в IDE.

### 1. Прочитати поточний стан

```csharp
UO.Print("FollowState = " + UO.FollowState());
```

### 2. Запустити маршрут і відстежити обхід

Підставте координати на своїй карті. Скрипт один раз запускає `Follow`, читає стан і повідомляє про початок обходу.

```csharp
if (UO.Follow(1430, 1660, "all", 1, false) == 0)
{
    UO.Print("Маршрут не прийнято");
    return;
}

int previous = 0;
for (int state = UO.FollowState(); state != 0; state = UO.FollowState())
{
    if (state == 2 && previous != 2)
        UO.Print("Обхід перешкоди");

    previous = state;
    UO.Wait(100);
}

UO.Print("Рух Follow завершився");
```

### 3. Зупинити активний маршрут

Додайте цей фрагмент у той самий запуск скрипту, який створив маршрут. Спочатку він перевіряє наявність свого `Follow`, потім зупиняє маршрут.

```csharp
if (UO.FollowState() != 0)
    UO.Follow(0);
```

## Пов’язані команди

- [UO.Follow](UO-Topic-movement#uo-follow)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реалізація команди

Фрагмент вихідного коду `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.FollowState", 0,
                _ => new InjectionValue(bridge is IApiFollowStateBridge follow ? follow.FollowState() : 0),
                Array.Empty<string>(),
                new[] { "BRIDGE CONTRACT -> IApiFollowStateBridge.FollowState",
                    "RESULT -> 0 if no owned follow is active, 1 while active, 2 during hidden obstacle recovery" },
                InjectionValueKind.Integer));
```

- **Викликає або використовує** · [`ClassicUOInjectionApiBridge.FollowState`](Runtime-Movement-Internals#follow-bridge) → [`BadNewbieInjectionManager.GetFollowState`](Runtime-Movement-Internals#follow-manager) → [`NativeFollowController.GetState`](Runtime-Movement-Internals#follow-state)

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
