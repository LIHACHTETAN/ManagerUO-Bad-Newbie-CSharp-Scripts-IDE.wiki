# UO.MoveBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує напрямок та швидкість руху човна.

## Точний синтаксис

```text
UO.MoveBoat(Direction:Any, Speed:Any) -> Unit
```

## Параметри

- `Direction` — Integer, молодші 3 біта задають напрямок 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` — Integer, обмежується до 0..255 і приводиться до byte; 0 – запит зупинки. Код протоколу, не швидкість у клітинах/секунду.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge.MoveBoat викликає BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Поточний човен та право керування визначаються клієнтом/сервером.
- Не переміщає персонажа Pathfinder, не чекає кроку і не повертає координати човна. Сервер може відхилити запит.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Запитує напрямок та швидкість руху човна.

Bridge.MoveBoat викликає BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Поточний човен та право керування визначаються клієнтом/сервером.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. MoveBoat

Bridge.MoveBoat викликає BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Поточний човен та право керування визначаються клієнтом/сервером.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `MoveBoat`.

Не переміщає персонажа Pathfinder, не чекає кроку і не повертає координати човна. Сервер може відхилити запит.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує напрямок та швидкість руху човна.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запитує напрямок та швидкість руху човна.

    # Запитує напрямок та швидкість руху човна.
    UO.MoveBoat(0, 1)
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує напрямок та швидкість руху човна.

### Явний варіант

```vb
# Явний варіант
#
# Запитує напрямок та швидкість руху човна.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge.MoveBoat викликає BoatMovingManager.MoveRequest((Direction)(direction&7),
    # clamp (speed, 0, 255)). Поточний човен та право керування визначаються клієнтом/сервером.

    # Bridge.MoveBoat викликає BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Поточний човен та право керування визначаються клієнтом/сервером.
    UO.MoveBoat(2, 1)
    UO.Wait(500)
    UO.StopBoat()
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge.MoveBoat викликає BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Поточний човен та право керування визначаються клієнтом/сервером.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує напрямок та швидкість руху човна.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Не переміщає персонажа Pathfinder, не чекає кроку і не повертає координати човна. Сервер
    # може відхилити запит.

    # Не переміщає персонажа Pathfinder, не чекає кроку і не повертає координати човна. Сервер може відхилити запит.
    UO.MoveBoat(0, 0)
End Sub
```

**Пояснення параметрів і виконання:**

- Не переміщає персонажа Pathfinder, не чекає кроку і не повертає координати човна. Сервер може відхилити запит.

---

[ru](API-UO-MoveBoat) · [en](API-UO-MoveBoat-en) · [uk](API-UO-MoveBoat-uk) · [de](API-UO-MoveBoat-de) · [fr](API-UO-MoveBoat-fr) · [it](API-UO-MoveBoat-it) · [es](API-UO-MoveBoat-es) · [zh-tw](API-UO-MoveBoat-zh-tw) · [ja](API-UO-MoveBoat-ja) · [ko](API-UO-MoveBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
