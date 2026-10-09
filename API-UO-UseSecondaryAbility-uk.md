# UO.UseSecondaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Викликає додаткову здатність до зброї.

## Точний синтаксис

```text
UO.UseSecondaryAbility() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- UseSecondaryAbility передає GameActions.UseSecondaryAbility(_world) через Invoke. Повертається ознаки прийняття немає; активна здатність перевіряється окремо.
- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
- GameActions перемикає біт вибору здібності 0x80. Уже вибрана здібність надсилає ID 0 і знімає вибір; інакше очищаються обидва біти вибору, надсилається вибраний ID та локально встановлюється його біт. Повторний виклик може вимкнути здібність. Локальна зміна не означає успішний удар або підтвердження сервера.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Викликає додаткову здатність до зброї.

UseSecondaryAbility передає GameActions.UseSecondaryAbility(_world) через Invoke. Повертається ознаки прийняття немає; активна здатність перевіряється окремо.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. UseSecondaryAbility

UseSecondaryAbility передає GameActions.UseSecondaryAbility(_world) через Invoke. Повертається ознаки прийняття немає; активна здатність перевіряється окремо.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UseSecondaryAbility`.

#### 3. UseSecondaryAbility

GameActions перемикає біт вибору здібності 0x80. Уже вибрана здібність надсилає ID 0 і знімає вибір; інакше очищаються обидва біти вибору, надсилається вибраний ID та локально встановлюється його біт. Повторний виклик може вимкнути здібність. Локальна зміна не означає успішний удар або підтвердження сервера.

GameActions перемикає біт вибору здібності 0x80. Уже вибрана здібність надсилає ID 0 і знімає вибір; інакше очищаються обидва біти вибору, надсилається вибраний ID та локально встановлюється його біт. Повторний виклик може вимкнути здібність. Локальна зміна не означає успішний удар або підтвердження сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/GameActions.cs`; функція `UseSecondaryAbility`.

У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Викликає додаткову здатність до зброї.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Викликає додаткову здатність до зброї.

    # Викликає додаткову здатність до зброї.
    UO.UseSecondaryAbility()
End Sub
```

**Пояснення параметрів і виконання:**

- Викликає додаткову здатність до зброї.

### Явний варіант

```vb
# Явний варіант
#
# Викликає додаткову здатність до зброї.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # UseSecondaryAbility передає GameActions.UseSecondaryAbility(_world) через Invoke.
    # Повертається ознаки прийняття немає; активна здатність перевіряється окремо.

    # UseSecondaryAbility передає GameActions.UseSecondaryAbility(_world) через Invoke. Повертається ознаки прийняття немає; активна здатність перевіряється окремо.
    UO.Print(UO.GetWeaponAbilities())
    UO.UseSecondaryAbility()
End Sub
```

**Пояснення параметрів і виконання:**

- UseSecondaryAbility передає GameActions.UseSecondaryAbility(_world) через Invoke. Повертається ознаки прийняття немає; активна здатність перевіряється окремо.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Викликає додаткову здатність до зброї.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту
    # сервером.

    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
    UO.UseSecondaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**Пояснення параметрів і виконання:**

- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

---

[ru](API-UO-UseSecondaryAbility) · [en](API-UO-UseSecondaryAbility-en) · [uk](API-UO-UseSecondaryAbility-uk) · [de](API-UO-UseSecondaryAbility-de) · [fr](API-UO-UseSecondaryAbility-fr) · [it](API-UO-UseSecondaryAbility-it) · [es](API-UO-UseSecondaryAbility-es) · [zh-tw](API-UO-UseSecondaryAbility-zh-tw) · [ja](API-UO-UseSecondaryAbility-ja) · [ko](API-UO-UseSecondaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
