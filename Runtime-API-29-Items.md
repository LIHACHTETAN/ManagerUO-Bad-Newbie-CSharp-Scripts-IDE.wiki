[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Runtime API — Предмети

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addtype"></a>
### [UO.AddType](UO-Topic-items#uoaddtype)

[Предмети](UO-Topic-items)

Зберігає зрозуміле ім'я для графічного типу предмета або mobile тіла. Наприклад, після UO.AddType("bandage", 0x0E21) можна шукати або використовувати бинти через ім'я "bandage", не повторюючи числовий type у кожному рядку. Це налаштування відповідності ім'я → Graphic, а не створення предмета та не запам'ятовування одного конкретного ID.


<a id="api-uo-count"></a>
### [UO.Count](UO-Topic-search#uocount)

[Пошук](UO-Topic-search)

Виконує пошук та підсумовує одиниці знайдених предметів.


<a id="api-uo-countex"></a>
### [UO.CountEx](UO-Topic-search#uocountex)

[Пошук](UO-Topic-search)

Виконує пошук та підсумовує одиниці знайдених предметів.


<a id="api-uo-countground"></a>
### [UO.CountGround](UO-Topic-search#uocountground)

[Пошук](UO-Topic-search)

Виконує пошук та підсумовує одиниці знайдених предметів.


<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](UO-Topic-items#uodeleteobject)

[Предмети](UO-Topic-items)

Видаляє збережене ім'я об'єкта з таблиці runtime.


<a id="api-uo-dragitem"></a>
### [UO.DragItem](UO-Topic-items#uodragitem)

[Предмети](UO-Topic-items)

Піднімає конкретну річ та запам'ятовує її для DropItem цього runtime.


<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](UO-Topic-conversion-compatibility#uoeuo2type)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Декодує літерний запис EasyUO на основі 26 з A=0.


<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](UO-Topic-search-Part-2#uogetfounditems)

[Пошук](UO-Topic-search)

Створює копію списку ID останнього звичайного пошуку.


<a id="api-uo-getserial"></a>
### [UO.GetSerial](UO-Topic-items#uogetserial)

[Предмети](UO-Topic-items)

Дозволяє ім'я об'єкта в його serial і форматує serial як hex-рядок.


<a id="api-uo-gettype"></a>
### [UO.GetType](UO-Topic-items#uogettype)

[Предмети](UO-Topic-items)

Читає числові graphic предмет або body персонажа.


<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](UO-Topic-files-json-data#uogetwordcount)

[Файли / JSON / Дані](UO-Topic-files-json-data)

Вважає непустими поля тексту. Дозволяє перевірити кількість координат перед розбором та визначити межі перебору списку.


<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](UO-Topic-items#uoisobjectexists)

[Предмети](UO-Topic-items)

Перевіряє наявність невидаленого об’єкта в локальному світі клієнта.


<a id="api-uo-lastobject"></a>
### [UO.LastObject](UO-Topic-items#uolastobject)

[Предмети](UO-Topic-items)

Читає serial останнього використаного об'єкта.


<a id="api-uo-linecount"></a>
### [UO.LineCount](UO-Topic-journal#uolinecount)

[Journal](UO-Topic-journal)

Читає кількість відповідних рядків останнього пошуку.


<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](UO-Topic-journal#uolinemsgtype)

[Journal](UO-Topic-journal)

Повертає тип мережного повідомлення вибраного запису журналу.


<a id="api-uo-linetype"></a>
### [UO.LineType](UO-Topic-journal#uolinetype)

[Journal](UO-Topic-journal)

Повертає категорію тексту вибраного запису журналу.


<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](UO-Topic-items#uomakefakeitem)

[Предмети](UO-Topic-items)

Створює чи змінює лише локальний предмет клієнта.


<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](UO-Topic-items-Part-2#uoreceiveobjectname)

[Предмети](UO-Topic-items)

Запитує ім'я single-click запитом.


<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](UO-Topic-search-Part-2#uosetbadobject)

[Пошук](UO-Topic-search)

Виключає з наступних маршрутів та запитів шляху клітини навколо завантажених предметів світу, вибраних graphic та hue.
