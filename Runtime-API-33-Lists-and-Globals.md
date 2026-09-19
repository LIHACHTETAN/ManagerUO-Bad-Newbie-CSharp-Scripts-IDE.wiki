# Runtime API — Списки и глобальные значения

**Символов: 11**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](API-UO-ClearBadLocationList)

[Search](UO-Topic-search)

Очищает список непроходимых точек, используемый pathfinder’ом.

<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](API-UO-ClearBadObjectList)

[Search](UO-Topic-search)

Очищает список непроходимых объектов, используемый pathfinder’ом.

<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](API-UO-GetGlobal)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Возвращает значение глобальной переменной VarName из указанного GlobalRegion .

<a id="api-uo-glistclear"></a>
### [UO.GListClear](API-UO-GListClear)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Очищает локальный список пар имя/значение данного runtime. Не очищает игровые контейнеры или глобальные переменные других процессов.

<a id="api-uo-glistget"></a>
### [UO.GListGet](API-UO-GListGet)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Возвращает значение по имени из локального GList, сравнивая имена без учёта регистра. Если имени нет, возвращает 0.

<a id="api-uo-glistposname"></a>
### [UO.GListPosName](API-UO-GListPosName)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Возвращает имя элемента GList по индексу от 0. Недоступный индекс возвращает пустую строку.

<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](API-UO-GListPosValue)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Возвращает значение элемента GList по индексу от 0. Недоступный индекс возвращает 0.

<a id="api-uo-glistset"></a>
### [UO.GListSet](API-UO-GListSet)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Добавляет пару имя/значение в локальный GList или заменяет значение уже существующего имени. Сравнение имён регистронезависимое.

<a id="api-uo-glistsize"></a>
### [UO.GListSize](API-UO-GListSize)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Возвращает количество пар имя/значение в локальном GList.

<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](API-UO-PartyMembersList)

[Party](UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](API-UO-SetGlobal)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Устанавливает значение глобальной переменной в указанной области видимости.
