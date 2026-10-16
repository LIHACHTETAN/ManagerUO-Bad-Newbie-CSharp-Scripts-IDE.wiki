[Українська](Runtime-API-26-Mobile-Search) · [Русский](RU-Runtime-API-26-Mobile-Search) · [English](EN-Runtime-API-26-Mobile-Search) · [Deutsch](DE-Runtime-API-26-Mobile-Search) · [Français](FR-Runtime-API-26-Mobile-Search) · [Italiano](IT-Runtime-API-26-Mobile-Search) · [Español](ES-Runtime-API-26-Mobile-Search) · [繁體中文](ZH-TW-Runtime-API-26-Mobile-Search) · [日本語](JA-Runtime-API-26-Mobile-Search) · [한국어](KO-Runtime-API-26-Mobile-Search)

# Runtime API — Поиск персонажей

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-findbynotoriety"></a>
### [UO.FindByNotoriety](RU-UO-Topic-search#uo-findbynotoriety)

[Поиск](RU-UO-Topic-search)

Находит ближайшего другого персонажа/NPC с одним из указанных статусов notoriety. Полезна, когда нужно сначала выбрать противника, союзника или наблюдаемую цель, а уже потом отдельно решать, атаковать ли её или следовать за ней.


<a id="api-uo-findmobile"></a>
### [UO.FindMobile](RU-UO-Topic-search-Part-2#uo-findmobile)

Находит одного ближайшего загруженного персонажа/существо по совместным строковым фильтрам. Самого игрока исключает.

Поиск загружает мобильные телефоны ClassicUO с постепенно сужающимися фильтрами состояния/диапазона/вертикальности/направления/типа. Форма без аргументов эквивалентна всем фильтрам, для которых установлено значение «все». Возвращает выбранные mobile serial или 0, если ни один из mobile не соответствует.
