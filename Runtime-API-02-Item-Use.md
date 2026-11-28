[Українська](Runtime-API-02-Item-Use) · [Русский](RU-Runtime-API-02-Item-Use) · [English](EN-Runtime-API-02-Item-Use) · [Deutsch](DE-Runtime-API-02-Item-Use) · [Français](FR-Runtime-API-02-Item-Use) · [Italiano](IT-Runtime-API-02-Item-Use) · [Español](ES-Runtime-API-02-Item-Use) · [繁體中文](ZH-TW-Runtime-API-02-Item-Use) · [日本語](JA-Runtime-API-02-Item-Use) · [한국어](KO-Runtime-API-02-Item-Use)

# Runtime API — Використання предметів

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-useitemonmobile"></a>
### [UO.UseItemOnMobile](UO-Topic-items-Part-2#uo-useitemonmobile)

[Предмети](UO-Topic-items)

Готує мету персонажа та використовує предмет.


<a id="api-uo-useobject"></a>
### [UO.UseObject](UO-Topic-items-Part-2#uo-useobject)

[Предмети](UO-Topic-items)

Запитує використання об'єкта по serial. Bridge викликає GameActions.DoubleClick; предмет не шукається за type.


<a id="api-uo-usetype"></a>
### [UO.UseType](UO-Topic-items-Part-2#uo-usetype)

[Предмети](UO-Topic-items)

Знаходить один предмет потрібного graphic/type та застосовує його. Наприклад, випити зілля з рюкзака, відкрити поряд рюкзак або використовувати річ з вибраного контейнера. Персонажу ця команда не шукає та не переміщає. Якщо предмет вимагає приціл, ціль потрібно підготувати окремо.
