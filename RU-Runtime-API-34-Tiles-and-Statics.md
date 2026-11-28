[Українська](Runtime-API-34-Tiles-and-Statics) · [Русский](RU-Runtime-API-34-Tiles-and-Statics) · [English](EN-Runtime-API-34-Tiles-and-Statics) · [Deutsch](DE-Runtime-API-34-Tiles-and-Statics) · [Français](FR-Runtime-API-34-Tiles-and-Statics) · [Italiano](IT-Runtime-API-34-Tiles-and-Statics) · [Español](ES-Runtime-API-34-Tiles-and-Statics) · [繁體中文](ZH-TW-Runtime-API-34-Tiles-and-Statics) · [日本語](JA-Runtime-API-34-Tiles-and-Statics) · [한국어](KO-Runtime-API-34-Tiles-and-Statics)

# Runtime API — Тайлы и статика

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-adduserstatic"></a>
### [UO.AddUserStatic](RU-UO-Topic-world-geometry#uo-adduserstatic)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Добавляет запись пользовательского статика в локальное состояние скриптов. Числовой graphic используется для локальной проверки препятствий pathfinder’ом; объект на сервере не создаётся. Двухаргументный вызов с ненумеруемым текстом сохраняет legacy-значения и не добавляет статик в pathfinder.


<a id="api-uo-clearuserstatics"></a>
### [UO.ClearUserStatics](RU-UO-Topic-world-geometry#uo-clearuserstatics)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.


<a id="api-uo-getlandscapetile"></a>
### [UO.GetLandscapeTile](RU-UO-Topic-world-geometry#uo-getlandscapetile)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает землю одной клетки текущей карты.


<a id="api-uo-getlandtileat"></a>
### [UO.GetLandTileAt](RU-UO-Topic-world-geometry#uo-getlandtileat)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Возвращает расширенную запись земли выбранной клетки.


<a id="api-uo-getlandtiledata"></a>
### [UO.GetLandTileData](RU-UO-Topic-world-geometry#uo-getlandtiledata)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает расширенную справочную запись земли из tiledata.


<a id="api-uo-getstaticart"></a>
### [UO.GetStaticArt](RU-UO-Topic-world-geometry#uo-getstaticart)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Получает изображение одного Graphic из установленных файлов графики Ultima Online и возвращает его в памяти в формате BMP. Пригодится для проверки своих игровых ресурсов, размеров иконки, чтения цвета пикселя и сравнения окрашенных вариантов предмета. Команда сама не открывает окно, не сохраняет файл и не ищет предметы в мире.


<a id="api-uo-getstatictileat"></a>
### [UO.GetStaticTileAt](RU-UO-Topic-world-geometry#uo-getstatictileat)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Возвращает расширенную запись одной записи над землёй выбранной клетки.


<a id="api-uo-getstatictiledata"></a>
### [UO.GetStaticTileData](RU-UO-Topic-world-geometry#uo-getstatictiledata)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает расширенную справочную запись static graphic из tiledata.


<a id="api-uo-getstatictiles"></a>
### [UO.GetStaticTiles](RU-UO-Topic-world-geometry#uo-getstatictiles)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает записи над землёй в одной клетке текущей карты.


<a id="api-uo-gettileflags"></a>
### [UO.GetTileFlags](RU-UO-Topic-world-geometry#uo-gettileflags)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает битовую маску свойств graphic из записи tiledata.


<a id="api-uo-gettileheight"></a>
### [UO.GetTileHeight](RU-UO-Topic-world-geometry#uo-gettileheight)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает высоту graphic из записи tiledata.


<a id="api-uo-gettilename"></a>
### [UO.GetTileName](RU-UO-Topic-world-geometry#uo-gettilename)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает название graphic из записи tiledata.


<a id="api-uo-gettilexym"></a>
### [UO.GetTileXYM](RU-UO-Topic-world-geometry#uo-gettilexym)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает совпавшие graphic ID из цепочки объектов клетки текущей загруженной игровой карты.


<a id="api-uo-getuserstatic"></a>
### [UO.GetUserStatic](RU-UO-Topic-world-geometry#uo-getuserstatic)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает сохранённую пользовательскую static-запись.


<a id="api-uo-getuserstatics"></a>
### [UO.GetUserStatics](RU-UO-Topic-world-geometry#uo-getuserstatics)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает state.UserStatics.


<a id="api-uo-infotile"></a>
### [UO.InfoTile](RU-UO-Topic-diagnostics-introspection#uo-infotile)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Без аргументов включает выбор земли или статического тайла и открывает информацию о выбранной клетке. Предмет или персонаж таким тайлом не считается. Форма с координатами выводит информацию о клетке текущей карты в журнал; без интерактивного выбора используются координаты персонажа.

<a id="api-uo-isminetile"></a>
### [UO.IsMineTile](RU-UO-Topic-world-geometry-Part-2#uo-isminetile)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Проверяет признаки клетки по локальным данным карты.


<a id="api-uo-istreetile"></a>
### [UO.IsTreeTile](RU-UO-Topic-world-geometry-Part-2#uo-istreetile)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Проверяет признаки клетки по локальным данным карты.


<a id="api-uo-iswatertile"></a>
### [UO.IsWaterTile](RU-UO-Topic-world-geometry-Part-2#uo-iswatertile)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Проверяет признаки клетки по локальным данным карты.


<a id="api-uo-lasttile"></a>
### [UO.LastTile](RU-UO-Topic-targeting#uo-lasttile)

[Targeting](RU-UO-Topic-targeting)

Читает сохранённую последнюю tile-цель.


<a id="api-uo-privategettile"></a>
### [UO.PrivateGetTile](RU-UO-Topic-world-geometry-Part-2#uo-privategettile)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Ищет первый graphic в заданном диапазоне в локальной клетке.


<a id="api-uo-readstaticsxy"></a>
### [UO.ReadStaticsXY](RU-UO-Topic-world-geometry-Part-2#uo-readstaticsxy)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает плоские static-записи текущей карты в клетке.


<a id="api-uo-userstaticexists"></a>
### [UO.UserStaticExists](RU-UO-Topic-world-geometry-Part-2#uo-userstaticexists)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Проверяет наличие ID в пользовательских static-записях.
