[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Runtime API — Пошук предметів

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](UO-Topic-search#uo-addfindlist)

[Пошук](UO-Topic-search)

Додає властивості предмета до пошуку у вказаний список.

<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](UO-Topic-search#uo-clearfindlist)

[Пошук](UO-Topic-search)

Очищає набір для пошуку.

<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](UO-Topic-search#uo-deletefindlist)

[Пошук](UO-Topic-search)

Видаляє зазначені властивості із вказаного набору для пошуку.

<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](UO-Topic-search#uo-findanytype)

[Пошук](UO-Topic-search)

Шукає найближчого завантаженого ПЕРСОНАЖУ (mobile) за однією або декількома body/graphic. Предмети, золото та вміст контейнерів ця реалізація не перебирає. Повертає serial, або 0 за відсутності результату. Приймає від 2 до 32 аргументів: distance і до 31 значення type; підтримується об'єднана маска у рядку/масиві. Враховуються відстань та Ignore, результати сортуються по відстані та serial; свій персонаж не виключається автоматично. Це не масив результатів.

<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](UO-Topic-search#uo-findatcoord)

[Пошук](UO-Topic-search)

Шукає всі об'єкти у зазначених світових координатах ( X , Y ) і повертає ID останнього знайденого об'єкта.

<a id="api-uo-findcount"></a>
### [UO.FindCount](UO-Topic-search#uo-findcount)

[Пошук](UO-Topic-search)

Повертає кількість знайдених предметів після останнього виклику FindType , FindTypeEx або FindTypesArrayEx .

<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](UO-Topic-search#uo-findfullquantity)

[Пошук](UO-Topic-search)

Повертає загальну кількість знайдених предметів після останнього пошуку, включаючи вміст стеків.

<a id="api-uo-findlist"></a>
### [UO.FindList](UO-Topic-search#uo-findlist)

[Пошук](UO-Topic-search)

Вирішує іменований список, створений у стані виконання, а потім виконує те саме ядро ​​пошуку, яке використовується FindType/FindNotoriety. Назва списку не розглядається як число type string.

<a id="api-uo-findman"></a>
### [UO.FindMan](UO-Topic-search-Part-2#uo-findman)

[Пошук](UO-Topic-search)

Scans loaded mobiles only and applies notoriety, distance, nearest, Z/body/color/self and Ignore filters supported by the selected overload.

<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](UO-Topic-search-Part-2#uo-findnotoriety)

[Пошук](UO-Topic-search)

Scans loaded World.Mobiles using the real Mobile.Notoriety field, body/type, distance/Z and Ignore rules. The registered result uses first-match semantics unless nearest ordering is requested.

<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](UO-Topic-search-Part-2#uo-findquantity)

[Пошук](UO-Topic-search)

Повертає розмір стека (кількість) останнього знайденого предмета.

<a id="api-uo-findtype"></a>
### [UO.FindType](UO-Topic-search-Part-2#uo-findtype)

[Пошук](UO-Topic-search)

Запускає спільне ядро ​​пошуку за запитом type/колір/контейнер і додаткові фільтри відстані/відомості/найближчого. Ignore, FindDistance та FindVertical дотримуються, якщо перевантаження не замінює їх явно.

<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](UO-Topic-search-Part-2#uo-findtypeex)

[Пошук](UO-Topic-search)

Шукає об'єкти із зазначеним типом ObjType та кольором Color у заданому контейнері Container.

<a id="api-uo-findvertical"></a>
### [UO.FindVertical](UO-Topic-search-Part-2#uo-findvertical)

[Пошук](UO-Topic-search)

Отримує або встановлює спільний вертикальний допуск, який використовується операціями Search Core на основі ground, наприклад `FindType`, `FindTypeEx` та `FindTypesArrayEx`, коли перевантаження не забезпечує власного явного обмеження Z. Значення профілю/часу виконання за замовчуванням — **2**.

<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](UO-Topic-search-Part-2#uo-getfindedlist)

[Пошук](UO-Topic-search)

Returns the found-list data directly as a C# Array. This adapts the historical Pascal var/out parameter instead of pretending to mutate an input argument.

<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](UO-Topic-search-Part-2#uo-infofindlist)

[Пошук](UO-Topic-search)

Друкує вміст локального списку AddFindList через роздільник |. Чи не запускає пошук предметів.
