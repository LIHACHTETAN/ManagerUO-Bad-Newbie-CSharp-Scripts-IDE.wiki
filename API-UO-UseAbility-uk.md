# UO.UseAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує здатність, доступну поточній зброї.

## Точний синтаксис

```text
UO.UseAbility(abilityId:Integer) -> Integer
UO.UseAbility(abilityName:String) -> Integer
```

## Параметри

- `abilityName` — Ім'я можливості або Integer ID 1..AbilityData.Abilities.Length. Імена нормалізуються: зберігаються лише літери/цифри та порівнюються у верхньому регістрі. Числовий текст означає ID.
- `abilityId` — Ім'я можливості або Integer ID 1..AbilityData.Abilities.Length. Імена нормалізуються: зберігаються лише літери/цифри та порівнюються у верхньому регістрі. Числовий текст означає ID.

## Повертає

Integer Boolean: 1 — ID збігся з основною/додатковою здатністю поточного Player та відповідний GameActions викликаний; 0 - немає Player, невідомий ID/ім'я або здатність не належить поточній зброї.

## Поведінка

- Строкова форма використовує ResolveAbility; числова відразу bridge.UseAbility. Bridge маскує 0x80 у двох поточних здібностей і зіставляє ID, потім викликає UsePrimaryAbility або UseSecondaryAbility.
- Це ухвалення локального запиту, не підтвердження попадання, витрати mana чи активації сервером. Доступні ID читаються GetWeaponAbilities, активне ім'я - GetActiveAbility.
- GameActions перемикає біт вибору здібності 0x80. Уже вибрана здібність надсилає ID 0 і знімає вибір; інакше очищаються обидва біти вибору, надсилається вибраний ID та локально встановлюється його біт. Повторний виклик може вимкнути здібність. Локальна зміна не означає успішний удар або підтвердження сервера.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. UseAbility

Запитує здатність, доступну поточній зброї.

Строкова форма використовує ResolveAbility; числова відразу bridge.UseAbility. Bridge маскує 0x80 у двох поточних здібностей і зіставляє ID, потім викликає UsePrimaryAbility або UseSecondaryAbility.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `UseAbility`.

#### 2. ResolveClassicUOAbilityId

Строкова форма використовує ResolveAbility; числова відразу bridge.UseAbility. Bridge маскує 0x80 у двох поточних здібностей і зіставляє ID, потім викликає UsePrimaryAbility або UseSecondaryAbility.

Це ухвалення локального запиту, не підтвердження попадання, витрати mana чи активації сервером. Доступні ID читаються GetWeaponAbilities, активне ім'я - GetActiveAbility.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ResolveClassicUOAbilityId`.

#### 3. UseAbility

Це ухвалення локального запиту, не підтвердження попадання, витрати mana чи активації сервером. Доступні ID читаються GetWeaponAbilities, активне ім'я - GetActiveAbility.

Integer Boolean: 1 — ID збігся з основною/додатковою здатністю поточного Player та відповідний GameActions викликаний; 0 - немає Player, невідомий ID/ім'я або здатність не належить поточній зброї.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UseAbility`.

#### 4. UsePrimaryAbility

GameActions перемикає біт вибору здібності 0x80. Уже вибрана здібність надсилає ID 0 і знімає вибір; інакше очищаються обидва біти вибору, надсилається вибраний ID та локально встановлюється його біт. Повторний виклик може вимкнути здібність. Локальна зміна не означає успішний удар або підтвердження сервера.

