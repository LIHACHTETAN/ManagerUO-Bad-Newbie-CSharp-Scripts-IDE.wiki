[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# Runtime API — Поиск предметов

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](RU-UO-Topic-search#uo-addfindlist)

[Поиск](RU-UO-Topic-search)

Добавляет свойства предмета для поиска в указанный список.

<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](RU-UO-Topic-search#uo-clearfindlist)

[Поиск](RU-UO-Topic-search)

Очищает указанный набор для поиска.

<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](RU-UO-Topic-search#uo-deletefindlist)

[Поиск](RU-UO-Topic-search)

Удаляет указанные свойства из указанного набора для поиска.

<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](RU-UO-Topic-search#uo-findanytype)

[Поиск](RU-UO-Topic-search)

Ищет ближайшего загруженного ПЕРСОНАЖА (mobile) по одной или нескольким body/graphic. Предметы, золото и содержимое контейнеров эта реализация не перебирает. Возвращает serial, либо 0 при отсутствии результата. Принимает от 2 до 32 аргументов: distance и до 31 значения type; поддерживается объединённая маска в строке/массиве. Учитываются расстояние и Ignore, результаты сортируются по расстоянию и serial; свой персонаж не исключается автоматически. Это не массив результатов.

<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](RU-UO-Topic-search#uo-findatcoord)

[Поиск](RU-UO-Topic-search)

Ищет все объекты в указанных мировых координатах ( X , Y ) и возвращает ID последнего найденного объекта.

<a id="api-uo-findcount"></a>
### [UO.FindCount](RU-UO-Topic-search#uo-findcount)

[Поиск](RU-UO-Topic-search)

Возвращает количество найденных предметов после последнего вызова FindType , FindTypeEx или FindTypesArrayEx .

<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](RU-UO-Topic-search#uo-findfullquantity)

[Поиск](RU-UO-Topic-search)

Возвращает общее количество найденных предметов после последнего поиска, включая содержимое стеков.

<a id="api-uo-findlist"></a>
### [UO.FindList](RU-UO-Topic-search#uo-findlist)

[Поиск](RU-UO-Topic-search)

Разрешает именованный список, созданный в состоянии выполнения, затем выполняет то же ядро ​​поиска, которое используется FindType/FindNotoriety. Имя списка не рассматривается как числовое значение type string.

<a id="api-uo-findman"></a>
### [UO.FindMan](RU-UO-Topic-search-Part-2#uo-findman)

[Поиск](RU-UO-Topic-search)

Scans loaded mobiles only and applies notoriety, distance, nearest, Z/body/color/self and Ignore filters supported by the selected overload.

<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](RU-UO-Topic-search-Part-2#uo-findnotoriety)

[Поиск](RU-UO-Topic-search)

Scans loaded World.Mobiles using the real Mobile.Notoriety field, body/type, distance/Z and Ignore rules. The registered result uses first-match semantics unless nearest ordering is requested.

<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](RU-UO-Topic-search-Part-2#uo-findquantity)

[Поиск](RU-UO-Topic-search)

Возвращает размер стека (количество) последнего найденного предмета.

<a id="api-uo-findtype"></a>
### [UO.FindType](RU-UO-Topic-search-Part-2#uo-findtype)

[Поиск](RU-UO-Topic-search)

Запускает общее ядро ​​поиска с учетом запрошенного type/цвета/контейнера и дополнительных фильтров расстояния/известности/ближайших. Ignore, FindDistance и FindVertical учитываются, когда перегрузка не заменяет их явно.

<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](RU-UO-Topic-search-Part-2#uo-findtypeex)

[Поиск](RU-UO-Topic-search)

Ищет объекты с указанным типом ObjType и цветом Color в заданном контейнере Container .

<a id="api-uo-findvertical"></a>
### [UO.FindVertical](RU-UO-Topic-search-Part-2#uo-findvertical)

[Поиск](RU-UO-Topic-search)

Получает или задает общий вертикальный допуск, используемый операциями ядра поиска на основе ground, такими как `FindType`, `FindTypeEx` и `FindTypesArrayEx`, когда перегрузка не предоставляет свой собственный явный предел Z. Значение профиля/времени выполнения по умолчанию — **2**.

<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](RU-UO-Topic-search-Part-2#uo-getfindedlist)

[Поиск](RU-UO-Topic-search)

Returns the found-list data directly as a C# Array. This adapts the historical Pascal var/out parameter instead of pretending to mutate an input argument.

<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](RU-UO-Topic-search-Part-2#uo-infofindlist)

[Поиск](RU-UO-Topic-search)

Печатает содержимое локального списка AddFindList через разделитель |. Не запускает поиск предметов.
