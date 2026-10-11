[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# Runtime API — Приціл та цілі

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](API-UO-CancelTarget)

[Targeting](UO-Topic-targeting)

Скасує поточний курсор націлення, якщо він активний.

<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](API-UO-CancelWaitTarget)

[Targeting](UO-Topic-targeting)

Скасує поточну пастку на таргет (встановлену через WaitTargetObject , WaitTargetXYZ , WaitTargetTile і т.д.

<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](API-UO-ClientRequestObjectTarget)

[Targeting](UO-Topic-targeting)

Відкриває локальний приціл вибору предмета/персонажу користувачем. Скидає попередню відповідь. Це не очікування серверного прицілу та не автоматична мета. Результат читайте через ClientTargetResponse після ClientTargetResponsePresent/WaitForClientTargetResponse. Вибір землі не сприймається як об'єкт; застарілий callback попереднього запиту ігнорується.

<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](API-UO-ClientRequestTileTarget)

[Targeting](UO-Topic-targeting)

Відкриває локальний приціл користувача, який дозволяє вибрати тайл і об'єкт. Відповідь береться через ClientTargetResponse; новий запит скидає стару відповідь.

<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](API-UO-ClientTargetResponse)

[Targeting](UO-Topic-targeting)

Повертає копію масиву [serial, graphic, x, y, z]. У землі/статики serial дорівнює 0. До відповіді при скасуванні або невідповідному виборі масив порожній. Спочатку перевіряйте його довжину; факт завершення вибору не гарантує п'яти елементів.

<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](API-UO-ClientTargetResponsePresent)

[Targeting](UO-Topic-targeting)

Повертає 1, якщо callback останнього вибору користувача вже завершився, інакше 0. Завершення може означати скасування; окремо перевіряйте довжину ClientTargetResponse().

<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](API-UO-IsWaitTargetActive)

[Targeting](UO-Topic-targeting)

Повертає true якщо пастка таргета зараз зведена, тобто попередній виклик WaitTargetObject , WaitTargetSelf , WaitTargetLast , WaitTargetTile , WaitTargetXYZ , WaitTargetType або WaitTargetGround поставив у чергу відповідь на таргет, який ще не спрацював.

<a id="api-uo-target"></a>
### [UO.Target](API-UO-Target)

[Targeting](UO-Topic-targeting)

Різні навантаження виконують різні операції. Target() скасовує поточний/підготовлений target. Target(object) ставить об'єкт у чергу, як WaitTargetObject. Target(targetKey,target) відправляє протокольну відповідь з явним ідентифікатором прицілу; target може бути serial, іменованим об'єктом або рядком 'lasttile'. Сім аргументів задають targetKey, об'єкт, targetType, graphic/type, x,y,z; targetType=0 - об'єкт, 1 - клітина. Для звичайного скрипта переважні WaitTargetObject/WaitTargetTile: targetKey для низькорівневої форми повинен відповідати серверному запиту.

<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](API-UO-TargetByResource)

[Targeting](UO-Topic-targeting)

Надсилає серверу пакет "target by resource", націлюючись на вказаний об'єкт із типом ресурсу.

<a id="api-uo-targetid"></a>
### [UO.TargetID](API-UO-TargetID)

[Targeting](UO-Topic-targeting)

Повертає ID поточного курсору цілі.

<a id="api-uo-targeting"></a>
### [UO.Targeting](API-UO-Targeting)

[Targeting](UO-Topic-targeting)

Повертає 1, якщо зараз активний серверний/клієнтський механізм прицілу TargetManager, інакше 0. Перевірка не вибирає мети і не ставить відповідь у чергу.

<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](API-UO-TargetPresent)

[Targeting](UO-Topic-targeting)

Повертає 1, якщо зараз активний серверний/клієнтський механізм прицілу TargetManager, інакше 0. Перевірка не вибирає мети і не ставить відповідь у чергу.

<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](API-UO-TargetToObject)

[Targeting](UO-Topic-targeting)

У цій збірці викликає WaitTargetObject і ставить serial у чергу відповіді. Тому команда може підготувати відповідь і до серверного прицілу. Значення, що повертається, немає; надсилання відповіді не гарантує успіх серверної дії.

<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](API-UO-TargetToTile)

[Targeting](UO-Topic-targeting)

Ставить відповідь type,x,y,z у чергу серверного target через WaitTargetTile. Назва TargetToTile не означає обов'язкової негайної відповіді: якщо прицілу ще немає, відповідь залишається підготовленою.

