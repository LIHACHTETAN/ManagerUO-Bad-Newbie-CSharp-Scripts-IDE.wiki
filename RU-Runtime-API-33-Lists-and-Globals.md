[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Runtime API — Списки и глобальные значения

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](RU-UO-Topic-search#uo-clearbadlocationlist)

[Поиск](RU-UO-Topic-search)

Очищает список непроходимых точек, используемый pathfinder’ом.

<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](RU-UO-Topic-search#uo-clearbadobjectlist)

[Поиск](RU-UO-Topic-search)

Очищает список непроходимых объектов, используемый pathfinder’ом.

<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](RU-UO-Topic-profiles-configuration#uo-getglobal)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Возвращает значение глобальной переменной VarName из указанного GlobalRegion .

<a id="api-uo-glistclear"></a>
### [UO.GListClear](RU-UO-Topic-profiles-configuration#uo-glistclear)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Очищает локальный список пар имя/значение данного runtime. Не очищает игровые контейнеры или глобальные переменные других процессов.

<a id="api-uo-glistget"></a>
### [UO.GListGet](RU-UO-Topic-profiles-configuration#uo-glistget)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Возвращает значение по имени из локального GList, сравнивая имена без учёта регистра. Если имени нет, возвращает 0.

<a id="api-uo-glistposname"></a>
### [UO.GListPosName](RU-UO-Topic-profiles-configuration#uo-glistposname)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Возвращает имя элемента GList по индексу от 0. Недоступный индекс возвращает пустую строку.

<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](RU-UO-Topic-profiles-configuration#uo-glistposvalue)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Возвращает значение элемента GList по индексу от 0. Недоступный индекс возвращает 0.

<a id="api-uo-glistset"></a>
### [UO.GListSet](RU-UO-Topic-profiles-configuration#uo-glistset)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Добавляет пару имя/значение в локальный GList или заменяет значение уже существующего имени. Сравнение имён регистронезависимое.

<a id="api-uo-glistsize"></a>
### [UO.GListSize](RU-UO-Topic-profiles-configuration#uo-glistsize)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Возвращает количество пар имя/значение в локальном GList.

<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](RU-UO-Topic-party#uo-partymemberslist)

[Группа](RU-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](RU-UO-Topic-profiles-configuration#uo-setglobal)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Устанавливает значение глобальной переменной в указанной области видимости.
