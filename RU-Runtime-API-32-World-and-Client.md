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

Reads the actual loaded ClassicUO multi/house component collection. Each returned component is a C# array with this layout:

<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](RU-UO-Topic-multis-houses#uo-getmultipartsatposition)

[Мульти и дома](RU-UO-Topic-multis-houses)

Ищет каждый загруженный в данный момент дом/комплекс ClassicUO и возвращает компоненты, расположенные на запрошенном тайле world. Каждый компонент использует тот же макет, что и `GetMultiAllParts`:

<a id="api-uo-getmultis"></a>
### [UO.GetMultis](RU-UO-Topic-multis-houses#uo-getmultis)

[Мульти и дома](RU-UO-Topic-multis-houses)

Возвращает массив serial загруженных мировых объектов, для которых клиент определяет IsHouse. Это массив числовых идентификаторов, а не Pascal-записи TMultiItem. Для компонентов конкретного multi используйте GetMultiAllParts.

<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](RU-UO-Topic-world-geometry#uo-getworldcell)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Возвращает массив записей земли, статики и загруженных мировых предметов на клетке x,y. Без map используется текущая карта. Каждая запись описывает тип слоя, serial, graphic, координаты, цвет и свойства tiledata; это массив записей, а не строковый serial.

<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](RU-UO-Topic-search-Part-2#uo-getworlditems)

[Поиск](RU-UO-Topic-search)

Enumerates world/container Item objects and applies type/hue/distance/container/Z plus optional nearest ordering.

<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](RU-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Evaluates passability against the currently loaded world/map data and uses the destination Z input in the passability result/fallback semantics.

<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](RU-UO-Topic-items-Part-2#uo-useworldobject)

[Предметы](RU-UO-Topic-items)

Разрешает serial или сохранённое имя, затем применяет объект через UseObject (двойной клик). UseWorldObject является алиасом UserObject. Это не создание нового мирового объекта.
