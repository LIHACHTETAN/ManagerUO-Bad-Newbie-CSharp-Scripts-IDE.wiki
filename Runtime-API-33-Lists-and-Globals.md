[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Runtime API — Списки та глобальні значення

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](UO-Topic-search#uo-clearbadlocationlist)

[Пошук](UO-Topic-search)

Очищає список непрохідних точок, які використовує Pathfinder.

<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](UO-Topic-search#uo-clearbadobjectlist)

[Пошук](UO-Topic-search)

Очищає список непрохідних об'єктів, що використовується pathfinder'ом.

<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](UO-Topic-profiles-configuration#uo-getglobal)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Повертає значення глобальної змінної VarName із зазначеного GlobalRegion .

<a id="api-uo-glistclear"></a>
### [UO.GListClear](UO-Topic-profiles-configuration#uo-glistclear)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Очищає локальний список пар ім'я/значення даного часу. Не очищає ігрові контейнери чи глобальні змінні інших процесів.

<a id="api-uo-glistget"></a>
### [UO.GListGet](UO-Topic-profiles-configuration#uo-glistget)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Повертає значення на ім'я з локального GList, порівнюючи імена без урахування регістру. Якщо імені немає, повертає 0.

<a id="api-uo-glistposname"></a>
### [UO.GListPosName](UO-Topic-profiles-configuration#uo-glistposname)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Повертає ім'я елемента GList за індексом від 0. Недоступний індекс повертає пустий рядок.

<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](UO-Topic-profiles-configuration#uo-glistposvalue)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Повертає значення елемента GList за індексом від 0. Недоступний індекс повертає 0.

<a id="api-uo-glistset"></a>
### [UO.GListSet](UO-Topic-profiles-configuration#uo-glistset)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Додає пару ім'я/значення до локального GList або замінює значення вже існуючого імені. Порівняння імен реєстронезалежне.

<a id="api-uo-glistsize"></a>
### [UO.GListSize](UO-Topic-profiles-configuration#uo-glistsize)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Повертає кількість пар ім'я/значення у локальному GList.

<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](UO-Topic-party#uo-partymemberslist)

[Група](UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](UO-Topic-profiles-configuration#uo-setglobal)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Встановлює значення глобальної змінної у зазначеній області видимості.
