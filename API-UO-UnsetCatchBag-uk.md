# UO.UnsetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Очищує контейнер для Grab.

## Точний синтаксис

```text
UO.UnsetCatchBag() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає UnsetReceivingContainer; bridge надає ReceivingContainer=0. Наступний Grab використовує рюкзак. Це не видалення сумки.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Очищує контейнер для Grab.

ExecuteLegacyManualAlias викликає UnsetReceivingContainer; bridge надає ReceivingContainer=0. Наступний Grab використовує рюкзак. Це не видалення сумки.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. UnsetReceivingContainer

ExecuteLegacyManualAlias викликає UnsetReceivingContainer; bridge надає ReceivingContainer=0. Наступний Grab використовує рюкзак. Це не видалення сумки.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UnsetReceivingContainer`.

Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Очищує контейнер для Grab.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Очищує контейнер для Grab.

    # Очищує контейнер для Grab.
    UO.UnsetCatchBag()
End Sub
```

**Пояснення параметрів і виконання:**

- Очищує контейнер для Grab.

### Явний варіант

```vb
# Явний варіант
#
# Очищує контейнер для Grab.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias викликає UnsetReceivingContainer; bridge надає
    # ReceivingContainer=0. Наступний Grab використовує рюкзак. Це не видалення сумки.

    # ExecuteLegacyManualAlias викликає UnsetReceivingContainer; bridge надає ReceivingContainer=0. Наступний Grab використовує рюкзак. Це не видалення сумки.
    UO.SetCatchBag("backpack")
    UO.UnsetCatchBag()
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias викликає UnsetReceivingContainer; bridge надає ReceivingContainer=0. Наступний Grab використовує рюкзак. Це не видалення сумки.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Очищує контейнер для Grab.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Змінює або показує лише вказані локальні дані. Серверного підтвердження у цієї
    # команди немає.

    # Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.
    UO.UnsetCatchBag()
    UO.Print(UO.Backpack())
End Sub
```

**Пояснення параметрів і виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

---

[ru](API-UO-UnsetCatchBag) · [en](API-UO-UnsetCatchBag-en) · [uk](API-UO-UnsetCatchBag-uk) · [de](API-UO-UnsetCatchBag-de) · [fr](API-UO-UnsetCatchBag-fr) · [it](API-UO-UnsetCatchBag-it) · [es](API-UO-UnsetCatchBag-es) · [zh-tw](API-UO-UnsetCatchBag-zh-tw) · [ja](API-UO-UnsetCatchBag-ja) · [ko](API-UO-UnsetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
