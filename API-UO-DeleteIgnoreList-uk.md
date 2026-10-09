# UO.DeleteIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє весь іменований фільтр чи вибрані правила усередині нього. Використовуйте, коли певний type або hue знову потрібно допускати до пошуку, зберігши решту винятків.

## Точний синтаксис

```text
UO.DeleteIgnoreList(list:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Параметри

- `list` — Довільне непусте ім'я, наприклад, "loot_skip". Ім'я не враховує регістру. Це не назва предмета, не контейнера serial і не ім'я FindList.
- `type` — Graphic/type об'єкта або body mobile. Наприклад 0x0EED – золото, 0x0191 – жіноче людське тіло. Число або числовий рядок ("0x0EED", "3821"); -1/інше негативне/0xFFFF - будь-який type. Значення більші за 65535 неприпустимі. Для кількох type додайте кілька правил. Якщо не передано – видалити весь список; якщо передано без color - всі правила саме цього type.
- `color` — Hue: 0 – лише незабарвлені, 0x0044 – приклад точного кольору; негативне або 0xFFFF - будь-який. Значення більші за 65535 неприпустимі. У Add за замовчуванням -1. Type та hue всередині одного правила з'єднуються умовою І; різні правила - АБО. При видаленні задає точну маску правила; -1 видаляє правило «будь-який колір», а не всі окремі кольори.

## Повертає

Unit - значення немає. Використовуйте окремий рядок без VAR result = і без перевірки =True. Команда змінює локальний фільтр; не повертає кількість предметів і не надсилає серверу.

## Поведінка

- Число 3821 та рядок "0x0EED" позначають один type. Вилучення неіснуючого правила нічого не змінює. Ім'я вибраного списку зберігається, навіть якщо сам список видалено; він стає порожнім.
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

### Видалити весь набір

```vb
SUB Main()
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.SelectIgnoreList("temporary")
    UO.DeleteIgnoreList("temporary")
    VAR gold = UO.FindType(0x0EED, -1, "ground")
    # Тепер результат залежить від світу та звичайних serial-виключень.
END SUB
```

**Пояснення параметрів і виконання:**

- Видаляється лише temporary. Інші списки та Ignore(serial) зберігаються.

### Дозволити всі забарвлення одного type

```vb
SUB Main()
    # Видалено обидва правила роби, правило золота залишилося. Загальне правило -1,type-any іншого виду, якщо було додано, не видаляється.
    UO.AddIgnoreList("sort", 0x1F03, 0)
    UO.AddIgnoreList("sort", 0x1F03, 0x0044)
    UO.AddIgnoreList("sort", 0x0EED)
    UO.DeleteIgnoreList("sort", 0x1F03)
    UO.SelectIgnoreList("sort")
END SUB
```

**Пояснення параметрів і виконання:**

- Видалено обидва правила роби, правило золота залишилося. Загальне правило -1,type-any іншого виду, якщо було додано, не видаляється.

### Видалити лише правило точного кольору

```vb
SUB Main()
    # 68 = 0x0044: числові форми збігаються. Незабарвлені роби залишаються виключеними. Якщо ще є правило цього type з hue=-1, воно продовжить виключати і колір 68.
    UO.AddIgnoreList("robes", 0x1F03, 0)
    UO.AddIgnoreList("robes", 0x1F03, 0x0044)
    UO.DeleteIgnoreList("robes", "0x1F03", 68)
    UO.SelectIgnoreList("robes")
    VAR robe = UO.FindType(0x1F03, 0x0044, "backpack")
END SUB
```

**Пояснення параметрів і виконання:**

- 68 = 0x0044: числові форми збігаються. Незабарвлені роби залишаються виключеними. Якщо ще є правило цього type з hue=-1, воно продовжить виключати і колір 68.

---

[ru](API-UO-DeleteIgnoreList) · [en](API-UO-DeleteIgnoreList-en) · [uk](API-UO-DeleteIgnoreList-uk) · [de](API-UO-DeleteIgnoreList-de) · [fr](API-UO-DeleteIgnoreList-fr) · [it](API-UO-DeleteIgnoreList-it) · [es](API-UO-DeleteIgnoreList-es) · [zh-tw](API-UO-DeleteIgnoreList-zh-tw) · [ja](API-UO-DeleteIgnoreList-ja) · [ko](API-UO-DeleteIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
