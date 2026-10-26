[Українська](Runtime-API-32-World-and-Client) · [Русский](RU-Runtime-API-32-World-and-Client) · [English](EN-Runtime-API-32-World-and-Client) · [Deutsch](DE-Runtime-API-32-World-and-Client) · [Français](FR-Runtime-API-32-World-and-Client) · [Italiano](IT-Runtime-API-32-World-and-Client) · [Español](ES-Runtime-API-32-World-and-Client) · [繁體中文](ZH-TW-Runtime-API-32-World-and-Client) · [日本語](JA-Runtime-API-32-World-and-Client) · [한국어](KO-Runtime-API-32-World-and-Client)

# Runtime API — Світ та клієнт

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-activatehandle"></a>
### [UO.ActivateHandle](UO-Topic-client-ui#uoactivatehandle)

[Client UI](UO-Topic-client-ui)

Надсилає Windows/SDL запит підняти вікно поточного клієнта на передній план. Аргументів та результату немає. Це команда керування вікном, а не застосування предмета, навички чи мети; фактичний фокус залежить від віконної системи.

<a id="api-uo-getmultiallparts"></a>
### [UO.GetMultiAllParts](UO-Topic-multis-houses#uogetmultiallparts-1)

[Мульти та будинки](UO-Topic-multis-houses)

Читає запис компонент одного будинку.


<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](UO-Topic-multis-houses#uogetmultipartsatposition)

[Мульти та будинки](UO-Topic-multis-houses)

Читає компоненти будинків у зазначеній світовій клітині.


<a id="api-uo-getmultis"></a>
### [UO.GetMultis](UO-Topic-multis-houses#uogetmultis-1)

[Мульти та будинки](UO-Topic-multis-houses)

Список завантажених об'єктів, розпізнаних клієнтом як дома/multi.


<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](UO-Topic-world-geometry#uogetworldcell)

[Світ і геометрія](UO-Topic-world-geometry)

Читає розширені записи землі, записів над землею та завантажених світових предметів у вибраній галузі.


<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](UO-Topic-search-Part-2#uogetworlditems)

[Пошук](UO-Topic-search)

Повертає масив ID предметів світу чи обраного контейнера.


<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](UO-Topic-world-geometry-Part-2#uoisworldcellpassable)

[Світ і геометрія](UO-Topic-world-geometry)

Перевіряє один перехід у сусідню світову клітину та повертає прапор прохідності разом із висотою.


<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](UO-Topic-items-Part-2#uouseworldobject)

[Предмети](UO-Topic-items)

Дозволяє serialOrName через GetObject і викликає UseObject. Рядкове ім'я - аліас об'єкта, не ім'я graphic/type.
