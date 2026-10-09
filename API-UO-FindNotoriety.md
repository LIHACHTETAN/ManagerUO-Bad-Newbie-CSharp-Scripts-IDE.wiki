# UO.FindNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Ищет другого mobile по одному body/type и разрешённой notoriety. Подходит, когда нужен определённый вид персонажа с нужным отношением; расширенные формы позволяют ограничить радиус, высоту и hue. Это только выбор объекта, не атака.

## Точный синтаксис

```text
UO.FindNotoriety(type:Any, notoriety:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any, container:Any) -> Any
```

## Параметры

- `type` — Один числовой graphic тела или hex-строка; не serial, не type надетой вещи и не массив. 0x0190 (400) — мужчина-человек, 0x0191 (401) — женщина-человек; это разные точные фильтры. Для двух body нужны отдельные вызовы или GetMobiles с маской. -1 или 0xFFFF — любое тело.
- `notoriety` — Статус отношения к персонажу, полученный от сервера: 0 — неизвестный, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable. Число означает один статус; "5|6" или массив чисел — любой из перечисленных. Это не цвет одежды и не класс. Отрицательное число (обычно -1), 0xFFFF, "any", пустая строка или пустой массив отдельно отключают этот фильтр. Некорректная строка без допустимых чисел не находит никого. Порядок статусов приоритет не задаёт. Фильтр 5 выбирает Enemy, а не автоматически любого NPC/монстра; реальные значения зависят от сервера. Несколько значений объединяются как OR: число 5, строка "5|6" либо плоский массив чисел/числовых строк. Можно смешать плоский массив и отдельные аргументы. Порядок значений приоритет не задаёт. Нечисловые токены исключаются; полностью ошибочная маска не находит ничего. Вложенные массивы не являются числами и игнорируются как ошибочные элементы; многомерные маски не поддерживаются. Особенность двухаргументной числовой формы: только отрицательный код отключает фильтр, числовой 0xFFFF считается буквальным кодом и обычно не находит никого.
- `distance` — Горизонтальный радиус в клетках включительно: 5 допускает расстояние 0..5. Расстояние — max(abs(dx),abs(dy)), поэтому соседняя диагональ тоже 1. По умолчанию или при отрицательном числе берётся UO.FindDistance(), а не безлимитный поиск. 0 оставляет ту же клетку X/Y. Не длина маршрута; препятствия и этажи этим параметром не проверяются.
- `nearest` — FALSE/0 по умолчанию: первый подходящий в порядке перечисления мира, без гарантии ближайшего или меньшего ID. TRUE/1: ближайший, при равенстве меньший serial.
- `maxZ` — Максимум abs(Z цели - Z своего персонажа) включительно, в единицах Z мира. Это не число этажей и не клетки X/Y. maxZ=4 при Z игрока 10 допускает Z цели 6..14; 0 требует ровно одинаковую высоту. По умолчанию/при отрицательном числе берётся UO.FindVertical(). На лестнице равная Z может исключить нужную цель. Даже малая разность Z не доказывает доступность этажа.
- `color` — Hue самого mobile: Integer или числовая/hex-строка. Отрицательное число (-1 по умолчанию) и 0xFFFF — любой hue; 0 — именно hue 0, а не любое значение. Не цвет полоски notoriety и не оттенок одежды. Цвет надетой вещи этот параметр не проверяет.
- `container` — Отсутствует по умолчанию: мир. При указании допустимы ground/"ground"/UO.Ground(), числа 0/1, а также -1/"my" как совместимые обозначения мира именно в этой команде. Явный serial контейнера или "backpack" возвращает 0: внутри контейнера нет mobiles. Не добавляет поиск вещей.

## Возвращает

Integer — serial выбранного mobile или 0, если подходящего нет. Это ID, а не graphic/type, число найденных объектов или TRUE/FALSE: используйте IF found <> 0 THEN, не found = TRUE. Найденный ID можно передать UO.AddObject, UO.Attack или UO.Follow, но каждое игровое действие вызывается отдельно.

## Поведение

