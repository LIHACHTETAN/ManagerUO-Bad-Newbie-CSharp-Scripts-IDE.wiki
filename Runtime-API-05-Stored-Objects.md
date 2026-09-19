# Runtime API — Сохранённые объекты

**Символов: 5**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-ground"></a>
### [ground](API-ground)

Именованный объект, разрешаемый из текущего состояния клиента. Используйте как аргумент serial/object; наличие такого имени не гарантирует, что соответствующий объект сейчас существует.

<a id="api-my"></a>
### [my](API-my)

Именованный объект, разрешаемый из текущего состояния клиента. Используйте как аргумент serial/object; наличие такого имени не гарантирует, что соответствующий объект сейчас существует.

<a id="api-uo-addobject"></a>
### [UO.AddObject](API-UO-AddObject)

[Items](UO-Topic-items)

Список обьектов находится в закладке Objects.

<a id="api-uo-easyobject"></a>
### [UO.EasyObject](API-UO-EasyObject)

[Items](UO-Topic-items)

Выводит сериал обьекта в формате EasyUO.

<a id="api-uo-userobject"></a>
### [UO.UserObject](API-UO-UserObject)

[Items](UO-Topic-items)

Разрешает serial или сохранённое имя, затем применяет объект через UseObject (двойной клик). UseWorldObject является алиасом UserObject. Это не создание нового мирового объекта.
