[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Runtime API — Поиск предметов

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](RU-UO-Topic-search#uo-addfindlist)

[Поиск](RU-UO-Topic-search)

Добавляет правило type/hue в именованный набор для UO.FindList. Набор позволяет повторно искать несколько видов предметов или тел mobiles и задавать приоритет типов порядком добавления.


<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](RU-UO-Topic-search#uo-clearfindlist)

[Поиск](RU-UO-Topic-search)

Удаляет определения одного именованного набора поиска или всех наборов AddFindList текущего runtime. Используется перед повторной настройкой фильтров, чтобы правила не накапливались.


<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](RU-UO-Topic-search#uo-deletefindlist)

[Поиск](RU-UO-Topic-search)

Удаляет все определения, совпадающие с указанным префиксом list, list/type или list/type/color. Позволяет убрать один вид предметов или конкретный hue, сохранив остальные правила набора.


<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](RU-UO-Topic-search#uo-findanytype)

[Поиск](RU-UO-Topic-search)

Находит ближайшего загруженного mobile с одним из заданных graphic тела. Применяется для поиска определённого вида существа. Предметы в сундуке или на земле эта команда не ищет: для них нужны FindType/FindList.


<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](RU-UO-Topic-search#uo-findatcoord)

[Поиск](RU-UO-Topic-search)

Ищет загруженные объекты мира на одной точной клетке X/Y текущей карты.


<a id="api-uo-findcount"></a>
### [UO.FindCount](RU-UO-Topic-search#uo-findcount)

[Поиск](RU-UO-Topic-search)

Читает количество единиц в указанной стопке, если передан ID. Форма без аргументов сохраняет отдельный смысл: число объектов последнего поиска.


<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](RU-UO-Topic-search#uo-findfullquantity)

[Поиск](RU-UO-Topic-search)

Читает общее количество единиц в снимке последнего поиска.


<a id="api-uo-findlist"></a>
### [UO.FindList](RU-UO-Topic-search#uo-findlist)

[Поиск](RU-UO-Topic-search)

Ищет загруженные предметы или mobiles по нескольким type/hue. Возвращает первый serial строкой и сохраняет весь упорядоченный результат для FindItem, FindCount и GetFoundItems.


<a id="api-uo-findman"></a>
### [UO.FindMan](RU-UO-Topic-search-Part-2#uo-findman)

[Поиск](RU-UO-Topic-search)

Находит один serial по notoriety, расстоянию, высоте, телу и hue. Применяется для предварительного выбора цели без автоматической атаки.


<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](RU-UO-Topic-search-Part-2#uo-findnotoriety)

[Поиск](RU-UO-Topic-search)

Ищет другого mobile по одному body/type и разрешённой notoriety. Подходит, когда нужен определённый вид персонажа с нужным отношением; расширенные формы позволяют ограничить радиус, высоту и hue. Это только выбор объекта, не атака.


<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](RU-UO-Topic-search-Part-2#uo-findquantity)

[Поиск](RU-UO-Topic-search)

Читает текущее количество в первом результате поиска.


<a id="api-uo-findtype"></a>
### [UO.FindType](RU-UO-Topic-search-Part-2#uo-findtype)

[Поиск](RU-UO-Topic-search)

Ищет среди уже загруженных клиентом предметов и персонажей. Можно искать по типу, цвету, контейнеру, расстоянию и дополнительным фильтрам. Результат — hex-строка serial выбранного объекта; пустая строка означает отсутствие совпадения. Команда сама не открывает контейнеры, не подбирает предмет и не атакует найденную цель.


<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](RU-UO-Topic-search-Part-2#uo-findtypeex)

[Поиск](RU-UO-Topic-search)

Ищет одну графику и цвет в контейнере либо на земле и возвращает один найденный ID.


<a id="api-uo-findvertical"></a>
### [UO.FindVertical](RU-UO-Topic-search-Part-2#uo-findvertical)

[Поиск](RU-UO-Topic-search)

Читает или изменяет допустимую разницу высоты при поиске по умолчанию.


<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](RU-UO-Topic-search-Part-2#uo-getfindedlist)

[Поиск](RU-UO-Topic-search)

Создаёт копию списка ID последнего обычного поиска.


<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](RU-UO-Topic-search-Part-2#uo-infofindlist)

[Поиск](RU-UO-Topic-search)

Печатает содержимое локального списка AddFindList через разделитель |. Не запускает поиск предметов.
