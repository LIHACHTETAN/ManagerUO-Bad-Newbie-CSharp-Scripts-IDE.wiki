[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Runtime API — Списки та глобальні значення

## Спільні постійні globals


`UO.SetGlobal` і `UO.GetGlobal` в обох формах використовують одне постійне міжпроцесне сховище. Значення бачать скрипти, C#-макроси та chat-команди Manager, Full_Client і Client усіх профілів.

Manager зберігає дані у `Manager/Game Manager/CSharp/globals.json`. Автономний клієнт використовує папку сусіднього `Manager`, а без нього — `<папка клієнта>/Game Manager/CSharp/globals.json`. Кожен запис атомарний; кожне читання бере свіжі дані.

Регістр ключів важливий. Коротка форма й форма `(globalRegion, varName)` мають різні ключі, але спільне сховище. Відсутній ключ повертає `"N/A"` у будь-якій формі; checkpoint не може відкочувати нові значення іншого профілю.


[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](UO-Topic-search#uo-clearbadlocationlist)

[Пошук](UO-Topic-search)

Видаляє всі пари, збережені SetBadLocation.


<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](UO-Topic-search#uo-clearbadobjectlist)

[Пошук](UO-Topic-search)

Видаляє всі правила type/hue/radius, додані SetBadObject у поточному runtime.


<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](UO-Topic-profiles-configuration#uo-getglobal)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Повертає значення глобальної змінної VarName із зазначеного GlobalRegion .

<a id="api-uo-glistclear"></a>
### [UO.GListClear](UO-Topic-profiles-configuration#uo-glistclear)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Очищає весь тимчасовий перелік перед новою серією дій.


<a id="api-uo-glistget"></a>
### [UO.GListGet](UO-Topic-profiles-configuration#uo-glistget)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Читає значення з тимчасового списку на ім'я правила або лічильника.


<a id="api-uo-glistposname"></a>
### [UO.GListPosName](UO-Topic-profiles-configuration#uo-glistposname)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Читає ім'я запису за її позицією для перебору правил.


<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](UO-Topic-profiles-configuration#uo-glistposvalue)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Читає значення запису за позицією, наприклад graphic із заздалегідь заповненого списку.


<a id="api-uo-glistset"></a>
### [UO.GListSet](UO-Topic-profiles-configuration#uo-glistset)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Записує іменоване значення у тимчасовий список: наприклад, graphic правила лута чи лічильник оброблених предметів.


<a id="api-uo-glistsize"></a>
### [UO.GListSize](UO-Topic-profiles-configuration#uo-glistsize)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Вважає іменовані записи тимчасового списку, щоб перевірити порожнечу або обмежити перебір.


<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](UO-Topic-party#uo-partymemberslist)

[Група](UO-Topic-party)

Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.


<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](UO-Topic-profiles-configuration#uo-setglobal)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Встановлює значення глобальної змінної у зазначеній області видимості.


[UO.SetGlobalShared](API-UO-SetGlobalShared)


[UO.GetGlobalShared](API-UO-GetGlobalShared)
