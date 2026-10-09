# UO.ReqProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Друкує відомий profile-текст персонажа.

## Точний синтаксис

```text
UO.ReqProfile() -> Unit
UO.ReqProfile(mobile:Any) -> Unit
```

## Параметри

- `mobile` — Необов'язковий serial/аліас. Без аргументу – "lasttarget". Це не локальний профіль налаштувань ClassicUO.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає GetProfile, потім SystemMessage. Bridge.GetProfile відправляє RequestProfile, потім до 3 секунд перевіряє CharacterPanels.Profile.CurrentText з паузами 25 ms. Вже наявний текст може повернутися відразу; при timeout виводить повідомлення та дає порожній рядок. Ця команда друкує текст, але не повертає його.
- Використовуйте UO.GetProfile для значення String. Наявність тексту не є доказом успішного перейменування чи статусу персонажа.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Друкує відомий profile-текст персонажа.

ExecuteLegacyManualAlias викликає GetProfile, потім SystemMessage. Bridge.GetProfile відправляє RequestProfile, потім до 3 секунд перевіряє CharacterPanels.Profile.CurrentText з паузами 25 ms. Вже наявний текст може повернутися відразу; при timeout виводить повідомлення та дає порожній рядок. Ця команда друкує текст, але не повертає його.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. GetProfile

ExecuteLegacyManualAlias викликає GetProfile, потім SystemMessage. Bridge.GetProfile відправляє RequestProfile, потім до 3 секунд перевіряє CharacterPanels.Profile.CurrentText з паузами 25 ms. Вже наявний текст може повернутися відразу; при timeout виводить повідомлення та дає порожній рядок. Ця команда друкує текст, але не повертає його.

Використовуйте UO.GetProfile для значення String. Наявність тексту не є доказом успішного перейменування чи статусу персонажа.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetProfile`.

#### 3. GetProfile

Використовуйте UO.GetProfile для значення String. Наявність тексту не є доказом успішного перейменування чи статусу персонажа.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetProfile`.

Використовуйте UO.GetProfile для значення String. Наявність тексту не є доказом успішного перейменування чи статусу персонажа.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Друкує відомий profile-текст персонажа.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Друкує відомий profile-текст персонажа.

    # Друкує відомий profile-текст персонажа.
    UO.ReqProfile()
End Sub
```

**Пояснення параметрів і виконання:**

- Друкує відомий profile-текст персонажа.

### Явний варіант

```vb
# Явний варіант
#
# Друкує відомий profile-текст персонажа.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias викликає GetProfile, потім SystemMessage. Bridge.GetProfile
    # відправляє RequestProfile, потім до 3 секунд перевіряє CharacterPanels.Profile.CurrentText з
    # паузами 25 ms. Вже наявний текст може повернутися відразу; при timeout виводить повідомлення та дає
    # порожній рядок. Ця команда друкує текст, але не повертає його.

    # ExecuteLegacyManualAlias викликає GetProfile, потім SystemMessage. Bridge.GetProfile відправляє RequestProfile, потім до 3 секунд перевіряє CharacterPanels.Profile.CurrentText з паузами 25 ms. Вже наявний текст може повернутися відразу; при timeout виводить повідомлення та дає порожній рядок. Ця команда друкує текст, але не повертає його.
    UO.ReqProfile("self")
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias викликає GetProfile, потім SystemMessage. Bridge.GetProfile відправляє RequestProfile, потім до 3 секунд перевіряє CharacterPanels.Profile.CurrentText з паузами 25 ms. Вже наявний текст може повернутися відразу; при timeout виводить повідомлення та дає порожній рядок. Ця команда друкує текст, але не повертає його.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Друкує відомий profile-текст персонажа.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Використовуйте UO.GetProfile для значення String. Наявність тексту не є доказом
    # успішного перейменування чи статусу персонажа.

    # Використовуйте UO.GetProfile для значення String. Наявність тексту не є доказом успішного перейменування чи статусу персонажа.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReqProfile(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Використовуйте UO.GetProfile для значення String. Наявність тексту не є доказом успішного перейменування чи статусу персонажа.

---

[ru](API-UO-ReqProfile) · [en](API-UO-ReqProfile-en) · [uk](API-UO-ReqProfile-uk) · [de](API-UO-ReqProfile-de) · [fr](API-UO-ReqProfile-fr) · [it](API-UO-ReqProfile-it) · [es](API-UO-ReqProfile-es) · [zh-tw](API-UO-ReqProfile-zh-tw) · [ja](API-UO-ReqProfile-ja) · [ko](API-UO-ReqProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