GameActions перемикає біт вибору здібності 0x80. Уже вибрана здібність надсилає ID 0 і знімає вибір; інакше очищаються обидва біти вибору, надсилається вибраний ID та локально встановлюється його біт. Повторний виклик може вимкнути здібність. Локальна зміна не означає успішний удар або підтвердження сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/GameActions.cs`; функція `UsePrimaryAbility`.

#### 5. UseSecondaryAbility

GameActions перемикає біт вибору здібності 0x80. Уже вибрана здібність надсилає ID 0 і знімає вибір; інакше очищаються обидва біти вибору, надсилається вибраний ID та локально встановлюється його біт. Повторний виклик може вимкнути здібність. Локальна зміна не означає успішний удар або підтвердження сервера.

GameActions перемикає біт вибору здібності 0x80. Уже вибрана здібність надсилає ID 0 і знімає вибір; інакше очищаються обидва біти вибору, надсилається вибраний ID та локально встановлюється його біт. Повторний виклик може вимкнути здібність. Локальна зміна не означає успішний удар або підтвердження сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/GameActions.cs`; функція `UseSecondaryAbility`.

Це ухвалення локального запиту, не підтвердження попадання, витрати mana чи активації сервером. Доступні ID читаються GetWeaponAbilities, активне ім'я - GetActiveAbility.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує здатність, доступну поточній зброї.
#
# Integer Boolean: 1 — ID збігся з основною/додатковою здатністю поточного Player та
# відповідний GameActions викликаний; 0 - ні Player, невідомий ID/ім'я або здатність не
# належить поточній зброї.

Sub Main()
    # Запитує здатність, доступну поточній зброї.

    # Запитує здатність, доступну поточній зброї.
    UO.Print(UO.UseAbility("Armor Ignore"))
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує здатність, доступну поточній зброї.

### Явний варіант

```vb
# Явний варіант
#
# Запитує здатність, доступну поточній зброї.
#
# Integer Boolean: 1 — ID збігся з основною/додатковою здатністю поточного Player та
# відповідний GameActions викликаний; 0 - ні Player, невідомий ID/ім'я або здатність не
# належить поточній зброї.

Sub Main()
    # Строкова форма використовує ResolveAbility; числова відразу bridge.UseAbility. Bridge маскує
    # 0x80 у двох поточних здібностей і зіставляє ID, потім викликає UsePrimaryAbility або
    # UseSecondaryAbility.

    # Строкова форма використовує ResolveAbility; числова відразу bridge.UseAbility. Bridge маскує 0x80 у двох поточних здібностей і зіставляє ID, потім викликає UsePrimaryAbility або UseSecondaryAbility.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.UseAbility(abilities[0]))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Строкова форма використовує ResolveAbility; числова відразу bridge.UseAbility. Bridge маскує 0x80 у двох поточних здібностей і зіставляє ID, потім викликає UsePrimaryAbility або UseSecondaryAbility.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує здатність, доступну поточній зброї.
#
# Integer Boolean: 1 — ID збігся з основною/додатковою здатністю поточного Player та
# відповідний GameActions викликаний; 0 - ні Player, невідомий ID/ім'я або здатність не
# належить поточній зброї.

Sub Main()
    # Це прийняття локального запиту, не підтвердження попадання, витрати mana чи активації
    # сервером. Доступні ID читаються GetWeaponAbilities, активне ім'я - GetActiveAbility.

    # Це ухвалення локального запиту, не підтвердження попадання, витрати mana чи активації сервером. Доступні ID читаються GetWeaponAbilities, активне ім'я - GetActiveAbility.
    Dim id = UO.GetAbilityID("Armor Ignore")
    If id > 0 Then
        Dim accepted = UO.UseAbility(id)
        UO.Print(accepted)
        UO.Print(UO.GetActiveAbility())
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Це ухвалення локального запиту, не підтвердження попадання, витрати mana чи активації сервером. Доступні ID читаються GetWeaponAbilities, активне ім'я - GetActiveAbility.

---

[ru](API-UO-UseAbility) · [en](API-UO-UseAbility-en) · [uk](API-UO-UseAbility-uk) · [de](API-UO-UseAbility-de) · [fr](API-UO-UseAbility-fr) · [it](API-UO-UseAbility-it) · [es](API-UO-UseAbility-es) · [zh-tw](API-UO-UseAbility-zh-tw) · [ja](API-UO-UseAbility-ja) · [ko](API-UO-UseAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
