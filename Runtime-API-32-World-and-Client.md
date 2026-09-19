# Runtime API — Мир и клиент

**Символов: 8**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-activatehandle"></a>
### [UO.ActivateHandle](API-UO-ActivateHandle)

[Client UI](UO-Topic-client-ui)

Передаёт Windows/SDL запрос поднять окно текущего клиента на передний план. Аргументов и результата нет. Это команда управления окном, а не применение предмета, навыка или цели; фактический фокус зависит от оконной системы.

<a id="api-uo-getmultiallparts"></a>
### [UO.GetMultiAllParts](API-UO-GetMultiAllParts)

[Multis & Houses](UO-Topic-multis-houses)

Reads the actual loaded ClassicUO multi/house component collection. Each returned component is a Basic array with this layout:

<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](API-UO-GetMultiPartsAtPosition)

[Multis & Houses](UO-Topic-multis-houses)

Searches every currently loaded ClassicUO house/multi and returns components located at the requested world tile. Each component uses the same layout as `GetMultiAllParts`:

<a id="api-uo-getmultis"></a>
### [UO.GetMultis](API-UO-GetMultis)

[Multis & Houses](UO-Topic-multis-houses)

Возвращает массив serial загруженных мировых объектов, для которых клиент определяет IsHouse. Это массив числовых идентификаторов, а не Pascal-записи TMultiItem. Для компонентов конкретного multi используйте GetMultiAllParts.

<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](API-UO-GetWorldCell)

[World & Geometry](UO-Topic-world-geometry)

Возвращает массив записей земли, статики и загруженных мировых предметов на клетке x,y. Без map используется текущая карта. Каждая запись описывает тип слоя, serial, graphic, координаты, цвет и свойства tiledata; это массив записей, а не строковый serial.

<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](API-UO-GetWorldItems)

[Search](UO-Topic-search)

Enumerates world/container Item objects and applies type/hue/distance/container/Z plus optional nearest ordering.

<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](API-UO-IsWorldCellPassable)

[World & Geometry](UO-Topic-world-geometry)

Evaluates passability against the currently loaded world/map data and uses the destination Z input in the passability result/fallback semantics.

<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](API-UO-UseWorldObject)

[Items](UO-Topic-items)

Разрешает serial или сохранённое имя, затем применяет объект через UseObject (двойной клик). UseWorldObject является алиасом UserObject. Это не создание нового мирового объекта.
