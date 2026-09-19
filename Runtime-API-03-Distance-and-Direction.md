# Runtime API — Расстояние и направление

**Символов: 3**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-calcdir"></a>
### [UO.CalcDir](API-UO-CalcDir)

[Movement](UO-Topic-movement)

Вычисляет направление для шага из точки ( Xfrom , Yfrom ) в точку ( Xto , Yto ).

<a id="api-uo-finddistance"></a>
### [UO.FindDistance](API-UO-FindDistance)

[Search](UO-Topic-search)

Задаёт горизонтальный радиус поиска (в тайлах) для поиска на земле методами FindType , FindTypeEx , FindTypesArrayEx и связанными.

<a id="api-uo-getdistance"></a>
### [UO.GetDistance](API-UO-GetDistance)

[World & Geometry](UO-Topic-world-geometry)

Calculates tile distance. The 4-coordinate overload consumes both coordinate pairs; object forms resolve the object from the currently loaded world.
