# UO.Target

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Скасує/ставить очікувану мету або відправляє явний пакет target.

## Точний синтаксис

```text
UO.Target() -> Unit
UO.Target(object:Any) -> Unit
UO.Target(targetKey:Any, target:Any) -> Unit
UO.Target(targetKey:Any, target:Any, targetType:Any, type:Any, x:Any, y:Any, z:Any) -> Unit
```

## Параметри

- `object` — Один аргумент: serial/аліас ставиться через WaitTargetObject. Без аргументів – CancelTarget.
- `targetKey` — У формах 2/7 аргументів Integer ID target-запиту, зазвичай UO.TargetID(). Він передається прямо в пакет, не є keypress.
- `target` — Форма 2: serial/аліас чи "lasttile". Форма 7: serial об'єкта; "ground" залишає serial=0.
- `targetType` — Тільки форма 7: протокольний тип target, зазвичай об'єкт 0, 1 tile. Наводиться до byte.
- `type` — Тільки форма 7: graphic та світові координати для tile/невідомого об'єкта; graphic/X/Y приводяться до ushort, Z до sbyte. Для відомого entity bridge замінює їх на актуальні поля entity.
- `x` — Тільки форма 7: graphic та світові координати для tile/невідомого об'єкта; graphic/X/Y приводяться до ushort, Z до sbyte. Для відомого entity bridge замінює їх на актуальні поля entity.
- `y` — Тільки форма 7: graphic та світові координати для tile/невідомого об'єкта; graphic/X/Y приводяться до ushort, Z до sbyte. Для відомого entity bridge замінює їх на актуальні поля entity.
- `z` — Тільки форма 7: graphic та світові координати для tile/невідомого об'єкта; graphic/X/Y приводяться до ushort, Z до sbyte. Для відомого entity bridge замінює їх на актуальні поля entity.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Форми без аргументів/з одним йдуть ExecuteLegacyManualAlias і керують чергою. Форми 2/7 викликають Target безпосередньо і відправляють Send_TargetObject, не чергу наступної мети.
- У формі 2 "lasttile" бере graphic/X/Y/Z збереженої tile-мети; її відсутність виводить повідомлення. Невідомий аліас об'єкта також виводить повідомлення. Форма 7 при targetType=0 намагається дозволити serial; інші типи залишають serial=0.
- Bridge.Target не перевіряє активний cursor/збіг targetKey; Передайте актуальний ID. Не використовуйте стару key від попереднього запиту. Виклик не чекає на прийняття сервером.
- Явні форми 2/7 аргументів надсилають пакет напряму: від’ємний serial стає 0, targetKey перетворюється на uint; ця гілка не очищає локальний cursor/чергу та не оновлює TicksTarget. TargetToObject/TargetToTile для активного прицілу клієнта використовують інший шлях.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Скасує/ставить очікувану мету або відправляє явний пакет target.

Форми без аргументів/з одним йдуть ExecuteLegacyManualAlias і керують чергою. Форми 2/7 викликають Target безпосередньо і відправляють Send_TargetObject, не чергу наступної мети.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. Target

Форми без аргументів/з одним йдуть ExecuteLegacyManualAlias і керують чергою. Форми 2/7 викликають Target безпосередньо і відправляють Send_TargetObject, не чергу наступної мети.

У формі 2 "lasttile" бере graphic/X/Y/Z збереженої tile-мети; її відсутність виводить повідомлення. Невідомий аліас об'єкта також виводить повідомлення. Форма 7 при targetType=0 намагається дозволити serial; інші типи залишають serial=0.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Target`.

#### 3. Target

У формі 2 "lasttile" бере graphic/X/Y/Z збереженої tile-мети; її відсутність виводить повідомлення. Невідомий аліас об'єкта також виводить повідомлення. Форма 7 при targetType=0 намагається дозволити serial; інші типи залишають serial=0.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Target`.

Bridge.Target не перевіряє активний cursor/збіг targetKey; Передайте актуальний ID. Не використовуйте стару key від попереднього запиту. Виклик не чекає на прийняття сервером.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Скасує/ставить очікувану мету або відправляє явний пакет target.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Скасує/ставить очікувану мету або відправляє явний пакет target.

    # Скасує/ставить очікувану мету або відправляє явний пакет target.
    UO.Target("self")
    UO.Print(UO.Waiting())
    UO.Target()
End Sub
```

**Пояснення параметрів і виконання:**

- Скасує/ставить очікувану мету або відправляє явний пакет target.

### Явний варіант

```vb
# Явний варіант
#
# Скасує/ставить очікувану мету або відправляє явний пакет target.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Форми без аргументів/з одним йдуть ExecuteLegacyManualAlias і керують чергою. Форми 2/7
    # викликають Target безпосередньо і відправляють Send_TargetObject, не чергу наступної мети.

    # Форми без аргументів/з одним йдуть ExecuteLegacyManualAlias і керують чергою. Форми 2/7 викликають Target безпосередньо і відправляють Send_TargetObject, не чергу наступної мети.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "self")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Форми без аргументів/з одним йдуть ExecuteLegacyManualAlias і керують чергою. Форми 2/7 викликають Target безпосередньо і відправляють Send_TargetObject, не чергу наступної мети.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Скасує/ставить очікувану мету або відправляє явний пакет target.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge.Target не перевіряє активний cursor/збіг targetKey; Передайте актуальний ID. Не
    # Використовуйте старий key від попереднього запиту. Виклик не чекає на прийняття сервером.

    # Bridge.Target не перевіряє активний cursor/збіг targetKey; Передайте актуальний ID. Не використовуйте стару key від попереднього запиту. Виклик не чекає на прийняття сервером.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ())
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge.Target не перевіряє активний cursor/збіг targetKey; Передайте актуальний ID. Не використовуйте стару key від попереднього запиту. Виклик не чекає на прийняття сервером.

---

[ru](API-UO-Target) · [en](API-UO-Target-en) · [uk](API-UO-Target-uk) · [de](API-UO-Target-de) · [fr](API-UO-Target-fr) · [it](API-UO-Target-it) · [es](API-UO-Target-es) · [zh-tw](API-UO-Target-zh-tw) · [ja](API-UO-Target-ja) · [ko](API-UO-Target-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
