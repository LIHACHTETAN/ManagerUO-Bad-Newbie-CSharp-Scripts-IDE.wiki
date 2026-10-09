# UO.CloseClientUIWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Закриває локальне вікно клієнта цього виду для конкретного об'єкта. Наприклад, можна прибрати паперову ляльку персонажа, його статус чи вікно рюкзака. Команда не закриває ігровий клієнт та не відповідає на кнопки серверного gump.

## Точний синтаксис

```text
UO.CloseClientUIWindow(UIWindowType:Any, ID:Any) -> Unit
```

## Параметри

- `UIWindowType` — Обов'язковий числовий код вікна: 0 - paperdoll (екіпірування), 1 - статус персонажа, 2 - профіль, 3 - контейнер. Це окремий список із чотирьох кодів, не graphic/type тіла та не ID серверного gump. Інші цифри не знаходять вікно.
- `ID` — Serial об'єкта, якому належить вікно: self/serial персонажа для типів 0..2, backpack/serial контейнера для типу 3. Приймаються число, hex-рядок або об'єктний аліас, що дозволяється. Це не номер вікна у списку InfoGumps. Невідомий об'єктний аліас перетворюється на 0.

## Повертає

Unit - значення немає. Виклик пишеться окремим рядком без VAR result = і без IF UO.CloseClientUIWindow(...). Якщо потрібного відкритого вікна немає, нічого не відбувається; команда не повертає TRUE/FALSE.

## Поведінка

- Обидва параметри є обов'язковими. Порівнюються і клас вікна, і LocalSerial. Виклик із (3, self) не означає рюкзак: для рюкзака потрібен backpack.
- Обхід зачіпає відкриті, ще знищені вікна даного типу/serial; всі вікна, що збіглися, закриваються на ігровому потоці. Інші вікна залишаються відкритими.
- Закривається інтерфейс, предмети із контейнера не видаляються, персонаж не зникає зі світу. Повторювати безпечно: якщо вікно вже зачинено, збігу немає.
- Для серверних діалогів вивчіть [UO.CloseSimpleGump](API-UO-CloseSimpleGump-uk) та [UO.NumGumpButton](API-UO-NumGumpButton-uk); коди 0..3 цієї команди там не застосовуються.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ExecuteClientApiCompatibility

Перетворює код вікна та serial, викликає bridge.CloseClientWindow.

Повертає Unit незалежно від наявності вікна.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CloseClientWindow

В ігровому потоці вибирає PaperDollGump, StatusGumpBase, ProfileGump або ContainerGump з тим самим LocalSerial.

До кожного збігу викликає Dispose; код, що не підтримується, не збігається з жодним вікном.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseClientWindow`.

Жодне внутрішнє повернення або кількість закритих вікон не стає результатом виклику BASIC.


## Приклади

### Забрати свою паперову ляльку

```vb
SUB Main()
    # 0 - paperdoll, self - serial свого персонажа.
    UO.CloseClientUIWindow(0, self)
END SUB
```

**Пояснення параметрів і виконання:**

- Закривається лише вікно екіпірування свого персонажа; його статус, профіль та рюкзак залишаються окремими вікнами.

### Закрити вікно рюкзака після роботи з речами

```vb
SUB Main()
    IF UO.Connected() AndAlso UO.Exists(backpack) THEN
        # 3 - контейнер. Передаємо ID рюкзака, не персонажа ID.
        UO.CloseClientUIWindow(3, backpack)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Якщо рюкзак не було відкрито, дія нічого не змінить. Ця команда не переміщає предмети та не повертає результат.

### Прибрати статус та профіль обраного персонажа

```vb
SUB CloseMobilePanels(id)
    IF id = 0 OrElse NOT UO.Exists(id) THEN
        RETURN
    END IF
    # Одинаковий serial, але різні види вікон.
    UO.CloseClientUIWindow(1, id)
    UO.CloseClientUIWindow(2, id)
END SUB

SUB Main()
    # Спочатку виберіть персонажа звичайним target у грі.
    VAR selected = ASC(UO.GetSerial("lasttarget"), 0)
    CloseMobilePanels(selected)
END SUB
```

**Пояснення параметрів і виконання:**

- 1 - статус, 2 - профіль. id — serial вибраного mobile. ASC(text,0) тут розбирає рядковий serial у число із запасним 0. Процедура користувача нічого не обіцяє про наявність вікна; обидва дзвінки мають Unit.

---

[ru](API-UO-CloseClientUIWindow) · [en](API-UO-CloseClientUIWindow-en) · [uk](API-UO-CloseClientUIWindow-uk) · [de](API-UO-CloseClientUIWindow-de) · [fr](API-UO-CloseClientUIWindow-fr) · [it](API-UO-CloseClientUIWindow-it) · [es](API-UO-CloseClientUIWindow-es) · [zh-tw](API-UO-CloseClientUIWindow-zh-tw) · [ja](API-UO-CloseClientUIWindow-ja) · [ko](API-UO-CloseClientUIWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
