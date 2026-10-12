[Українська](Runtime-API-26-Mobile-Search) · [Русский](RU-Runtime-API-26-Mobile-Search) · [English](EN-Runtime-API-26-Mobile-Search) · [Deutsch](DE-Runtime-API-26-Mobile-Search) · [Français](FR-Runtime-API-26-Mobile-Search) · [Italiano](IT-Runtime-API-26-Mobile-Search) · [Español](ES-Runtime-API-26-Mobile-Search) · [繁體中文](ZH-TW-Runtime-API-26-Mobile-Search) · [日本語](JA-Runtime-API-26-Mobile-Search) · [한국어](KO-Runtime-API-26-Mobile-Search)

# Runtime API — Пошук персонажів

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-findbynotoriety"></a>
### [UO.FindByNotoriety](UO-Topic-search#uo-findbynotoriety)

[Пошук](UO-Topic-search)

Шукає завантаженого персонажа по відстані та масці notoriety. Повертає serial або 0. Приймає від 2 до 32 аргументів: distance і до 31 значення notoriety. Маска може передаватися також рядком чи масивом; використовуються загальні фільтри пошуку.

<a id="api-uo-findmobile"></a>
### [UO.FindMobile](UO-Topic-search-Part-2#uo-findmobile)

Знаходить одного найближчого завантаженого персонажа/істота за спільними рядковими фільтрами. Самого гравця виключає.

Пошук завантажених мобільних телефонів ClassicUO з дедалі вужчими фільтрами стану/діапазону/вертикалі/напрямку/виду. Форма з нульовим аргументом еквівалентна всім фільтрам зі значенням «усі». Повертає вибрані mobile serial або 0, якщо mobile не відповідає.
