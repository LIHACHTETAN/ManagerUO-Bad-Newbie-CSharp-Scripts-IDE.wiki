[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Runtime API — Пошук предметів

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](UO-Topic-search#uo-addfindlist)

[Пошук](UO-Topic-search)

Додає правило type/hue до іменованого набору для UO.FindList. Набір дозволяє повторно шукати кілька видів предметів або тіл mobiles і задавати пріоритет типів порядку додавання.


<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](UO-Topic-search#uo-clearfindlist)

[Пошук](UO-Topic-search)

Видаляє визначення одного найменованого набору пошуку або всіх наборів AddFindList поточного runtime. Використовується перед повторним налаштуванням фільтрів, щоб правила не накопичувалися.


<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](UO-Topic-search#uo-deletefindlist)

[Пошук](UO-Topic-search)

Видаляє всі визначення, що збігаються із зазначеним префіксом list, list/type або list/type/color. Дозволяє усунути один вид предметів або конкретний hue, зберігши інші правила набору.


<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](UO-Topic-search#uo-findanytype)

[Пошук](UO-Topic-search)

Знаходить найближчого завантаженого mobile з одним із заданих graphic тіла. Застосовується для пошуку певного виду істоти. Предмети в скрині чи землі ця команда не шукає: їм потрібні FindType/FindList.


<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](UO-Topic-search#uo-findatcoord)

[Пошук](UO-Topic-search)

Шукає завантажені об'єкти світу на одній точній клітинці X/Y поточної картки.


<a id="api-uo-findcount"></a>
### [UO.FindCount](UO-Topic-search#uo-findcount)

[Пошук](UO-Topic-search)

Читає кількість одиниць у зазначеній стопці, якщо передано ID. Форма без аргументів зберігає окреме значення: кількість об'єктів останнього пошуку.


<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](UO-Topic-search#uo-findfullquantity)

[Пошук](UO-Topic-search)

Читає загальну кількість одиниць у знімку останнього пошуку.


<a id="api-uo-findlist"></a>
### [UO.FindList](UO-Topic-search#uo-findlist)

[Пошук](UO-Topic-search)

Шукає завантажені предмети або mobiles за декількома type/hue. Повертає перший serial рядком та зберігає весь упорядкований результат для FindItem, FindCount та GetFoundItems.


<a id="api-uo-findman"></a>
### [UO.FindMan](UO-Topic-search-Part-2#uo-findman)

[Пошук](UO-Topic-search)

Знаходить один serial по notoriety, відстані, висоті, тілу та hue. Застосовується попереднього вибору мети без автоматичної атаки.


<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](UO-Topic-search-Part-2#uo-findnotoriety)

[Пошук](UO-Topic-search)

Шукає іншого mobile по одному body/type та дозволеної notoriety. Підходить, коли потрібний певний вид персонажа з необхідним ставленням; розширені форми дозволяють обмежити радіус, висоту та hue. Це лише вибір об'єкта, не атака.


<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](UO-Topic-search-Part-2#uo-findquantity)

[Пошук](UO-Topic-search)

Читає поточну кількість у першому результаті пошуку.


<a id="api-uo-findtype"></a>
### [UO.FindType](UO-Topic-search-Part-2#uo-findtype)

[Пошук](UO-Topic-search)

Шукає серед уже завантажених клієнтом предметів та персонажів. Можна шукати за типом, кольором, контейнером, відстанню та додатковими фільтрами. Результат - hex-рядок serial вибраного об'єкта; порожній рядок означає відсутність збігу. Команда сама не відкриває контейнери, не підбирає предмет та не атакує знайдену мету.


<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](UO-Topic-search-Part-2#uo-findtypeex)

[Пошук](UO-Topic-search)

Шукає одну графіку і колір у контейнері або землі і повертає один знайдений ID.


<a id="api-uo-findvertical"></a>
### [UO.FindVertical](UO-Topic-search-Part-2#uo-findvertical)

[Пошук](UO-Topic-search)

Читає або змінює допустиму різницю висоти під час пошуку за промовчанням.


<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](UO-Topic-search-Part-2#uo-getfindedlist)

[Пошук](UO-Topic-search)

Створює копію списку ID останнього звичайного пошуку.


<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](UO-Topic-search-Part-2#uo-infofindlist)

[Пошук](UO-Topic-search)

Друкує вміст локального списку AddFindList через роздільник |. Чи не запускає пошук предметів.
