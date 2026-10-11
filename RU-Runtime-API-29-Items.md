[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Runtime API — Предметы

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addtype"></a>
### [UO.AddType](RU-API-UO-AddType)

[Предметы](RU-UO-Topic-items)

Список типов находится в закладке Object Types.

<a id="api-uo-count"></a>
### [UO.Count](RU-API-UO-Count)

[Поиск](RU-UO-Topic-search)

Ищет предметы с типом ObjType в рюкзаке персонажа (только верхний уровень, без подконтейнеров) и возвращает общее количество с учётом стеков ( FindFullQuantity ).

<a id="api-uo-countex"></a>
### [UO.CountEx](RU-API-UO-CountEx)

[Поиск](RU-UO-Topic-search)

Ищет предметы с типом ObjType и цветом Color в указанном контейнере Container (только верхний уровень, без подконтейнеров) и возвращает общее количество с учётом стеков ( FindFullQuantity ).

<a id="api-uo-countground"></a>
### [UO.CountGround](RU-API-UO-CountGround)

[Поиск](RU-UO-Topic-search)

Ищет предметы с типом ObjType на земле и возвращает общее количество с учётом стеков ( FindFullQuantity ).

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](RU-API-UO-DeleteObject)

[Предметы](RU-UO-Topic-items)

Удаляет сохранённое имя объекта из таблицы runtime. Не удаляет предмет из игрового мира. При отсутствии имени сообщает об этом.

<a id="api-uo-dragitem"></a>
### [UO.DragItem](RU-API-UO-DragItem)

[Предметы](RU-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](RU-API-UO-EUO2Type)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Декодирует буквенную запись EasyUO в числовой идентификатор. Обе команды используют DecodeEasyUoId; результат — int, а не hex-строка.

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](RU-API-UO-GetFoundItems)

[Поиск](RU-UO-Topic-search)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](RU-API-UO-GetSerial)

[Предметы](RU-UO-Topic-items)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - сериал.

<a id="api-uo-gettype"></a>
### [UO.GetType](RU-API-UO-GetType)

[Предметы](RU-UO-Topic-items)

Возвращает графический тип (art ID) объекта с указанным ObjID .

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](RU-API-UO-GetWordCount)

[Файлы / JSON / Данные](RU-UO-Topic-files-json-data)

Возвращает количество непустых частей строки. Без delimiter разделителями являются пробельные символы; явно заданная непустая строка используется как точный разделитель.

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](RU-API-UO-IsObjectExists)

[Предметы](RU-UO-Topic-items)

Возвращает true , если объект с указанным ID существует в локальном кэше объектов, иначе false .

<a id="api-uo-lastobject"></a>
### [UO.LastObject](RU-API-UO-LastObject)

[Предметы](RU-UO-Topic-items)

Возвращает серийный номер (ID) последнего объекта, который был использован через UseObject , UseType или аналогичные методы.

<a id="api-uo-linecount"></a>
### [UO.LineCount](RU-API-UO-LineCount)

[Journal](RU-UO-Topic-journal)

Возвращает количество совпадений, найденных последним вызовом InJournal или InJournalBetweenTimes .

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](RU-API-UO-LineMsgType)

[Journal](RU-UO-Topic-journal)

Возвращает тип сообщения последней найденной записи журнала.

<a id="api-uo-linetype"></a>
### [UO.LineType](RU-API-UO-LineType)

[Journal](RU-UO-Topic-journal)

Возвращает код типа последней найденной записи журнала.

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](RU-API-UO-MakeFakeItem)

[Предметы](RU-UO-Topic-items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, C# allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](RU-API-UO-ReceiveObjectName)

[Предметы](RU-UO-Topic-items)

Посылает одиночный клик по объекту для запроса имени. Если задан timeout, ждёт появления непустого имени до этого срока с проверкой не реже 25 мс; timeout в миллисекундах. Без второго аргумента длительного ожидания нет. Команда ничего не возвращает; имя читайте через GetName.

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](RU-API-UO-SetBadObject)

[Поиск](RU-UO-Topic-search)

Помечает объекты заданного типа и цвета как непроходимые в указанном радиусе для системы поиска пути.
