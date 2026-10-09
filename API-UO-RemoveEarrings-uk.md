# UO.RemoveEarrings

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Вимагає зняття предмета із шару Ear.

## Точний синтаксис

```text
UO.RemoveEarrings() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає Unequip("Ear"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.
- Результат внутрішнього Unequip (1/0) у команди legacy відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Вимагає зняття предмета із шару Ear.

ExecuteLegacyManualAlias викликає Unequip("Ear"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias викликає Unequip("Ear"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.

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
# Вимагає зняття предмета із шару Ear.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Вимагає зняття предмета із шару Ear.

    # Вимагає зняття предмета із шару Ear.
    UO.RemoveEarrings()
End Sub
```

**Пояснення параметрів і виконання:**

- Вимагає зняття предмета із шару Ear.

### Явний варіант

```vb
# Явний варіант
#
# Вимагає зняття предмета із шару Ear.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias викликає Unequip("Ear"). ConvertLayer вибирає числовий шар,
    # bridge.Unequip просить перенесення в рюкзак.

    # ExecuteLegacyManualAlias викликає Unequip("Ear"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.
    UO.Print(UO.ObjAtLayer("Ear"))
    UO.RemoveEarrings()
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias викликає Unequip("Ear"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Вимагає зняття предмета із шару Ear.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Результат внутрішнього Unequip (1/0) у команди legacy відкидається; викликайте окремою
    # рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після
    # дзвінка читає лише локальний стан.

    # Результат внутрішнього Unequip (1/0) у команди legacy відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.
    UO.RemoveEarrings()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Ear"))
End Sub
```

**Пояснення параметрів і виконання:**

- Результат внутрішнього Unequip (1/0) у команди legacy відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

---

[ru](API-UO-RemoveEarrings) · [en](API-UO-RemoveEarrings-en) · [uk](API-UO-RemoveEarrings-uk) · [de](API-UO-RemoveEarrings-de) · [fr](API-UO-RemoveEarrings-fr) · [it](API-UO-RemoveEarrings-it) · [es](API-UO-RemoveEarrings-es) · [zh-tw](API-UO-RemoveEarrings-zh-tw) · [ja](API-UO-RemoveEarrings-ja) · [ko](API-UO-RemoveEarrings-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
