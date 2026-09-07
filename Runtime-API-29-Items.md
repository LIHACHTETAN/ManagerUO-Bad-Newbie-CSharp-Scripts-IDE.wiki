# Runtime API — Предметы

**Версия 51.0.1 · Символов: 23**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-getfounditems"></a>
### [GetFoundItems](API-GetFoundItems)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-getserial"></a>
### [GetSerial](API-GetSerial)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - сериал.

<a id="api-gettype"></a>
### [GetType](API-GetType)

Возвращает графический тип (art ID) объекта с указанным ObjID .

<a id="api-getwordcount"></a>
### [GetWordCount](API-GetWordCount)

Возвращает количество непустых частей строки. Без delimiter разделителями являются пробельные символы; явно заданная непустая строка используется как точный разделитель.

<a id="api-uo-addtype"></a>
### [UO.AddType](API-UO-AddType)

Список типов находится в закладке Object Types.

<a id="api-uo-count"></a>
### [UO.Count](API-UO-Count)

Ищет предметы с типом ObjType в рюкзаке персонажа (только верхний уровень, без подконтейнеров) и возвращает общее количество с учётом стеков ( FindFullQuantity ).

<a id="api-uo-countex"></a>
### [UO.CountEx](API-UO-CountEx)

Ищет предметы с типом ObjType и цветом Color в указанном контейнере Container (только верхний уровень, без подконтейнеров) и возвращает общее количество с учётом стеков ( FindFullQuantity ).

<a id="api-uo-countground"></a>
### [UO.CountGround](API-UO-CountGround)

Ищет предметы с типом ObjType на земле и возвращает общее количество с учётом стеков ( FindFullQuantity ).

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](API-UO-DeleteObject)

Удаляет сохранённое имя объекта из таблицы runtime. Не удаляет предмет из игрового мира. При отсутствии имени сообщает об этом.

<a id="api-uo-dragitem"></a>
### [UO.DragItem](API-UO-DragItem)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](API-UO-EUO2Type)

Декодирует буквенную запись EasyUO в числовой идентификатор. Обе команды используют DecodeEasyUoId; результат — Integer, а не hex-строка.

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](API-UO-GetFoundItems)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](API-UO-GetSerial)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - сериал.

<a id="api-uo-gettype"></a>
### [UO.GetType](API-UO-GetType)

Возвращает графический тип (art ID) объекта с указанным ObjID .

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](API-UO-GetWordCount)

Возвращает количество непустых частей строки. Без delimiter разделителями являются пробельные символы; явно заданная непустая строка используется как точный разделитель.

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](API-UO-IsObjectExists)

Возвращает True , если объект с указанным ID существует в локальном кэше объектов, иначе False .

<a id="api-uo-lastobject"></a>
### [UO.LastObject](API-UO-LastObject)

Возвращает серийный номер (ID) последнего объекта, который был использован через UseObject , UseType или аналогичные методы.

<a id="api-uo-linecount"></a>
### [UO.LineCount](API-UO-LineCount)

Возвращает количество совпадений, найденных последним вызовом InJournal или InJournalBetweenTimes .

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](API-UO-LineMsgType)

Возвращает тип сообщения последней найденной записи журнала.

<a id="api-uo-linetype"></a>
### [UO.LineType](API-UO-LineType)

Возвращает код типа последней найденной записи журнала.

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](API-UO-MakeFakeItem)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, Yoko allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](API-UO-ReceiveObjectName)

Посылает одиночный клик по объекту для запроса имени. Если задан timeout, ждёт появления непустого имени до этого срока с проверкой не реже 25 мс; timeout в миллисекундах. Без второго аргумента длительного ожидания нет. Команда ничего не возвращает; имя читайте через GetName.

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](API-UO-SetBadObject)

Помечает объекты заданного типа и цвета как непроходимые в указанном радиусе для системы поиска пути.