- Поиск читает только mobiles, уже загруженные клиентом; уничтоженные записи и Ignore исключены. Сам вызов не открывает target, не атакует, не идёт к цели и не запрашивает у сервера удалённые объекты.
- Расстояние — геометрическое max(abs(dx),abs(dy)), не длина маршрута. Близость не гарантирует отсутствие стены или доступность другого этажа. Состояние может измениться после возврата.
- Жизнь, скрытность и линия обзора автоматически не проверяются. Если они важны, используйте GetMobiles с aliveOnly/visibleOnly либо свои проверки. Наличие у сервера статуса Enemy не делает любого NPC подходящим.
- От 2 до 7 аргументов. Для передачи maxZ нужно указать предыдущие distance и nearest. Для нескольких notoriety в этой команде используйте одну маску "5|6" или плоский массив во втором аргументе; третий аргумент — distance, не второй статус.
- Важное различие форм: два аргумента с ЧИСЛОВОЙ notoriety вызывают bridge.FindNotoriety, сбрасывают старые FindItem/FindCount/GetFoundItems и записывают все совпадения. Два аргумента со СТРОКОЙ/МАССИВОМ, а также любые формы с 3..7 аргументами возвращают только ID, сохраняя прежние поля Find*. Не читайте FindCount как итог расширенного запроса.
- Все формы исключают self и Ignore, используют предел Z; фильтры жив/видим и линия обзора отсутствуют. Отсутствие совпадений возвращает 0. Нечитаемый type/distance/maxZ/color вызывает ошибку преобразования.

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. RegisterCompactSearchApi

Регистрирует точное число аргументов и имена параметров.

Параметры не превращаются в параметры другой команды с похожим названием.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. CompactFindNotoriety

Подготавливает маску и ограничения запроса.

Возвращает первый подходящий serial или Integer 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindNotoriety`.

#### 3. ParseIntMask

Преобразует скаляры и элементы плоской маски в множество целых чисел.

Полностью ошибочная маска получает маркер отсутствия совпадений; вложенный массив не превращается в 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. FindNotoriety

Для двух аргументов с числовой notoriety сбрасывает Find* и регистрирует все подходящие mobiles.

Возвращает первый найденный ID; учитывает FindDistance и FindVertical.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindNotoriety`.

#### 5. FindFilteredMobileSerial

Строка/массив notoriety или расширенная форма используют FilterMobiles и необязательную сортировку.

Возвращает ID/0, не меняя общие Find* результаты.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

Примеры показывают готовые процедуры и полные пользовательские функции; внутренние C#-методы отдельно из BASIC не вызываются.


## Примеры

### Посчитать мужчин и женщин с репутацией Enemy

```vb
SUB Main()
    # Числовая notoriety=5: каждый вызов заново заполняет Find*.
    VAR man = UO.FindNotoriety(0x0190, 5)
    VAR menCount = UO.FindCount()
    # Сохраняем первое количество ДО второго поиска.
    VAR woman = UO.FindNotoriety(0x0191, 5)
    VAR womenCount = UO.FindCount()
    UO.Print("Male humans: " + CStr(menCount))
    UO.Print("Female humans: " + CStr(womenCount))
    UO.Print("Total humans: " + CStr(menCount + womenCount))
END SUB
```

**Разбор параметров и выполнения:**

- 0x0190 (400) — мужское человеческое тело, 0x0191 (401) — женское. 5 — Enemy. Каждый вызов принимает ОДИН body; строка 0x0190|0x0191 в этой позиции не поддерживается. Используются текущие FindDistance/FindVertical.
- После второго вызова FindItem/FindCount/GetFoundItems относятся только к женским телам; первое количество сохранено в menCount. Возвращённые man/woman — первый serial или 0, не количество. NPC с такими телами тоже могут попасть в результат; призраки и другие расы в эти два body не входят.

### Ближайший из двух статусов с ограничением высоты

```vb
SUB Main()
    # Любой body; Enemy/Murderer; радиус 12; ближайший; |dZ|<=4.
    VAR found = UO.FindNotoriety(-1, "5|6", 12, TRUE, 4, -1, ground)
    IF found <> 0 THEN
        UO.AddObject("near_enemy", found)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- -1 в первом параметре — любое тело; -1 в шестом — любой hue. ground — мир. FindCount после этой формы не обновлён; используйте found.

### Массив статусов во втором параметре

```vb
SUB Main()
    DIM allowed[1]
    allowed[0] = 5
    allowed[1] = 6
    VAR found = UO.FindNotoriety(0x0191, allowed)
    # Этот вариант возвращает ID, но не заменяет общий набор Find*.
    IF found <> 0 THEN
        UO.AddObject("allowed_mobile", found)
        UO.Print("Selected ID: " + CStr(found))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Массив содержит два кода. Отсутствующие хвостовые аргументы означают текущий радиус/Z, nearest=FALSE и любой hue. Это не запись UO.FindNotoriety(type,5,6): там 6 было бы радиусом.

---

[ru](API-UO-FindNotoriety) · [en](API-UO-FindNotoriety-en) · [uk](API-UO-FindNotoriety-uk) · [de](API-UO-FindNotoriety-de) · [fr](API-UO-FindNotoriety-fr) · [it](API-UO-FindNotoriety-it) · [es](API-UO-FindNotoriety-es) · [zh-tw](API-UO-FindNotoriety-zh-tw) · [ja](API-UO-FindNotoriety-ja) · [ko](API-UO-FindNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
