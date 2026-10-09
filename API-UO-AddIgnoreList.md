# UO.AddIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Готовит именованный набор вещей, которые следует пропускать при поиске: например, не подбирать золото либо не выбирать вещи определённого цвета. Правило задаётся по type и hue, поэтому распространяется на все подходящие объекты, включая появившиеся позднее. После настройки включите набор через SelectIgnoreList.

## Точный синтаксис

```text
UO.AddIgnoreList(list:Any, type:Any) -> Unit
UO.AddIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Параметры

- `list` — Произвольное непустое имя, например "loot_skip". Имя не учитывает регистр. Это не имя предмета, не serial контейнера и не имя FindList.
- `type` — Graphic/type предмета либо body mobile. Например 0x0EED — золото, 0x0191 — женское человеческое тело. Число или числовая строка ("0x0EED", "3821"); -1/другое отрицательное/0xFFFF — любой type. Значения больше 65535 недопустимы. Для нескольких type добавьте несколько правил.
- `color` — Hue: 0 — только неокрашенные, 0x0044 — пример точного цвета; отрицательное или 0xFFFF — любой. Значения больше 65535 недопустимы. В Add по умолчанию -1. Type и hue внутри одного правила соединяются условием И; разные правила — ИЛИ.

## Возвращает

Unit — значения нет. Используйте отдельной строкой без VAR result = и без проверки =True. Команда изменяет локальный фильтр; не возвращает число предметов и ничего не отправляет серверу.

## Поведение

- Добавляет в список, указанный ПЕРВЫМ аргументом, независимо от текущего выбранного списка. Повторная численно одинаковая пара не дублируется.
- Именованный список содержит правила graphic/type + hue, а обычный Ignore содержит конкретные serial. Это разные фильтры: они объединяются при поддерживающем их поиске. Объекты остаются видимыми и доступными прямому UseObject/MoveItem; это не Hide и не запрет действий.
- Имя списка не учитывает регистр; пробелы по краям удаляются. Активен один именованный список, первоначально default. AddIgnoreList не выбирает его автоматически. SelectIgnoreList("") отключает только именованный фильтр.
- Правила действуют на новые поиски, включая предметы, загруженные ПОСЛЕ их добавления. Уже полученный массив и предыдущий результат FindCount не пересчитываются до нового поиска. Не выбирайте список с правилом -1,-1, если не хотите исключить всё.
- Фильтр учитывают FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx и расширенные выборки GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, где он предусмотрен, обходит и serial, и type/hue. Полное перечисление GetContent/GetEquipment, GetWorldItems() без аргументов и словесный FindMobile(human,near,...) не используют эти правила.
- GetIgnoreList возвращает только явно добавленные serial; строки именованного списка в этот массив не входят. IgnoreReset очищает весь serial-фильтр, IgnoreOff(serial) снимает одно serial-исключение; именованные правила сохраняются. ClearIgnoreList() без аргументов очищает оба вида.
- Состояние принадлежит общему состоянию скриптов профиля клиента; изменение влияет на другие скрипты с этим состоянием. Настройки входят в сохраняемый снимок. После изменения правил другой скрипт может уже выполнять поиск со снятым ранее снимком — следующий поиск увидит обновление.

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. ExecuteLegacyManualAlias

Разбирает имя списка и числовые аргументы; вызывает Add/Remove/Clear либо меняет SelectedIgnoreList.

Unit: значения нет. Не запрашивает сервер и не перемещает предметы.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. FilterFor

Поиск один раз получает неизменяемый снимок выбранного списка.

Набор serial не разрастается при загрузке новых предметов. Пустое имя отключает именованный фильтр.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `FilterFor`.

#### 3. Matches

Проверяет точный type/hue и маски любого type/hue.

Числовые пары проверяются без разбора строк на каждом объекте.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `Matches`.

#### 4. FindType

Совмещает правила выбранного списка с serial-фильтром и остальными условиями поиска.

Исключённый объект не попадает в новый результат/счётчик.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 5. FindList

Применяет снимок того же именованного фильтра к строкам выбранного FindList.

Режим includeIgnored обходит и именованные правила, и serial-исключения.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

В примерах конфигурация списка отделена от его включения и от поиска. Названия списков произвольные; 0x0EED — graphic золота, а не ID отдельной стопки.


## Примеры

### Пропускать все стопки золота при поиске на земле

```vb
SUB Main()
    UO.AddIgnoreList("loot_skip", 0x0EED)
    UO.SelectIgnoreList("loot_skip")
    # Ищем любой оставшийся type, а не конкретное золото.
    VAR item = UO.FindType(-1, -1, "ground")
    IF item = "" THEN
        UO.Print("No unignored ground object found")
        RETURN
    END IF
    UO.AddObject("next_loot", item)
END SUB
```

**Разбор параметров и выполнения:**

- loot_skip — название набора. Пропущенный color означает любой hue. FindType возвращает hex-строку ID или пустую строку; здесь результат сохраняется под next_loot, а предмет не перемещается. Поиск земли может найти и mobile.

### Исключить только одну окраску робы

```vb
SUB Main()
    # 0x1F03 — graphic робы; 0x0044 — пример защищаемой окраски. Робу другого hue поиск допускает. Это защита от выбора фильтрующим поиском, не от прямого MoveItem по известному ID.
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044)
    UO.SelectIgnoreList("keep_colored")
    VAR robe = UO.FindType(0x1F03, -1, "backpack")
    IF robe <> "" THEN
        UO.AddObject("candidate_robe", robe)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 0x1F03 — graphic робы; 0x0044 — пример защищаемой окраски. Робу другого hue поиск допускает. Это защита от выбора фильтрующим поиском, не от прямого MoveItem по известному ID.

### Создать два независимых набора и включить один

```vb
SUB Main()
    UO.AddIgnoreList("skip_gold", 0x0EED)
    UO.AddIgnoreList("skip_robes", 0x1F03)
    UO.SelectIgnoreList("skip_gold")
    # Пока исключено только золото. Это не объединение двух списков.
    UO.SelectIgnoreList("skip_robes")
    # Теперь исключены робы; фильтр золота больше не активен.
END SUB
```

**Разбор параметров и выполнения:**

- Правила хранятся в обоих списках. Чтобы исключать и золото, и робы одновременно, добавьте оба type в один список.

---

[ru](API-UO-AddIgnoreList) · [en](API-UO-AddIgnoreList-en) · [uk](API-UO-AddIgnoreList-uk) · [de](API-UO-AddIgnoreList-de) · [fr](API-UO-AddIgnoreList-fr) · [it](API-UO-AddIgnoreList-it) · [es](API-UO-AddIgnoreList-es) · [zh-tw](API-UO-AddIgnoreList-zh-tw) · [ja](API-UO-AddIgnoreList-ja) · [ko](API-UO-AddIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
