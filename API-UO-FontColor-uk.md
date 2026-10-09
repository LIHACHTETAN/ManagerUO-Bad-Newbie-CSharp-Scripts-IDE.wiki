# UO.FontColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Встановлює hue наступних локальних UO.UOAMessage цього скрипту. Не змінює колір мови персонажа, звичайного UO.Print, InfoFindList чи тему IDE.

## Точний синтаксис

```text
UO.FontColor(color:Any) -> Unit
```

## Параметри

- `color` — Обов'язковий числовий індекс hue 0..65535, наприклад 0x0044. Це не RGB. Усередині зберігається Integer, при виведенні наводиться ushort; -1 НЕ означає скидання і перетворюється на 65535. Початкове значення нового runtime - 0x03B2. Форми без аргументів немає.

## Повертає

Unit: немає результату, старого кольору чи ознаки успіху. Щоб пізніше повернути своє налаштування, зберігайте вибраний hue у змінній скрипті.

## Поведінка

- Змінює лише state.FontColor, не друкує повідомлення та не надсилає мережевий пакет.
- Діє до наступного FontColor у тому ж runtime. Інший самостійний скрипт має власний стан. UO.Print(text,color) задає колір безпосередньо і не читає FontColor.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ExecuteLegacyManualAlias

FontColor зберігає числове значення state.FontColor; UOAMessage читає його та передає текст у bridge.Print.

Налаштування належить поточному runtime; результат обох команд Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Print

Перевантаження Print(color,msg) призводить колір до 16-бітного hue.

Це локальне виведення клієнта, не серверна мова персонажа.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Print`.

#### 3. PrintClientMessage

Передає текст у штатний нижній рядок/журнал та дублює повідомлення у висновок IDE.

Наявність запису в IDE сама по собі не перевіряє фактичний колір відтворення.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PrintClientMessage`.

Для одного повідомлення без змін стану можна використовувати UO.Print(text,color).


## Приклади

### Виділити попередження про запаси

```vb
SUB Main()
    # Hue використовується наступним UOAMessage тільки в цьому скрипті.
    UO.FontColor(0x0021)
    VAR first = UO.FindList("0x0EED", "backpack")
    IF first = "" THEN
        UO.UOAMessage("No gold in the loaded backpack")
    ELSE
        UO.UOAMessage("Gold units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0x0021 - індекс hue; підсумковий відтінок залежить від файлів hues клієнта. Повідомлення видно локально; його не вимовляє персонаж.

### Загальна процедура кольорового повідомлення

```vb
SUB Main()
    Notice("Supplies checked", 0x0044)
    Notice("Restock needed", 0x0021)
END SUB

SUB Notice(text, hue)
    # hue – індекс кольору, text – локальне повідомлення, не мова на сервері.
    UO.FontColor(hue)
    UO.UOAMessage(text)
END SUB
```

**Пояснення параметрів і виконання:**

- Повна Notice приймає текст та hue. Останній встановлений hue залишається для наступного UOAMessage цього runtime. Вбудованого FontColor() для читання тут нема.

### Повернутись до відомого базового кольору

```vb
SUB Main()
    VAR baseHue = 0x03B2
    TRY
        UO.FontColor(0x0021)
        UO.UOAMessage("Check the route before moving")
    FINALLY
        # Це задане базове налаштування, а не читання попереднього кольору.
        UO.FontColor(baseHue)
    END TRY
    UO.UOAMessage("Ready")
    UO.Print("Regular Print keeps its own color")
END SUB
```

**Пояснення параметрів і виконання:**

- 0x03B2 – початкове значення FontColor нового runtime. Finally повертає саме обрану базу при звичайному завершенні/оброблюваної помилки; воно не відновлює невідоме колишнє значення.

---

[ru](API-UO-FontColor) · [en](API-UO-FontColor-en) · [uk](API-UO-FontColor-uk) · [de](API-UO-FontColor-de) · [fr](API-UO-FontColor-fr) · [it](API-UO-FontColor-it) · [es](API-UO-FontColor-es) · [zh-tw](API-UO-FontColor-zh-tw) · [ja](API-UO-FontColor-ja) · [ko](API-UO-FontColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
