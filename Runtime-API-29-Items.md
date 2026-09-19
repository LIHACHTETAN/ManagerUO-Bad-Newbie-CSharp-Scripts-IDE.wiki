# Runtime API — Предметы

**Символов: 19**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-addtype"></a>
### [UO.AddType](API-UO-AddType)

[Items](UO-Topic-items)

Список типов находится в закладке Object Types.

<a id="api-uo-count"></a>
### [UO.Count](API-UO-Count)

[Search](UO-Topic-search)

Ищет предметы с типом ObjType в рюкзаке персонажа (только верхний уровень, без подконтейнеров) и возвращает общее количество с учётом стеков ( FindFullQuantity ).

<a id="api-uo-countex"></a>
### [UO.CountEx](API-UO-CountEx)

[Search](UO-Topic-search)

Ищет предметы с типом ObjType и цветом Color в указанном контейнере Container (только верхний уровень, без подконтейнеров) и возвращает общее количество с учётом стеков ( FindFullQuantity ).

<a id="api-uo-countground"></a>
### [UO.CountGround](API-UO-CountGround)

[Search](UO-Topic-search)

Ищет предметы с типом ObjType на земле и возвращает общее количество с учётом стеков ( FindFullQuantity ).

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](API-UO-DeleteObject)

[Items](UO-Topic-items)

Удаляет сохранённое имя объекта из таблицы runtime. Не удаляет предмет из игрового мира. При отсутствии имени сообщает об этом.

<a id="api-uo-dragitem"></a>
### [UO.DragItem](API-UO-DragItem)

[Items](UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](API-UO-EUO2Type)

[Conversion & Compatibility](UO-Topic-conversion-compatibility)

Декодирует буквенную запись EasyUO в числовой идентификатор. Обе команды используют DecodeEasyUoId; результат — Integer, а не hex-строка.

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](API-UO-GetFoundItems)

[Search](UO-Topic-search)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](API-UO-GetSerial)

[Items](UO-Topic-items)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - сериал.

<a id="api-uo-gettype"></a>
### [UO.GetType](API-UO-GetType)

[Items](UO-Topic-items)

Возвращает графический тип (art ID) объекта с указанным ObjID .

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](API-UO-GetWordCount)

[Files / JSON / Data](UO-Topic-files-json-data)

Возвращает количество непустых частей строки. Без delimiter разделителями являются пробельные символы; явно заданная непустая строка используется как точный разделитель.

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](API-UO-IsObjectExists)

[Items](UO-Topic-items)

Возвращает True , если объект с указанным ID существует в локальном кэше объектов, иначе False .

<a id="api-uo-lastobject"></a>
### [UO.LastObject](API-UO-LastObject)

[Items](UO-Topic-items)

Возвращает серийный номер (ID) последнего объекта, который был использован через UseObject , UseType или аналогичные методы.

<a id="api-uo-linecount"></a>
### [UO.LineCount](API-UO-LineCount)

[Journal](UO-Topic-journal)

Возвращает количество совпадений, найденных последним вызовом InJournal или InJournalBetweenTimes .

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](API-UO-LineMsgType)

[Journal](UO-Topic-journal)

Возвращает тип сообщения последней найденной записи журнала.

<a id="api-uo-linetype"></a>
### [UO.LineType](API-UO-LineType)

[Journal](UO-Topic-journal)

Возвращает код типа последней найденной записи журнала.

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](API-UO-MakeFakeItem)

[Items](UO-Topic-items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, Basic allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](API-UO-ReceiveObjectName)

[Items](UO-Topic-items)

Посылает одиночный клик по объекту для запроса имени. Если задан timeout, ждёт появления непустого имени до этого срока с проверкой не реже 25 мс; timeout в миллисекундах. Без второго аргумента длительного ожидания нет. Команда ничего не возвращает; имя читайте через GetName.

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](API-UO-SetBadObject)

[Search](UO-Topic-search)

Помечает объекты заданного типа и цвета как непроходимые в указанном радиусе для системы поиска пути.
