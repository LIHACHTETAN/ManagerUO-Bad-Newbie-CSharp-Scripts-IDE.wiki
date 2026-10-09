# UO.DeleteIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет весь именованный фильтр либо выбранные правила внутри него. Используйте, когда определённый type или hue снова нужно допускать к поиску, сохранив остальные исключения.

## Точный синтаксис

```text
UO.DeleteIgnoreList(list:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Параметры

- `list` — Произвольное непустое имя, например "loot_skip". Имя не учитывает регистр. Это не имя предмета, не serial контейнера и не имя FindList.
- `type` — Graphic/type предмета либо body mobile. Например 0x0EED — золото, 0x0191 — женское человеческое тело. Число или числовая строка ("0x0EED", "3821"); -1/другое отрицательное/0xFFFF — любой type. Значения больше 65535 недопустимы. Для нескольких type добавьте несколько правил. Если не передан — удалить весь список; если передан без color — все правила именно этого type.
- `color` — Hue: 0 — только неокрашенные, 0x0044 — пример точного цвета; отрицательное или 0xFFFF — любой. Значения больше 65535 недопустимы. В Add по умолчанию -1. Type и hue внутри одного правила соединяются условием И; разные правила — ИЛИ. При удалении задаёт точную маску правила; -1 удаляет правило «любой цвет», а не все отдельные цвета.

## Возвращает

Unit — значения нет. Используйте отдельной строкой без VAR result = и без проверки =True. Команда изменяет локальный фильтр; не возвращает число предметов и ничего не отправляет серверу.

## Поведение

- Число 3821 и строка "0x0EED" обозначают один type. Удаление несуществующего правила ничего не меняет. Имя выбранного списка сохраняется, даже если сам список удалён; он становится пустым.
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

### Удалить весь набор

```vb
SUB Main()
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.SelectIgnoreList("temporary")
    UO.DeleteIgnoreList("temporary")
    VAR gold = UO.FindType(0x0EED, -1, "ground")
    # Теперь результат зависит от мира и обычных serial-исключений.
END SUB
```

**Разбор параметров и выполнения:**

- Удаляется только temporary. Другие списки и Ignore(serial) сохраняются.

### Разрешить все окраски одного type

```vb
SUB Main()
    # Удалены оба правила робы, правило золота осталось. Общее правило -1,type-any другого вида, если было добавлено, само не удаляется.
    UO.AddIgnoreList("sort", 0x1F03, 0)
    UO.AddIgnoreList("sort", 0x1F03, 0x0044)
    UO.AddIgnoreList("sort", 0x0EED)
    UO.DeleteIgnoreList("sort", 0x1F03)
    UO.SelectIgnoreList("sort")
END SUB
```

**Разбор параметров и выполнения:**

- Удалены оба правила робы, правило золота осталось. Общее правило -1,type-any другого вида, если было добавлено, само не удаляется.

### Удалить только правило точного цвета

```vb
SUB Main()
    # 68 = 0x0044: числовые формы совпадают. Неокрашенные робы остаются исключены. Если существует ещё правило этого type с hue=-1, оно продолжит исключать и цвет 68.
    UO.AddIgnoreList("robes", 0x1F03, 0)
    UO.AddIgnoreList("robes", 0x1F03, 0x0044)
    UO.DeleteIgnoreList("robes", "0x1F03", 68)
    UO.SelectIgnoreList("robes")
    VAR robe = UO.FindType(0x1F03, 0x0044, "backpack")
END SUB
```

**Разбор параметров и выполнения:**

- 68 = 0x0044: числовые формы совпадают. Неокрашенные робы остаются исключены. Если существует ещё правило этого type с hue=-1, оно продолжит исключать и цвет 68.

---

[ru](API-UO-DeleteIgnoreList) · [en](API-UO-DeleteIgnoreList-en) · [uk](API-UO-DeleteIgnoreList-uk) · [de](API-UO-DeleteIgnoreList-de) · [fr](API-UO-DeleteIgnoreList-fr) · [it](API-UO-DeleteIgnoreList-it) · [es](API-UO-DeleteIgnoreList-es) · [zh-tw](API-UO-DeleteIgnoreList-zh-tw) · [ja](API-UO-DeleteIgnoreList-ja) · [ko](API-UO-DeleteIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
