[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Runtime API — Предметы

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addtype"></a>
### [UO.AddType](RU-UO-Topic-items#uo-addtype)

[Предметы](RU-UO-Topic-items)

Сохраняет понятное имя для графического типа предмета или тела mobile. Например, после UO.AddType("bandage", 0x0E21) можно искать или использовать бинты через имя "bandage", не повторяя числовой type в каждой строке. Это настройка соответствия имя → Graphic, а не создание предмета и не запоминание одного конкретного ID.


<a id="api-uo-count"></a>
### [UO.Count](RU-UO-Topic-search#uo-count)

[Поиск](RU-UO-Topic-search)

Выполняет поиск и суммирует единицы найденных предметов.


<a id="api-uo-countex"></a>
### [UO.CountEx](RU-UO-Topic-search#uo-countex)

[Поиск](RU-UO-Topic-search)

Выполняет поиск и суммирует единицы найденных предметов.


<a id="api-uo-countground"></a>
### [UO.CountGround](RU-UO-Topic-search#uo-countground)

[Поиск](RU-UO-Topic-search)

Выполняет поиск и суммирует единицы найденных предметов.


<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](RU-UO-Topic-items#uo-deleteobject)

[Предметы](RU-UO-Topic-items)

Удаляет сохранённое имя объекта из таблицы runtime.


<a id="api-uo-dragitem"></a>
### [UO.DragItem](RU-UO-Topic-items#uo-dragitem)

[Предметы](RU-UO-Topic-items)

Поднимает конкретный предмет и запоминает его для DropItem этого runtime.


<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](RU-UO-Topic-conversion-compatibility#uo-euo2type)

[Преобразование и совместимость](RU-UO-Topic-conversion-compatibility)

Декодирует буквенную запись EasyUO по основанию 26 с A=0.


<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](RU-UO-Topic-search-Part-2#uo-getfounditems)

[Поиск](RU-UO-Topic-search)

Создаёт копию списка ID последнего обычного поиска.


<a id="api-uo-getserial"></a>
### [UO.GetSerial](RU-UO-Topic-items#uo-getserial)

[Предметы](RU-UO-Topic-items)

Разрешает имя объекта в его serial и форматирует serial как hex-строку.


<a id="api-uo-gettype"></a>
### [UO.GetType](RU-UO-Topic-items#uo-gettype)

[Предметы](RU-UO-Topic-items)

Читает числовой graphic предмета или body персонажа.


<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](RU-UO-Topic-files-json-data#uo-getwordcount)

[Файлы / JSON / Данные](RU-UO-Topic-files-json-data)

Считает непустые поля текста. Позволяет проверить число координат перед разбором и определить границы перебора списка.


<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](RU-UO-Topic-items#uo-isobjectexists)

[Предметы](RU-UO-Topic-items)

Проверяет наличие не удалённого объекта в локальном мире клиента.


<a id="api-uo-lastobject"></a>
### [UO.LastObject](RU-UO-Topic-items#uo-lastobject)

[Предметы](RU-UO-Topic-items)

Читает serial последнего использованного объекта.


<a id="api-uo-linecount"></a>
### [UO.LineCount](RU-UO-Topic-journal#uo-linecount)

[Journal](RU-UO-Topic-journal)

Читает количество подходящих строк последнего поиска.


<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](RU-UO-Topic-journal#uo-linemsgtype)

[Journal](RU-UO-Topic-journal)

Возвращает тип сетевого сообщения выбранной записи журнала.


<a id="api-uo-linetype"></a>
### [UO.LineType](RU-UO-Topic-journal#uo-linetype)

[Journal](RU-UO-Topic-journal)

Возвращает категорию текста выбранной записи журнала.


<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](RU-UO-Topic-items#uo-makefakeitem)

[Предметы](RU-UO-Topic-items)

Создаёт или изменяет только локальный предмет клиента.


<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](RU-UO-Topic-items-Part-2#uo-receiveobjectname)

[Предметы](RU-UO-Topic-items)

Запрашивает имя объекта single-click запросом.


<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](RU-UO-Topic-search-Part-2#uo-setbadobject)

[Поиск](RU-UO-Topic-search)

Исключает из следующих маршрутов и запросов пути клетки вокруг загруженных предметов мира, выбранных по graphic и hue.
