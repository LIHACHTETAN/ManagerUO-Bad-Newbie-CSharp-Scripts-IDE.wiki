# Runtime API — Поиск предметов

**Символов: 16**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](API-UO-AddFindList)

[Search](UO-Topic-search)

Добавляет свойства предмета для поиска в указанный список.

<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](API-UO-ClearFindList)

[Search](UO-Topic-search)

Очищает указанный набор для поиска.

<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](API-UO-DeleteFindList)

[Search](UO-Topic-search)

Удаляет указанные свойства из указанного набора для поиска.

<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](API-UO-FindAnyType)

[Search](UO-Topic-search)

Ищет ближайшего загруженного ПЕРСОНАЖА (mobile) по одной или нескольким body/graphic. Предметы, золото и содержимое контейнеров эта реализация не перебирает. Возвращает serial, либо 0 при отсутствии результата. Принимает от 2 до 32 аргументов: distance и до 31 значения type; поддерживается объединённая маска в строке/массиве. Учитываются расстояние и Ignore, результаты сортируются по расстоянию и serial; свой персонаж не исключается автоматически. Это не массив результатов.

<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](API-UO-FindAtCoord)

[Search](UO-Topic-search)

Ищет все объекты в указанных мировых координатах ( X , Y ) и возвращает ID последнего найденного объекта.

<a id="api-uo-findcount"></a>
### [UO.FindCount](API-UO-FindCount)

[Search](UO-Topic-search)

Возвращает количество найденных предметов после последнего вызова FindType , FindTypeEx или FindTypesArrayEx .

<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](API-UO-FindFullQuantity)

[Search](UO-Topic-search)

Возвращает общее количество найденных предметов после последнего поиска, включая содержимое стеков.

<a id="api-uo-findlist"></a>
### [UO.FindList](API-UO-FindList)

[Search](UO-Topic-search)

Resolves the named list created in runtime state, then executes the same Search Core used by FindType/FindNotoriety. The list name is not treated as a numeric type string.

<a id="api-uo-findman"></a>
### [UO.FindMan](API-UO-FindMan)

[Search](UO-Topic-search)

Scans loaded mobiles only and applies notoriety, distance, nearest, Z/body/color/self and Ignore filters supported by the selected overload.

<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](API-UO-FindNotoriety)

[Search](UO-Topic-search)

Scans loaded World.Mobiles using the real Mobile.Notoriety field, body/type, distance/Z and Ignore rules. The registered result uses first-match semantics unless nearest ordering is requested.

<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](API-UO-FindQuantity)

[Search](UO-Topic-search)

Возвращает размер стека (количество) последнего найденного предмета.

<a id="api-uo-findtype"></a>
### [UO.FindType](API-UO-FindType)

[Search](UO-Topic-search)

Runs the shared Search Core against the requested type/color/container and optional distance/notoriety/nearest filters. Ignore, FindDistance and FindVertical are respected when the overload does not replace them explicitly.

<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](API-UO-FindTypeEx)

[Search](UO-Topic-search)

Ищет объекты с указанным типом ObjType и цветом Color в заданном контейнере Container .

<a id="api-uo-findvertical"></a>
### [UO.FindVertical](API-UO-FindVertical)

[Search](UO-Topic-search)

Gets or sets the shared vertical tolerance used by ground-based Search Core operations such as `FindType`, `FindTypeEx` and `FindTypesArrayEx` when an overload does not provide its own explicit Z limit. Default profile/runtime value is **2**.

<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](API-UO-GetFindedList)

[Search](UO-Topic-search)

Returns the found-list data directly as a Basic Array. This adapts the historical Pascal var/out parameter instead of pretending to mutate an input argument.

<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](API-UO-InfoFindList)

[Search](UO-Topic-search)

Печатает содержимое локального списка AddFindList через разделитель |. Не запускает поиск предметов.
