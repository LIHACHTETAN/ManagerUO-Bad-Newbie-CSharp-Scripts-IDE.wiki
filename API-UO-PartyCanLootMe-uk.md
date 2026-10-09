# UO.PartyCanLootMe

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Змінює дозвіл учасникам групи знімати речі з трупа.

## Точний синтаксис

```text
UO.PartyCanLootMe(Value:Any) -> Unit
```

## Параметри

- `Value` — 0 вимикає; будь-яке ненульове ціле включає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- PartyCanLoot локально задає Party.CanLoot і викликає RequestPartyLootState(enabled). Ненульовий Value включає, 0 вимикає. Сервер все одно перевіряє правила.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Змінює дозвіл учасникам групи знімати речі з трупа.

PartyCanLoot локально задає Party.CanLoot і викликає RequestPartyLootState(enabled). Ненульовий Value включає, 0 вимикає. Сервер все одно перевіряє правила.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. PartyCanLoot

PartyCanLoot локально задає Party.CanLoot і викликає RequestPartyLootState(enabled). Ненульовий Value включає, 0 вимикає. Сервер все одно перевіряє правила.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `PartyCanLoot`.

Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Змінює дозвіл учасникам групи знімати речі з трупа.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Змінює дозвіл учасникам групи знімати речі з трупа.

    # Змінює дозвіл учасникам групи знімати речі з трупа.
    UO.PartyCanLootMe(1)
End Sub
```

**Пояснення параметрів і виконання:**

- Змінює дозвіл учасникам групи знімати речі з трупа.

### Явний варіант

```vb
# Явний варіант
#
# Змінює дозвіл учасникам групи знімати речі з трупа.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # PartyCanLoot локально задає Party.CanLoot і викликає RequestPartyLootState(enabled).
    # Ненульовий Value включає, 0 вимикає. Сервер все одно перевіряє правила.

    # PartyCanLoot локально задає Party.CanLoot і викликає RequestPartyLootState(enabled). Ненульовий Value включає, 0 вимикає. Сервер все одно перевіряє правила.
    UO.PartyCanLootMe(0)
End Sub
```

**Пояснення параметрів і виконання:**

- PartyCanLoot локально задає Party.CanLoot і викликає RequestPartyLootState(enabled). Ненульовий Value включає, 0 вимикає. Сервер все одно перевіряє правила.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Змінює дозвіл учасникам групи знімати речі з трупа.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування
    # підтвердження немає.

    # Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode передається окремим аргументом
    UO.PartyCanLootMe(mode)
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

---

[ru](API-UO-PartyCanLootMe) · [en](API-UO-PartyCanLootMe-en) · [uk](API-UO-PartyCanLootMe-uk) · [de](API-UO-PartyCanLootMe-de) · [fr](API-UO-PartyCanLootMe-fr) · [it](API-UO-PartyCanLootMe-it) · [es](API-UO-PartyCanLootMe-es) · [zh-tw](API-UO-PartyCanLootMe-zh-tw) · [ja](API-UO-PartyCanLootMe-ja) · [ko](API-UO-PartyCanLootMe-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
