# UO.InfoFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Виводить збережені визначення AddFindList у локальний журнал клієнта. Корисна для перевірки імені, порядку, type та hue після додавання або видалення правил. Не відображає об'єктів, знайдених у світі.

## Точний синтаксис

```text
UO.InfoFindList() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit: значення, що повертається, немає. Не привласнюйте виклик змінною та не перевіряйте його на TRUE/1. Стан визначення можна вивести UO.InfoFindList(); сам пошук запускається окремо через UO.FindList().

## Поведінка

- Чи не приймає аргументів; друкує всі набори поточного runtime одним рядком.
- У записі list|type|color колір відсутній, якщо AddFindList викликали з двома аргументами. Між записами використовується " | ". Числові літерали відображаються десятковим текстом; порядок відповідає доданню.
- Не запускає FindList та не змінює FindItem/FindCount. Для порожнього сховища канал повідомлень передається порожній рядок; це не явне повідомлення "список порожній".
- Визначення перебувають у стані цього скриптового runtime. Самостійний інший runtime має власний набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал 0x0EED зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ExecuteLegacyManualAlias

З'єднує збережені рядки групи AddFindList через " | ".

Отриманий текст передає до SystemMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SystemMessage

Надсилає текст через bridge.Print із systemMessageColor.

FontColor використовується іншою командою, UO.UOAMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SystemMessage`.

Для машинної обробки результатів пошуку використовуйте GetFoundItems, а не аналіз тексту InfoFindList.


## Приклади

### Перевірити створені правила

```vb
SUB BuildLoot()
    # Очищення лише нашого набору запобігає дублікатам при повторному виклику.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Пояснення параметрів і виконання:**

- Для цього набору видно рядок loot|3821|-1 | loot|3962|-1: 3821 = 0x0EED, 3962 = 0x0F7A. Це type, а не serial знайденої речі.

### Порівняти визначення до та після видалення

```vb
SUB Main()
    UO.ClearFindList("check")
    UO.AddFindList("check", 0x0EED, 0)
    UO.AddFindList("check", 0x0EED, 0x0044)
    UO.Print("Before:")
    # Тут виводяться визначення, навіть якщо таких речей у світі немає.
    UO.InfoFindList()
    UO.DeleteFindList("check", 0x0EED, 0x0044)
    UO.Print("After:")
    UO.InfoFindList()
END SUB
```

**Пояснення параметрів і виконання:**

- Висновок Before/After дозволяє побачити видалення лише одного забарвлення; інші іменовані набори також будуть показані, якщо є.

### Розрізнити правила та фактичну наявність речей

```vb
SUB Main()
    UO.ClearFindList("stock")
    UO.AddFindList("stock", 0x0EED)
    # Спочатку опис правил, потім окремий пошук у рюкзаку.
    UO.InfoFindList()
    VAR first = UO.FindList("stock", "backpack")
    IF first = "" THEN
        UO.Print("Rule exists, but no matching item is loaded")
    ELSE
        UO.Print("Objects: " + CStr(UO.FindCount()))
        UO.Print("Units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Наявність рядка stock|3821 підтверджує правило, але з наявність золота. Кількість serial та сума одиниць читаються після успішного пошуку.

---

[ru](API-UO-InfoFindList) · [en](API-UO-InfoFindList-en) · [uk](API-UO-InfoFindList-uk) · [de](API-UO-InfoFindList-de) · [fr](API-UO-InfoFindList-fr) · [it](API-UO-InfoFindList-it) · [es](API-UO-InfoFindList-es) · [zh-tw](API-UO-InfoFindList-zh-tw) · [ja](API-UO-InfoFindList-ja) · [ko](API-UO-InfoFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
