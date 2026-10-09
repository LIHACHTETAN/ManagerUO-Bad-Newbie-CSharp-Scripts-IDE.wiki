# UO.AddIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Готує іменований набір речей, які слід пропускати під час пошуку: наприклад, не підбирати золото або вибирати речі певного кольору. Правило задається type і hue, тому поширюється на всі відповідні об'єкти, включаючи пізніше. Після налаштування увімкніть набір через SelectIgnoreList.

## Точний синтаксис

```text
UO.AddIgnoreList(list:Any, type:Any) -> Unit
UO.AddIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Параметри

- `list` — Довільне непусте ім'я, наприклад, "loot_skip". Ім'я не враховує регістру. Це не назва предмета, не контейнера serial і не ім'я FindList.
- `type` — Graphic/type об'єкта або body mobile. Наприклад 0x0EED – золото, 0x0191 – жіноче людське тіло. Число або числовий рядок ("0x0EED", "3821"); -1/інше негативне/0xFFFF - будь-який type. Значення більші за 65535 неприпустимі. Для кількох type додайте кілька правил.
- `color` — Hue: 0 – лише незабарвлені, 0x0044 – приклад точного кольору; негативне або 0xFFFF - будь-який. Значення більші за 65535 неприпустимі. У Add за замовчуванням -1. Type та hue всередині одного правила з'єднуються умовою І; різні правила - АБО.

## Повертає

Unit - значення немає. Використовуйте окремий рядок без VAR result = і без перевірки =True. Команда змінює локальний фільтр; не повертає кількість предметів і не надсилає серверу.

## Поведінка

- Додає до списку, вказаного ПЕРШИМ аргументом, незалежно від обраного списку. Повторна чисельно однакова пара не дублюється.
- Цей список містить правила graphic/type + hue, а звичайний Ignore містить конкретні serial. Це різні фільтри: вони об'єднуються при підтримуючому їх пошуку. Об'єкти залишаються видимими та доступними прямому UseObject/MoveItem; це не Hide та не заборона дій.
- Ім'я списку не враховує регістр; пробіли з обох боків видаляються. Активний один іменований перелік, спочатку default. AddIgnoreList не вибирає його автоматично. SelectIgnoreList("") вимикає лише іменований фільтр.
- Правила діють нові пошуки, включаючи предмети, завантажені ПІСЛЯ їх додавання. Вже отриманий масив та попередній результат FindCount не перераховуються до нового пошуку. Не вибирайте список із правилом -1,-1, якщо не хочете виключити все.
- Фільтр враховують FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx та розширені вибірки GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, де його передбачено, обходить і serial, і type/hue. Повний перелік GetContent/GetEquipment, GetWorldItems() без аргументів та словесний FindMobile(human,near,...) не використовують ці правила.
- GetIgnoreList повертає тільки явно додані serial; рядки іменованого списку до цього масиву не входять. IgnoreReset очищає весь serial-фільтр, IgnoreOff(serial) знімає одне serial-виключення; іменовані правила зберігаються. ClearIgnoreList() без аргументів очищає обидва види.
- Стан належить загальному стану скриптів профілю клієнта; зміна впливає інші скрипти з цим станом. Установки входять у знімок, що зберігається. Після зміни правил інший скрипт може вже виконувати пошук зі знятим раніше знімком наступний пошук побачить оновлення.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ExecuteLegacyManualAlias

Розбирає ім'я списку та числові аргументи; викликає Add/Remove/Clear або змінює SelectedIgnoreList.

Unit: значення немає. Не запитує сервер та не переміщає предмети.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. FilterFor

Пошук один раз отримує незмінний знімок вибраного списку.

Набір serial не розростається під час завантаження нових предметів. Порожнє ім'я вимикає іменований фільтр.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `FilterFor`.

#### 3. Matches

Перевіряє точний type/hue та маски будь-якого type/hue.

Числові пари перевіряються без розбору рядків кожному об'єкті.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `Matches`.

#### 4. FindType

Поєднує правила вибраного списку з serial-фільтром та іншими умовами пошуку.

Виключений об'єкт не потрапляє у новий результат/лічильник.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 5. FindList

Застосовує знімок того ж самого фільтра до рядків обраного FindList.

Режим includeIgnored оминає і іменовані правила, і serial-виключення.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

У прикладах конфігурація списку відокремлена від його включення та пошуку. Назви списків довільні; 0x0EED - graphic золота, а не ID окремої стопки.


## Приклади

### Пропускати всі чарки золота при пошуку на землі

```vb
SUB Main()
    UO.AddIgnoreList("loot_skip", 0x0EED)
    UO.SelectIgnoreList("loot_skip")
    # Шукаємо будь-який type, що залишився, а не конкретне золото.
    VAR item = UO.FindType(-1, -1, "ground")
    IF item = "" THEN
        UO.Print("No unignored ground object found")
        RETURN
    END IF
    UO.AddObject("next_loot", item)
END SUB
```

**Пояснення параметрів і виконання:**

- loot_skip – назва набору. Пропущений color означає будь-який hue. FindType повертає hex-рядок ID або порожній рядок; тут результат зберігається під next_loot, а предмет не переміщується. Пошук землі може знайти і mobile.

### Виключити лише одне забарвлення роби

```vb
SUB Main()
    # 0x1F03 - graphic Роби; 0x0044 — приклад забарвлення, що захищається. Робу іншого hue пошук допускає. Це захист від вибору фільтруючим пошуком, не від прямого MoveItem за відомим ID.
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044)
    UO.SelectIgnoreList("keep_colored")
    VAR robe = UO.FindType(0x1F03, -1, "backpack")
    IF robe <> "" THEN
        UO.AddObject("candidate_robe", robe)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0x1F03 - graphic Роби; 0x0044 — приклад забарвлення, що захищається. Робу іншого hue пошук допускає. Це захист від вибору фільтруючим пошуком, не від прямого MoveItem за відомим ID.

### Створити два незалежні набори та включити один

```vb
SUB Main()
    UO.AddIgnoreList("skip_gold", 0x0EED)
    UO.AddIgnoreList("skip_robes", 0x1F03)
    UO.SelectIgnoreList("skip_gold")
    # Поки що виключено лише золото. Це не поєднання двох списків.
    UO.SelectIgnoreList("skip_robes")
    # Тепер виключено роби; фільтр золота не активний.
END SUB
```

**Пояснення параметрів і виконання:**

- Правила зберігаються у обох списках. Щоб виключати і золото, і роби одночасно, додайте обидва type до одного списку.

---

[ru](API-UO-AddIgnoreList) · [en](API-UO-AddIgnoreList-en) · [uk](API-UO-AddIgnoreList-uk) · [de](API-UO-AddIgnoreList-de) · [fr](API-UO-AddIgnoreList-fr) · [it](API-UO-AddIgnoreList-it) · [es](API-UO-AddIgnoreList-es) · [zh-tw](API-UO-AddIgnoreList-zh-tw) · [ja](API-UO-AddIgnoreList-ja) · [ko](API-UO-AddIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
