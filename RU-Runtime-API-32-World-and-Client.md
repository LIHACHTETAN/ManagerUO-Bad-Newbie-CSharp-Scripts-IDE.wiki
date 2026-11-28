[Українська](Runtime-API-32-World-and-Client) · [Русский](RU-Runtime-API-32-World-and-Client) · [English](EN-Runtime-API-32-World-and-Client) · [Deutsch](DE-Runtime-API-32-World-and-Client) · [Français](FR-Runtime-API-32-World-and-Client) · [Italiano](IT-Runtime-API-32-World-and-Client) · [Español](ES-Runtime-API-32-World-and-Client) · [繁體中文](ZH-TW-Runtime-API-32-World-and-Client) · [日本語](JA-Runtime-API-32-World-and-Client) · [한국어](KO-Runtime-API-32-World-and-Client)

# Runtime API — Мир и клиент

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-activatehandle"></a>
### [UO.ActivateHandle](RU-UO-Topic-client-ui#uo-activatehandle)

[Client UI](RU-UO-Topic-client-ui)

Передаёт Windows/SDL запрос поднять окно текущего клиента на передний план. Аргументов и результата нет. Это команда управления окном, а не применение предмета, навыка или цели; фактический фокус зависит от оконной системы.

<a id="api-uo-getmultiallparts"></a>
### [UO.GetMultiAllParts](RU-UO-Topic-multis-houses#uo-getmultiallparts)

[Мульти и дома](RU-UO-Topic-multis-houses)

Читает записи компонент одного дома.


<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](RU-UO-Topic-multis-houses#uo-getmultipartsatposition)

[Мульти и дома](RU-UO-Topic-multis-houses)

Читает компоненты домов в указанной мировой клетке.


<a id="api-uo-getmultis"></a>
### [UO.GetMultis](RU-UO-Topic-multis-houses#uo-getmultis)

[Мульти и дома](RU-UO-Topic-multis-houses)

Список загруженных объектов, распознанных клиентом как дома/multi.


<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](RU-UO-Topic-world-geometry#uo-getworldcell)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает расширенные записи земли, записей над землёй и загруженных мировых предметов в выбранной области.


<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](RU-UO-Topic-search-Part-2#uo-getworlditems)

[Поиск](RU-UO-Topic-search)

Возвращает массив ID предметов мира либо выбранного контейнера.


<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](RU-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Проверяет один переход в соседнюю мировую клетку и возвращает флаг проходимости вместе с высотой.


<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](RU-UO-Topic-items-Part-2#uo-useworldobject)

[Предметы](RU-UO-Topic-items)

Разрешает serialOrName через GetObject и вызывает UseObject. Строковое имя — алиас объекта, не имя graphic/type.
