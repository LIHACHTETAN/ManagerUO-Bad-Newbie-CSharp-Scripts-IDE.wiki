# UO.ClearFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє визначення одного найменованого набору пошуку або всіх наборів AddFindList поточного runtime. Використовується перед повторним налаштуванням фільтрів, щоб правила не накопичувалися.

## Точний синтаксис

```text
UO.ClearFindList() -> Unit
UO.ClearFindList(list:Any) -> Unit
```

## Параметри

- `list` — Ім'я набору правил, наприклад, "loot". Передавайте рядок без |: цей знак використовується всередині запису як роздільник. Реєстр імені не враховується. Це не контейнер serial і не масив знайдених предметів. Якщо аргумент відсутній, видаляються ВСІ визначення AddFindList у цьому runtime.

## Повертає

Unit: значення, що повертається, немає. Не привласнюйте виклик змінною та не перевіряйте його на TRUE/1. Стан визначення можна вивести UO.InfoFindList(); сам пошук запускається окремо через UO.FindList().

## Поведінка

- Визначення перебувають у стані цього скриптового runtime. Самостійний інший runtime має власний набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал 0x0EED зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.
- Неіснуюче ім'я є безпечним: нічого не видаляється. Команда не видаляє ігрові предмети, не очищає Ignore та не скасовує рух.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. RegisterLegacyManualAliases

Реєструє ім'я та допустиму кількість аргументів.

Усі форми цієї команди повертають Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

Без аргументів виконує Clear усієї групи; з list видаляє рядки з першим полем, що збігається.

Працює з групою AddFindList у state.LegacyLists поточного runtime; не надсилає ігрові пакети.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Приклади нижче свідчать про реальне використання визначень. Внутрішні імена C# не викликаються із BASIC.


## Приклади

### Повторне налаштування одного набору

```vb
SUB BuildLoot()
    # Очищення лише нашого набору запобігає дублікатам при повторному виклику.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # Другий виклик замінить ті ж правила, а не додасть ще два.
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Пояснення параметрів і виконання:**

- Всередині BuildLoot очищається лише loot. Інші іменовані набори цього сценарію зберігаються.

### Замінити сезонний набір, зберегти запасний

```vb
SUB Main()
    UO.AddFindList("reserve", 0x0EED)
    UO.AddFindList("season", 0x0F7A)
    # Ім'я порівнюється без урахування регістру; reserve зберігається.
    UO.ClearFindList("SEASON")
    UO.AddFindList("season", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Пояснення параметрів і виконання:**

- Реєстр SEASON не важливий. reserve залишається; у season тепер тільки новий type/hue. Після очищення спочатку додається запис, потім дозволено пошук на ім'я.

### Повне скидання перед новим режимом скрипту

```vb
SUB Main()
    UO.AddFindList("old_loot", 0x0EED)
    UO.AddFindList("old_watch", 0x0190)
    UO.AddFindList("old_watch", 0x0191)
    # Без аргументу: навмисно видаляємо обидва набори.
    UO.ClearFindList()
    UO.AddFindList("current", 0x0F7A, -1)
    VAR found = UO.FindList("current", "backpack")
    IF found <> "" THEN
        UO.AddObject("current_supply", found)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- ClearFindList() діє на всі визначення поточного runtime, тому для бібліотечної процедури зазвичай краще форма з власним ім'ям.

---

[ru](API-UO-ClearFindList) · [en](API-UO-ClearFindList-en) · [uk](API-UO-ClearFindList-uk) · [de](API-UO-ClearFindList-de) · [fr](API-UO-ClearFindList-fr) · [it](API-UO-ClearFindList-it) · [es](API-UO-ClearFindList-es) · [zh-tw](API-UO-ClearFindList-zh-tw) · [ja](API-UO-ClearFindList-ja) · [ko](API-UO-ClearFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
