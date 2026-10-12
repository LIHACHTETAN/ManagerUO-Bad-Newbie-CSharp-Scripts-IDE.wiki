[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Runtime API — Предмети

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addtype"></a>
### [UO.AddType](UO-Topic-items#uo-addtype)

[Предмети](UO-Topic-items)

Список типів міститься в закладці Object Types.

<a id="api-uo-count"></a>
### [UO.Count](UO-Topic-search#uo-count)

[Пошук](UO-Topic-search)

Шукає предмети з типом ObjType у рюкзаку персонажа (тільки верхній рівень, без підконтейнерів) та повертає загальну кількість з урахуванням стеків ( FindFullQuantity ).

<a id="api-uo-countex"></a>
### [UO.CountEx](UO-Topic-search#uo-countex)

[Пошук](UO-Topic-search)

Шукає предмети з типом ObjType та кольором Color у зазначеному контейнері Container (тільки верхній рівень, без підконтейнерів) та повертає загальну кількість з урахуванням стеків ( FindFullQuantity ).

<a id="api-uo-countground"></a>
### [UO.CountGround](UO-Topic-search#uo-countground)

[Пошук](UO-Topic-search)

Шукає предмети з типом ObjType на землі та повертає загальну кількість з урахуванням стеків (FindFullQuantity).

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](UO-Topic-items#uo-deleteobject)

[Предмети](UO-Topic-items)

Видаляє збережене ім'я об'єкта з таблиці runtime. Чи не видаляє предмет з ігрового світу. За відсутності імені повідомляє про це.

<a id="api-uo-dragitem"></a>
### [UO.DragItem](UO-Topic-items#uo-dragitem)

[Предмети](UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](UO-Topic-conversion-compatibility#uo-euo2type)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Декодує літерний запис EasyUO у числовий ідентифікатор. Обидві команди використовують DecodeEasyUoId; результат - int, а не hex-рядок.

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](UO-Topic-search-Part-2#uo-getfounditems)

[Пошук](UO-Topic-search)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](UO-Topic-items#uo-getserial)

[Предмети](UO-Topic-items)

Повертає параметр об'єкта (за замовчуванням – персонажа гравця) – серіал.

<a id="api-uo-gettype"></a>
### [UO.GetType](UO-Topic-items#uo-gettype)

[Предмети](UO-Topic-items)

Повертає графічний тип (art ID) об'єкта із зазначеним ObjID .

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](UO-Topic-files-json-data#uo-getwordcount)

[Файли / JSON / Дані](UO-Topic-files-json-data)

Повертає кількість непустих частин рядка. Без delimiter роздільниками є пробільні символи; явно заданий непустий рядок використовується як точний роздільник.

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](UO-Topic-items#uo-isobjectexists)

[Предмети](UO-Topic-items)

Повертає true, якщо об'єкт із зазначеним ID існує в локальному кеші об'єктів, інакше false.

<a id="api-uo-lastobject"></a>
### [UO.LastObject](UO-Topic-items#uo-lastobject)

[Предмети](UO-Topic-items)

Повертає серійний номер (ID) останнього об'єкта, який був використаний через UseObject , UseType або аналогічні методи.

<a id="api-uo-linecount"></a>
### [UO.LineCount](UO-Topic-journal#uo-linecount)

[Journal](UO-Topic-journal)

Повертає кількість збігів, знайдених останнім викликом InJournal або InJournalBetweenTimes .

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](UO-Topic-journal#uo-linemsgtype)

[Journal](UO-Topic-journal)

Повертає тип повідомлення останнього знайденого запису журналу.

<a id="api-uo-linetype"></a>
### [UO.LineType](UO-Topic-journal#uo-linetype)

[Journal](UO-Topic-journal)

Повертає код типу останнього знайденого запису журналу.

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](UO-Topic-items#uo-makefakeitem)

[Предмети](UO-Topic-items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, C# allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](UO-Topic-items-Part-2#uo-receiveobjectname)

[Предмети](UO-Topic-items)

Посилає одиночний клік об'єктом для запиту імені. Якщо заданий timeout, чекає на появу непустого імені до цього терміну з перевіркою не рідше 25 мс; timeout у мілісекундах. Без другого аргументу тривалого очікування немає. Команда нічого не повертає; Ім'я читайте через GetName.

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](UO-Topic-search-Part-2#uo-setbadobject)

[Пошук](UO-Topic-search)

Позначає об'єкти заданого типу та кольору як непрохідні у вказаному радіусі системи пошуку шляху.
