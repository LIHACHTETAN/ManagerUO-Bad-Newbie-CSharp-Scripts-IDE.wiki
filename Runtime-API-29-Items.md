[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Runtime API — Предмети

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addtype"></a>
### [UO.AddType](API-UO-AddType)

[Предмети](UO-Topic-items)

Список типів міститься в закладці Object Types.

<a id="api-uo-count"></a>
### [UO.Count](API-UO-Count)

[Пошук](UO-Topic-search)

Шукає предмети з типом ObjType у рюкзаку персонажа (тільки верхній рівень, без підконтейнерів) та повертає загальну кількість з урахуванням стеків ( FindFullQuantity ).

<a id="api-uo-countex"></a>
### [UO.CountEx](API-UO-CountEx)

[Пошук](UO-Topic-search)

Шукає предмети з типом ObjType та кольором Color у зазначеному контейнері Container (тільки верхній рівень, без підконтейнерів) та повертає загальну кількість з урахуванням стеків ( FindFullQuantity ).

<a id="api-uo-countground"></a>
### [UO.CountGround](API-UO-CountGround)

[Пошук](UO-Topic-search)

Шукає предмети з типом ObjType на землі та повертає загальну кількість з урахуванням стеків (FindFullQuantity).

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](API-UO-DeleteObject)

[Предмети](UO-Topic-items)

Видаляє збережене ім'я об'єкта з таблиці runtime. Чи не видаляє предмет з ігрового світу. За відсутності імені повідомляє про це.

<a id="api-uo-dragitem"></a>
### [UO.DragItem](API-UO-DragItem)

[Предмети](UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](API-UO-EUO2Type)

[Перетворення та сумісність](UO-Topic-conversion-compatibility)

Декодує літерний запис EasyUO у числовий ідентифікатор. Обидві команди використовують DecodeEasyUoId; результат - int, а не hex-рядок.

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](API-UO-GetFoundItems)

[Пошук](UO-Topic-search)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](API-UO-GetSerial)

[Предмети](UO-Topic-items)

Повертає параметр об'єкта (за замовчуванням – персонажа гравця) – серіал.

<a id="api-uo-gettype"></a>
### [UO.GetType](API-UO-GetType)

[Предмети](UO-Topic-items)

Повертає графічний тип (art ID) об'єкта із зазначеним ObjID .

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](API-UO-GetWordCount)

[Файли / JSON / Дані](UO-Topic-files-json-data)

Повертає кількість непустих частин рядка. Без delimiter роздільниками є пробільні символи; явно заданий непустий рядок використовується як точний роздільник.

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](API-UO-IsObjectExists)

[Предмети](UO-Topic-items)

Повертає true, якщо об'єкт із зазначеним ID існує в локальному кеші об'єктів, інакше false.

<a id="api-uo-lastobject"></a>
### [UO.LastObject](API-UO-LastObject)

[Предмети](UO-Topic-items)

Повертає серійний номер (ID) останнього об'єкта, який був використаний через UseObject , UseType або аналогічні методи.

<a id="api-uo-linecount"></a>
### [UO.LineCount](API-UO-LineCount)

[Journal](UO-Topic-journal)

Повертає кількість збігів, знайдених останнім викликом InJournal або InJournalBetweenTimes .

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](API-UO-LineMsgType)

[Journal](UO-Topic-journal)

Повертає тип повідомлення останнього знайденого запису журналу.

<a id="api-uo-linetype"></a>
### [UO.LineType](API-UO-LineType)

[Journal](UO-Topic-journal)

Повертає код типу останнього знайденого запису журналу.

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](API-UO-MakeFakeItem)

[Предмети](UO-Topic-items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, C# allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](API-UO-ReceiveObjectName)

[Предмети](UO-Topic-items)

Посилає одиночний клік об'єктом для запиту імені. Якщо заданий timeout, чекає на появу непустого імені до цього терміну з перевіркою не рідше 25 мс; timeout у мілісекундах. Без другого аргументу тривалого очікування немає. Команда нічого не повертає; Ім'я читайте через GetName.

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](API-UO-SetBadObject)

[Пошук](UO-Topic-search)

Позначає об'єкти заданого типу та кольору як непрохідні у вказаному радіусі системи пошуку шляху.
