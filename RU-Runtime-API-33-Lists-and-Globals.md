[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Runtime API — Списки и глобальные значения

## Общие постоянные globals


Обе формы `UO.SetGlobal` и `UO.GetGlobal` используют одно постоянное межпроцессное хранилище. Значения видят скрипты, C#-макросы и chat-команды Manager, Full_Client и Client всех профилей.

Manager хранит данные в `Manager/Game Manager/CSharp/globals.json`. Отдельный клиент использует папку соседнего `Manager`, а без него — `<папка клиента>/Game Manager/CSharp/globals.json`. Каждая запись атомарна, каждое чтение получает свежие данные.

Регистр ключей важен. Короткая форма и форма `(globalRegion, varName)` имеют разные ключи, но общее хранилище. Отсутствующий ключ возвращает `"N/A"` в любой форме; checkpoint не может откатить новое значение другого профиля.


[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](RU-UO-Topic-search#uo-clearbadlocationlist)

[Поиск](RU-UO-Topic-search)

Удаляет все пары, сохранённые SetBadLocation.


<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](RU-UO-Topic-search#uo-clearbadobjectlist)

[Поиск](RU-UO-Topic-search)

Удаляет все правила type/hue/radius, добавленные SetBadObject в текущем runtime.


<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](RU-UO-Topic-profiles-configuration#uo-getglobal)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Возвращает значение глобальной переменной VarName из указанного GlobalRegion .

<a id="api-uo-glistclear"></a>
### [UO.GListClear](RU-UO-Topic-profiles-configuration#uo-glistclear)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Очищает весь временный список перед новой серией действий.


<a id="api-uo-glistget"></a>
### [UO.GListGet](RU-UO-Topic-profiles-configuration#uo-glistget)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Читает значение из временного списка по имени правила или счётчика.


<a id="api-uo-glistposname"></a>
### [UO.GListPosName](RU-UO-Topic-profiles-configuration#uo-glistposname)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Читает имя записи по её позиции для перебора правил.


<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](RU-UO-Topic-profiles-configuration#uo-glistposvalue)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Читает значение записи по позиции, например graphic из заранее заполненного списка.


<a id="api-uo-glistset"></a>
### [UO.GListSet](RU-UO-Topic-profiles-configuration#uo-glistset)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Записывает именованное значение во временный список: например, graphic правила лута или счётчик обработанных предметов.


<a id="api-uo-glistsize"></a>
### [UO.GListSize](RU-UO-Topic-profiles-configuration#uo-glistsize)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Считает именованные записи временного списка, чтобы проверить пустоту или ограничить перебор.


<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](RU-UO-Topic-party#uo-partymemberslist)

[Группа](RU-UO-Topic-party)

Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.


<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](RU-UO-Topic-profiles-configuration#uo-setglobal)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Устанавливает значение глобальной переменной в указанной области видимости.


[UO.SetGlobalShared](RU-API-UO-SetGlobalShared)


[UO.GetGlobalShared](RU-API-UO-GetGlobalShared)
