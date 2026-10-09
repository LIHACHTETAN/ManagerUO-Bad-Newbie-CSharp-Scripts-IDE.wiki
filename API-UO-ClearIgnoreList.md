# UO.ClearIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Сбрасывает исключения поиска. С именем — только один набор type/hue. Без аргументов — все именованные наборы и все serial, добавленные через Ignore. Полезно начать новую сортировку с чистыми правилами.

## Точный синтаксис

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```

## Параметры

- `list` — Произвольное непустое имя, например "loot_skip". Имя не учитывает регистр. Это не имя предмета, не serial контейнера и не имя FindList. Необязателен. Его отсутствие означает общий сброс, а не только активный список.

## Возвращает

Unit — значения нет. Используйте отдельной строкой без VAR result = и без проверки =True. Команда изменяет локальный фильтр; не возвращает число предметов и ничего не отправляет серверу.

## Поведение

- ClearIgnoreList("name") по результату равнозначен DeleteIgnoreList("name"). Пустая строка здесь недопустима; для отключения без удаления используйте SelectIgnoreList("").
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

### Очистить временный набор, сохранив остальные

```vb
SUB Main()
    # Удалён temporary, keep продолжает исключать робы. Обычный список serial не очищается.
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.AddIgnoreList("keep", 0x1F03)
    UO.ClearIgnoreList("temporary")
    UO.SelectIgnoreList("keep")
END SUB
```

**Разбор параметров и выполнения:**

- Удалён temporary, keep продолжает исключать робы. Обычный список serial не очищается.

### Начать поиск без прежних исключений

```vb
SUB Main()
    # Без аргументов снимаются оба вида исключений. Старые переменные/массивы не очищаются. Новый FindType заново формирует результат.
    UO.ClearIgnoreList()
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item <> "" THEN
        UO.AddObject("fresh_gold", item)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Без аргументов снимаются оба вида исключений. Старые переменные/массивы не очищаются. Новый FindType заново формирует результат.

### Заменить содержимое набора

```vb
SUB Main()
    # Старые правила sorting удалены до добавления новых: всё золото и только окраска 0x0044 у робы. Между отдельными командами другой скрипт может увидеть промежуточное состояние.
    UO.ClearIgnoreList("sorting")
    UO.AddIgnoreList("sorting", 0x0EED)
    UO.AddIgnoreList("sorting", 0x1F03, 0x0044)
    UO.SelectIgnoreList("sorting")
END SUB
```

**Разбор параметров и выполнения:**

- Старые правила sorting удалены до добавления новых: всё золото и только окраска 0x0044 у робы. Между отдельными командами другой скрипт может увидеть промежуточное состояние.

---

[ru](API-UO-ClearIgnoreList) · [en](API-UO-ClearIgnoreList-en) · [uk](API-UO-ClearIgnoreList-uk) · [de](API-UO-ClearIgnoreList-de) · [fr](API-UO-ClearIgnoreList-fr) · [it](API-UO-ClearIgnoreList-it) · [es](API-UO-ClearIgnoreList-es) · [zh-tw](API-UO-ClearIgnoreList-zh-tw) · [ja](API-UO-ClearIgnoreList-ja) · [ko](API-UO-ClearIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
