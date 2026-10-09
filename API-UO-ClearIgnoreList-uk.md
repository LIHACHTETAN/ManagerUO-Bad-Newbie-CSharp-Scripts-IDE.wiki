# UO.ClearIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Скидає винятки пошуку. З ім'ям лише один набір type/hue. Без аргументів - усі іменовані набори та всі serial, додані через Ignore. Корисно розпочати нове сортування із чистими правилами.

## Точний синтаксис

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```

## Параметри

- `list` — Довільне непусте ім'я, наприклад, "loot_skip". Ім'я не враховує регістру. Це не назва предмета, не контейнера serial і не ім'я FindList. Необов'язковий. Його відсутність означає загальне скидання, а не лише активний список.

## Повертає

Unit - значення немає. Використовуйте окремий рядок без VAR result = і без перевірки =True. Команда змінює локальний фільтр; не повертає кількість предметів і не надсилає серверу.

## Поведінка

- ClearIgnoreList("name") за результатом рівнозначний DeleteIgnoreList("name"). Порожній рядок тут неприпустимий; Використовуйте SelectIgnoreList("") для вимкнення без видалення.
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

### Очистити тимчасовий набір, зберігши інші

```vb
SUB Main()
    # Видалений temporary, keep продовжує виключати роби. Звичайний список serial не очищується.
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.AddIgnoreList("keep", 0x1F03)
    UO.ClearIgnoreList("temporary")
    UO.SelectIgnoreList("keep")
END SUB
```

**Пояснення параметрів і виконання:**

- Видалений temporary, keep продовжує виключати роби. Звичайний список serial не очищується.

### Розпочати пошук без колишніх винятків

```vb
SUB Main()
    # Без аргументів знімаються обидва види винятків. Старі змінні/масиви не очищаються. Новий FindType наново формує результат.
    UO.ClearIgnoreList()
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item <> "" THEN
        UO.AddObject("fresh_gold", item)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Без аргументів знімаються обидва види винятків. Старі змінні/масиви не очищаються. Новий FindType наново формує результат.

### Замінити вміст набору

```vb
SUB Main()
    # Старі правила sorting видалені до додавання нових: все золото і лише забарвлення 0x0044 у роби. Між окремими командами інший скрипт може бачити проміжний стан.
    UO.ClearIgnoreList("sorting")
    UO.AddIgnoreList("sorting", 0x0EED)
    UO.AddIgnoreList("sorting", 0x1F03, 0x0044)
    UO.SelectIgnoreList("sorting")
END SUB
```

**Пояснення параметрів і виконання:**

- Старі правила sorting видалені до додавання нових: все золото і лише забарвлення 0x0044 у роби. Між окремими командами інший скрипт може бачити проміжний стан.

---

[ru](API-UO-ClearIgnoreList) · [en](API-UO-ClearIgnoreList-en) · [uk](API-UO-ClearIgnoreList-uk) · [de](API-UO-ClearIgnoreList-de) · [fr](API-UO-ClearIgnoreList-fr) · [it](API-UO-ClearIgnoreList-it) · [es](API-UO-ClearIgnoreList-es) · [zh-tw](API-UO-ClearIgnoreList-zh-tw) · [ja](API-UO-ClearIgnoreList-ja) · [ko](API-UO-ClearIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
