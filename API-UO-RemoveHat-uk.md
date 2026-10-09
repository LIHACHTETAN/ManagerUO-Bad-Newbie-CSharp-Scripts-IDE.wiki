# UO.RemoveHat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Вимагає зняття предмета із шару Hat.

## Точний синтаксис

```text
UO.RemoveHat() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає Unequip("Hat"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.
- Результат внутрішнього Unequip (1/0) у команди legacy відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Вимагає зняття предмета із шару Hat.

ExecuteLegacyManualAlias викликає Unequip("Hat"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias викликає Unequip("Hat"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.

Результат внутрішнього Unequip (1/0) у команди legacy відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Unequip`.

#### 3. Unequip

Результат внутрішнього Unequip (1/0) у команди legacy відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Unequip`.

Результат внутрішнього Unequip (1/0) у команди legacy відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Вимагає зняття предмета із шару Hat.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Вимагає зняття предмета із шару Hat.

    # Вимагає зняття предмета із шару Hat.
    UO.RemoveHat()
End Sub
```

**Пояснення параметрів і виконання:**

- Вимагає зняття предмета із шару Hat.

### Явний варіант

```vb
# Явний варіант
#
# Вимагає зняття предмета із шару Hat.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias викликає Unequip("Hat"). ConvertLayer вибирає числовий шар,
    # bridge.Unequip просить перенесення в рюкзак.

    # ExecuteLegacyManualAlias викликає Unequip("Hat"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.
    UO.Print(UO.ObjAtLayer("Hat"))
    UO.RemoveHat()
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias викликає Unequip("Hat"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Вимагає зняття предмета із шару Hat.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Результат внутрішнього Unequip (1/0) у команди legacy відкидається; викликайте окремою
    # рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після
    # дзвінка читає лише локальний стан.

    # Результат внутрішнього Unequip (1/0) у команди legacy відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.
    UO.RemoveHat()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Hat"))
End Sub
```

**Пояснення параметрів і виконання:**

- Результат внутрішнього Unequip (1/0) у команди legacy відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

---

[ru](API-UO-RemoveHat) · [en](API-UO-RemoveHat-en) · [uk](API-UO-RemoveHat-uk) · [de](API-UO-RemoveHat-de) · [fr](API-UO-RemoveHat-fr) · [it](API-UO-RemoveHat-it) · [es](API-UO-RemoveHat-es) · [zh-tw](API-UO-RemoveHat-zh-tw) · [ja](API-UO-RemoveHat-ja) · [ko](API-UO-RemoveHat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
