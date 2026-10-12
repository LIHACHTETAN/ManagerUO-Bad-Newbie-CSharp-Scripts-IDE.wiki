[Українська](Runtime-API-32-World-and-Client) · [Русский](RU-Runtime-API-32-World-and-Client) · [English](EN-Runtime-API-32-World-and-Client) · [Deutsch](DE-Runtime-API-32-World-and-Client) · [Français](FR-Runtime-API-32-World-and-Client) · [Italiano](IT-Runtime-API-32-World-and-Client) · [Español](ES-Runtime-API-32-World-and-Client) · [繁體中文](ZH-TW-Runtime-API-32-World-and-Client) · [日本語](JA-Runtime-API-32-World-and-Client) · [한국어](KO-Runtime-API-32-World-and-Client)

# Runtime API — Світ та клієнт

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-activatehandle"></a>
### [UO.ActivateHandle](UO-Topic-client-ui#uo-activatehandle)

[Client UI](UO-Topic-client-ui)

Надсилає Windows/SDL запит підняти вікно поточного клієнта на передній план. Аргументів та результату немає. Це команда керування вікном, а не застосування предмета, навички чи мети; фактичний фокус залежить від віконної системи.

<a id="api-uo-getmultiallparts"></a>
### [UO.GetMultiAllParts](UO-Topic-multis-houses#uo-getmultiallparts)

[Мульти та будинки](UO-Topic-multis-houses)

Reads the actual loaded ClassicUO multi/house component collection. Each returned component is a C# array with this layout:

<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](UO-Topic-multis-houses#uo-getmultipartsatposition)

[Мульти та будинки](UO-Topic-multis-houses)

Шукає кожен завантажений наразі ClassicUO будинок/мульти та повертає компоненти, розташовані на запитуваній плитці world. Кожен компонент використовує той самий макет, що й `GetMultiAllParts`:

<a id="api-uo-getmultis"></a>
### [UO.GetMultis](UO-Topic-multis-houses#uo-getmultis)

[Мульти та будинки](UO-Topic-multis-houses)

Повертає масив serial завантажених світових об'єктів, котрим клієнт визначає IsHouse. Це масив числових ідентифікаторів, а не Pascal-запису TMultiItem. Для компонентів конкретного multi використовуйте GetMultiAllParts.

<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](UO-Topic-world-geometry#uo-getworldcell)

[Світ і геометрія](UO-Topic-world-geometry)

Повертає масив записів землі, статики та завантажених світових предметів на клітці x, y. Без map використовується поточна картка. Кожен запис описує тип шару, serial, graphic, координати, колір і властивості tiledata; це масив записів, а не рядковий serial.

<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](UO-Topic-search-Part-2#uo-getworlditems)

[Пошук](UO-Topic-search)

Enumerates world/container Item objects and applies type/hue/distance/container/Z plus optional nearest ordering.

<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[Світ і геометрія](UO-Topic-world-geometry)

Evaluates passability against the currently loaded world/map data and uses the destination Z input in the passability result/fallback semantics.

<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](UO-Topic-items-Part-2#uo-useworldobject)

[Предмети](UO-Topic-items)

Дозволяє serial або збережене ім'я, потім застосовує об'єкт через UseObject (подвійний клік). UseWorldObject є аліасом UserObject. Не створення нового світового об'єкта.
