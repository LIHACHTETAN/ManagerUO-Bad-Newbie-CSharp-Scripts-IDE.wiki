[Українська](Runtime-API-34-Tiles-and-Statics) · [Русский](RU-Runtime-API-34-Tiles-and-Statics) · [English](EN-Runtime-API-34-Tiles-and-Statics) · [Deutsch](DE-Runtime-API-34-Tiles-and-Statics) · [Français](FR-Runtime-API-34-Tiles-and-Statics) · [Italiano](IT-Runtime-API-34-Tiles-and-Statics) · [Español](ES-Runtime-API-34-Tiles-and-Statics) · [繁體中文](ZH-TW-Runtime-API-34-Tiles-and-Statics) · [日本語](JA-Runtime-API-34-Tiles-and-Statics) · [한국어](KO-Runtime-API-34-Tiles-and-Statics)

# Runtime API — Тайли та статика

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-adduserstatic"></a>
### [UO.AddUserStatic](UO-Topic-world-geometry#uo-adduserstatic)

[Світ і геометрія](UO-Topic-world-geometry)

Додає запис користувача статика в локальний стан скриптів. Числовий graphic використовується для локальної перевірки перешкод pathfinder'ом; об'єкт на сервері не створюється. Двоххаргументний виклик з ненумерованим текстом зберігає legacy-значення і не додає статик у pathfinder.


<a id="api-uo-clearuserstatics"></a>
### [UO.ClearUserStatics](UO-Topic-world-geometry#uo-clearuserstatics)

[Світ і геометрія](UO-Topic-world-geometry)

Видаляє всі власні static записи runtime і локальні статичні об'єкти менеджера.


<a id="api-uo-getlandscapetile"></a>
### [UO.GetLandscapeTile](UO-Topic-world-geometry#uo-getlandscapetile)

[Світ і геометрія](UO-Topic-world-geometry)

Читає землю однієї клітки поточної картки.


<a id="api-uo-getlandtileat"></a>
### [UO.GetLandTileAt](UO-Topic-world-geometry#uo-getlandtileat)

[Світ і геометрія](UO-Topic-world-geometry)

Повертає розширений запис землі обраної клітини.


<a id="api-uo-getlandtiledata"></a>
### [UO.GetLandTileData](UO-Topic-world-geometry#uo-getlandtiledata)

[Світ і геометрія](UO-Topic-world-geometry)

Читає розширений довідковий запис землі з tiledata.


<a id="api-uo-getstaticart"></a>
### [UO.GetStaticArt](UO-Topic-world-geometry#uo-getstaticart)

[Світ і геометрія](UO-Topic-world-geometry)

Отримує зображення одного Graphic із встановлених файлів графіки Ultima Online та повертає його у пам'яті у форматі BMP. Стане в нагоді для перевірки своїх ігрових ресурсів, розмірів іконки, читання кольору пікселя та порівняння пофарбованих варіантів предмета. Команда сама не відкриває вікно, не зберігає файл та не шукає предметів у світі.


<a id="api-uo-getstatictileat"></a>
### [UO.GetStaticTileAt](UO-Topic-world-geometry#uo-getstatictileat)

[Світ і геометрія](UO-Topic-world-geometry)

Повертає розширений запис одного запису над землею вибраної клітини.


<a id="api-uo-getstatictiledata"></a>
### [UO.GetStaticTileData](UO-Topic-world-geometry#uo-getstatictiledata)

[Світ і геометрія](UO-Topic-world-geometry)

Читає розширений довідковий запис static graphic з tiledata.


<a id="api-uo-getstatictiles"></a>
### [UO.GetStaticTiles](UO-Topic-world-geometry#uo-getstatictiles)

[Світ і геометрія](UO-Topic-world-geometry)

Читає записи над землею в одній клітці карти.


<a id="api-uo-gettileflags"></a>
### [UO.GetTileFlags](UO-Topic-world-geometry#uo-gettileflags)

[Світ і геометрія](UO-Topic-world-geometry)

Читає бітову маску властивостей graphic із запису tiledata.


<a id="api-uo-gettileheight"></a>
### [UO.GetTileHeight](UO-Topic-world-geometry#uo-gettileheight)

[Світ і геометрія](UO-Topic-world-geometry)

Читає висоту graphic із запису tiledata.


<a id="api-uo-gettilename"></a>
### [UO.GetTileName](UO-Topic-world-geometry#uo-gettilename)

[Світ і геометрія](UO-Topic-world-geometry)

Читає назву graphic із запису tiledata.


<a id="api-uo-gettilexym"></a>
### [UO.GetTileXYM](UO-Topic-world-geometry#uo-gettilexym)

[Світ і геометрія](UO-Topic-world-geometry)

Читає graphic ID з ланцюжка об'єктів клітини поточної завантаженої ігрової карти.


<a id="api-uo-getuserstatic"></a>
### [UO.GetUserStatic](UO-Topic-world-geometry#uo-getuserstatic)

[Світ і геометрія](UO-Topic-world-geometry)

Читає збережений користувача static-запис.


<a id="api-uo-getuserstatics"></a>
### [UO.GetUserStatics](UO-Topic-world-geometry#uo-getuserstatics)

[Світ і геометрія](UO-Topic-world-geometry)

Читає state. UserStatics.


<a id="api-uo-infotile"></a>
### [UO.InfoTile](UO-Topic-diagnostics-introspection#uo-infotile)

[Діагностика та самоаналіз](UO-Topic-diagnostics-introspection)

Без аргументів включає вибір землі або статичного тайлу та відкриває інформацію про обрану клітину. Предмет чи персонаж таким тайлом не вважається. Форма з координатами виводить інформацію про клітину поточної картки до журналу; без інтерактивного вибору використовують координати персонажа.

<a id="api-uo-isminetile"></a>
### [UO.IsMineTile](UO-Topic-world-geometry-Part-2#uo-isminetile)

[Світ і геометрія](UO-Topic-world-geometry)

Перевіряє ознаки клітини за локальними даними картки.


<a id="api-uo-istreetile"></a>
### [UO.IsTreeTile](UO-Topic-world-geometry-Part-2#uo-istreetile)

[Світ і геометрія](UO-Topic-world-geometry)

Перевіряє ознаки клітини за локальними даними картки.


<a id="api-uo-iswatertile"></a>
### [UO.IsWaterTile](UO-Topic-world-geometry-Part-2#uo-iswatertile)

[Світ і геометрія](UO-Topic-world-geometry)

Перевіряє ознаки клітини за локальними даними картки.


<a id="api-uo-lasttile"></a>
### [UO.LastTile](UO-Topic-targeting#uo-lasttile)

[Targeting](UO-Topic-targeting)

Читає збережену останню tile-мету.


<a id="api-uo-privategettile"></a>
### [UO.PrivateGetTile](UO-Topic-world-geometry-Part-2#uo-privategettile)

[Світ і геометрія](UO-Topic-world-geometry)

Шукає перший graphic у заданому діапазоні у локальній клітині.


<a id="api-uo-readstaticsxy"></a>
### [UO.ReadStaticsXY](UO-Topic-world-geometry-Part-2#uo-readstaticsxy)

[Світ і геометрія](UO-Topic-world-geometry)

Читає плоскі static запис поточної карти в клітці.


<a id="api-uo-userstaticexists"></a>
### [UO.UserStaticExists](UO-Topic-world-geometry-Part-2#uo-userstaticexists)

[Світ і геометрія](UO-Topic-world-geometry)

Перевіряє наявність ID у користувацьких static-записах.