<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](API-UO-TargetToXYZ)

[Targeting](UO-Topic-targeting)

Ставить координати x,y,z у чергу відповіді серверний приціл з graphic/type=0. Використовуються координати ігрової карти, не пікселі екрану.

<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](API-UO-TicksTarget)

[Targeting](UO-Topic-targeting)

Повертає збережене значення UO.Timer на момент підготовки target у відповідних командах. Одиниця - десята частка секунди; не є ID прицілу.

<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](API-UO-WaitForClientTargetResponse)

[Targeting](UO-Topic-targeting)

Очікує завершення останнього локального вибору користувачем: ?1? — callback отриманий, ?0? — тайм-аут. Параметр у мілісекундах, крок опитування не більше 25 мс. Скасування також завершує запит, тому перевіряйте масив ClientTargetResponse().

<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](API-UO-WaitForTarget)

[Targeting](UO-Topic-targeting)

Чекає на появу серверного прицілу не більше зазначеної кількості мілісекунд. Повертає 1 за наявності прицілу та 0 при закінченні часу. Нульовий чи негативний timeout означає перевірку без тривалого очікування. Період опитування в цій збірці - не більше 25 мс; затвердження старого довідника про 100 мс тут не застосовується. Не вибирає об'єкт та не встановлює автоматичну мету. Перевіряється загальний TargetManager: активний локальний курсор вибору також може впливати на результат. Не використовуйте ClientRequestObjectTarget як спосіб дочекатися серверного запиту.

<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](API-UO-WaitTarget)

[Targeting](UO-Topic-targeting)

Компактний вибір автоматичної мети. Конкретний serial/іменований об'єкт ставиться у чергу безпосередньо. Значення 0 та -1 включають пошук за завантаженими персонажами/предметами з фільтрами type, color, distance, notoriety, nearest та maxZ; враховується Ignore. За відсутності збігу підготовлена ​​мета очищається. Команда не починає каст чи застосування предмета.

<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](API-UO-WaitTargetGround)

[Targeting](UO-Topic-targeting)

Шукає завантажений предмет на землі за графіком та необов'язковим кольором, потім ставить його serial у чергу target. Це пошук предмета, не статичного таїла карти. За відсутності результату скасовує наступну автоматичну відповідь.

<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](API-UO-WaitTargetLast)

[Targeting](UO-Topic-targeting)

Ставить lasttarget у чергу відповіді на серверний приціл. Переконайтеся, що остання ціль ще дійсна.

<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](API-UO-WaitTargetObject)

[Targeting](UO-Topic-targeting)

Ставить serial у чергу відповіді серверний приціл. Якщо приціл доступний, менеджер може відповісти відразу; інакше ціль чекає наступного прицілу. Два аргументи задають послідовність із двох об'єктів. Саму дію (каст, застосування інструменту або навички) ця команда не запускає. Рядкова форма дозволяє іменовані об'єкти, наприклад self і lasttarget.

<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](API-UO-WaitTargetObjectType)

[Targeting](UO-Topic-targeting)

Готує послідовність із двох цілей: явно заданий об'єкт id та знайдений на землі предмет графіки type/кольору color. Якщо один із об'єктів не знайдено, наступна автоматична мета скасовується.

<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](API-UO-WaitTargetSelf)

[Targeting](UO-Topic-targeting)

Ставить поточного персонажа у чергу відповіді серверний приціл. Еквівалент WaitTargetObject("self").

<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](API-UO-WaitTargetTile)

[Targeting](UO-Topic-targeting)

Ставить координати тайла у чергу відповіді серверний приціл. Форма з одним аргументом приймає лише рядок 'lasttile'. Якщо останнього тайла немає, наступна автоматична відповідь скасовується. Форма x,y,z використовує graphic/type=0; Форма type, x, y, z дозволяє вказати графіку. Використовуйте дійсні координати карти та висоту; це команда вибору місцевості мишею.

<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](API-UO-WaitTargetType)

[Targeting](UO-Topic-targeting)

Шукає предмет заданої графіки у рюкзаку, включаючи завантажений вміст вкладених контейнерів, та ставить знайдений serial у чергу target. Опущений color дорівнює - 1 ⟧ (будь-який колір). За відсутності предмета повідомляє про це та скасовує наступну автоматичну відповідь.
