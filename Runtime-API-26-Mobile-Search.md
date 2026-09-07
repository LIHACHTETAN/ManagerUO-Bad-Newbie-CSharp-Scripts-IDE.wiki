# Runtime API — Поиск персонажей

**Версия 51.0.1 · Символов: 2**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-findbynotoriety"></a>
### [UO.FindByNotoriety](API-UO-FindByNotoriety)

Ищет загруженного персонажа по расстоянию и маске notoriety. Возвращает serial или 0. Принимает от 2 до 32 аргументов: distance и до 31 значения notoriety. Маска может передаваться также строкой или массивом; применяются общие фильтры поиска.

<a id="api-uo-findmobile"></a>
### [UO.FindMobile](API-UO-FindMobile)

Searches loaded ClassicUO mobiles with progressively narrower state/range/vertical/direction/kind filters. The zero-argument form is equivalent to all filters set to 'all'. Returns the selected mobile serial or 0 when no mobile matches.
