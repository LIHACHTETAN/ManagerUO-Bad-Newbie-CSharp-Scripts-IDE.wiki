# Runtime API — Yoko BASIC

**Версия 51.0.1 · Символов: 20**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-arraycontains"></a>
### [ArrayContains](API-ArrayContains)

Возвращает 1, если первый аргумент является массивом и содержит значение pattern, иначе 0. Результат — число, не массив. Для сравнения элементов используется равенство значений runtime.

<a id="api-basicmod"></a>
### [BasicMod](API-BasicMod)

Целочисленный остаток numerator % denominator. Знаменатель 0 вызывает ошибку runtime; знаменатель -1 возвращает 0, включая минимальный Integer.

<a id="api-basicxor"></a>
### [BasicXor](API-BasicXor)

Логическое исключающее ИЛИ: аргументы преобразуются в числа и сравниваются с нулём. Возвращает 1, если истинен ровно один аргумент, иначе 0. Это не побитовое XOR целых чисел.

<a id="api-getarraylength"></a>
### [GetArrayLength](API-GetArrayLength)

Возвращает число элементов массива. Передавая результат другой команды, сначала убедитесь, что она возвращает массив, а не Integer или строку.

<a id="api-getlandtilesarray"></a>
### [GetLandTilesArray](API-GetLandTilesArray)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-getlandtilesarrayex"></a>
### [GetLandTilesArrayEx](API-GetLandTilesArrayEx)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-getpatharray"></a>
### [GetPathArray](API-GetPathArray)

Builds a path using the ClassicUO pathfinder and returns the resulting point array; optimization flags affect the registered path strategy.

<a id="api-getpatharray3d"></a>
### [GetPathArray3D](API-GetPathArray3D)

Builds a 3D path and returns X/Y/Z points. AccuracyZ is part of the destination condition and Run influences step sequencing.

<a id="api-getstatictilesarray"></a>
### [GetStaticTilesArray](API-GetStaticTilesArray)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-getstatictilesarrayex"></a>
### [GetStaticTilesArrayEx](API-GetStaticTilesArrayEx)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-getworldtilesarray"></a>
### [GetWorldTilesArray](API-GetWorldTilesArray)

Возвращает массив записей тайлов и загруженных мировых предметов в прямоугольнике с включёнными границами. Порядок min/max нормализуется. Координаты ограничены 0–65535, map — 0–255, площадь — не более 1 000 000 клеток; выход за эти ограничения вызывает ошибку runtime. Игровые данные другой незагруженной карты могут быть недоступны.

<a id="api-uo-findtypesarrayex"></a>
### [UO.FindTypesArrayEx](API-UO-FindTypesArrayEx)

Ищет объекты, соответствующие любой комбинации из массивов типов ObjTypes , цветов Colors и контейнеров Containers .

<a id="api-uo-getarraylength"></a>
### [UO.GetArrayLength](API-UO-GetArrayLength)

Возвращает число элементов массива. Передавая результат другой команды, сначала убедитесь, что она возвращает массив, а не Integer или строку.

<a id="api-uo-getlandtilesarray"></a>
### [UO.GetLandTilesArray](API-UO-GetLandTilesArray)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getlandtilesarrayex"></a>
### [UO.GetLandTilesArrayEx](API-UO-GetLandTilesArrayEx)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getpatharray"></a>
### [UO.GetPathArray](API-UO-GetPathArray)

Builds a path using the ClassicUO pathfinder and returns the resulting point array; optimization flags affect the registered path strategy.

<a id="api-uo-getpatharray3d"></a>
### [UO.GetPathArray3D](API-UO-GetPathArray3D)

Builds a 3D path and returns X/Y/Z points. AccuracyZ is part of the destination condition and Run influences step sequencing.

<a id="api-uo-getstatictilesarray"></a>
### [UO.GetStaticTilesArray](API-UO-GetStaticTilesArray)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getstatictilesarrayex"></a>
### [UO.GetStaticTilesArrayEx](API-UO-GetStaticTilesArrayEx)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getworldtilesarray"></a>
### [UO.GetWorldTilesArray](API-UO-GetWorldTilesArray)

Возвращает массив записей тайлов и загруженных мировых предметов в прямоугольнике с включёнными границами. Порядок min/max нормализуется. Координаты ограничены 0–65535, map — 0–255, площадь — не более 1 000 000 клеток; выход за эти ограничения вызывает ошибку runtime. Игровые данные другой незагруженной карты могут быть недоступны.
