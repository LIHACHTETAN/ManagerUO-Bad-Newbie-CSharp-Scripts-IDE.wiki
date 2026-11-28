[Українська](Runtime-API-02-Item-Use) · [Русский](RU-Runtime-API-02-Item-Use) · [English](EN-Runtime-API-02-Item-Use) · [Deutsch](DE-Runtime-API-02-Item-Use) · [Français](FR-Runtime-API-02-Item-Use) · [Italiano](IT-Runtime-API-02-Item-Use) · [Español](ES-Runtime-API-02-Item-Use) · [繁體中文](ZH-TW-Runtime-API-02-Item-Use) · [日本語](JA-Runtime-API-02-Item-Use) · [한국어](KO-Runtime-API-02-Item-Use)

# Runtime API — Использование предметов

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-useitemonmobile"></a>
### [UO.UseItemOnMobile](RU-UO-Topic-items-Part-2#uo-useitemonmobile)

[Предметы](RU-UO-Topic-items)

Готовит цель персонажа и использует предмет.


<a id="api-uo-useobject"></a>
### [UO.UseObject](RU-UO-Topic-items-Part-2#uo-useobject)

[Предметы](RU-UO-Topic-items)

Запрашивает использование объекта по serial. Bridge вызывает GameActions.DoubleClick; предмет не ищется по type.


<a id="api-uo-usetype"></a>
### [UO.UseType](RU-UO-Topic-items-Part-2#uo-usetype)

[Предметы](RU-UO-Topic-items)

Находит один предмет нужного graphic/type и применяет его. Например, выпить зелье из рюкзака, открыть лежащий рядом рюкзак или использовать вещь из выбранного контейнера. Персонажа эта команда не ищет и не перемещает. Если предмет требует прицел, цель нужно подготовить отдельно.
