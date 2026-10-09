# UO.Set

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Змінює одну із трьох legacy-налаштувань.

## Точний синтаксис

```text
UO.Set(name:String, value:Integer) -> Unit
UO.Set(name:String, valueStr:String) -> Unit
```

## Параметри

- `name` — Рядок без урахування регістру: "finddistance", "grabdelay" або "equipfordress". Невідоме ім'я мовчки ігнорується.
- `value` — Integer чи decimal/0x-текст. Для рядкової форми TryStr2Int; неправильний текст перетворюється на 0, не помилку.
- `valueStr` — Integer чи decimal/0x-текст. Для рядкової форми TryStr2Int; неправильний текст перетворюється на 0, не помилку.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- finddistance викликає bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress надає state.UseEquipForDress. Це три окремі налаштування; універсального setter довільних властивостей немає.
- Строкове значення спочатку перетворюється TryStr2Int з fallback=0. Тому помилка може записати 0 у розпізнане налаштування. Сам Set не шукає предметів і не перевдягає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. Set

Змінює одну із трьох legacy-налаштувань.

finddistance викликає bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress надає state.UseEquipForDress. Це три окремі налаштування; універсального setter довільних властивостей немає.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Set`.

#### 2. SetFindDistance

finddistance викликає bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress надає state.UseEquipForDress. Це три окремі налаштування; універсального setter довільних властивостей немає.

Строкове значення спочатку перетворюється TryStr2Int з fallback=0. Тому помилка може записати 0 у розпізнане налаштування. Сам Set не шукає предметів і не перевдягає.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetFindDistance`.

#### 3. SetGrabDelay

Строкове значення спочатку перетворюється TryStr2Int з fallback=0. Тому помилка може записати 0 у розпізнане налаштування. Сам Set не шукає предметів і не перевдягає.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetGrabDelay`.

Строкове значення спочатку перетворюється TryStr2Int з fallback=0. Тому помилка може записати 0 у розпізнане налаштування. Сам Set не шукає предметів і не перевдягає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Змінює одну із трьох legacy-налаштувань.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Змінює одну із трьох legacy-налаштувань.

    # Змінює одну із трьох legacy-налаштувань.
    UO.Set("finddistance", 10)
End Sub
```

**Пояснення параметрів і виконання:**

- Змінює одну із трьох legacy-налаштувань.

### Явний варіант

```vb
# Явний варіант
#
# Змінює одну із трьох legacy-налаштувань.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # finddistance викликає bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress
    # надає state.UseEquipForDress. Це три окремі налаштування; універсального setter
    # довільних властивостей немає.

    # finddistance викликає bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress надає state.UseEquipForDress. Це три окремі налаштування; універсального setter довільних властивостей немає.
    UO.Set("grabdelay", "250")
End Sub
```

**Пояснення параметрів і виконання:**

- finddistance викликає bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress надає state.UseEquipForDress. Це три окремі налаштування; універсального setter довільних властивостей немає.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Змінює одну із трьох legacy-налаштувань.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Строкове значення спочатку перетворюється TryStr2Int з fallback=0. Тому помилка може
    # записати 0 у розпізнане налаштування. Сам Set не шукає предметів і не переодягає.

    # Строкове значення спочатку перетворюється TryStr2Int з fallback=0. Тому помилка може записати 0 у розпізнане налаштування. Сам Set не шукає предметів і не перевдягає.
    UO.Set("equipfordress", 1)
    UO.Print(UO.FindDistance())
End Sub
```

**Пояснення параметрів і виконання:**

- Строкове значення спочатку перетворюється TryStr2Int з fallback=0. Тому помилка може записати 0 у розпізнане налаштування. Сам Set не шукає предметів і не перевдягає.

---

[ru](API-UO-Set) · [en](API-UO-Set-en) · [uk](API-UO-Set-uk) · [de](API-UO-Set-de) · [fr](API-UO-Set-fr) · [it](API-UO-Set-it) · [es](API-UO-Set-es) · [zh-tw](API-UO-Set-zh-tw) · [ja](API-UO-Set-ja) · [ko](API-UO-Set-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
