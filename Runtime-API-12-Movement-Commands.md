[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Runtime API — Команди руху

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addstep"></a>
### [UO.AddStep](UO-Topic-movement#uo-addstep)

[Рух](UO-Topic-movement)

Додає надіслані значення до однойменного списку сумісності поточного runtime. Елементи серіалізуються через |; це зміна локального списку, а чи не самостійне ігрове действие.

<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](UO-Topic-movement#uo-cancelmove)

[Рух](UO-Topic-movement)

Забороняє подальше переміщення через менеджер скриптів. CancelMove викликає той самий шлях, що MoveOff. Для наступних команд переміщення роздільну здатність можна відновити MoveOn().

<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](UO-Topic-movement#uo-fixwalk)

[Рух](UO-Topic-movement)

Застаріла команда виправлення іншого клієнта. У ClassicUO тільки друкує повідомлення, що такий патч не потрібний. Не змінює рух, мовлення чи контейнери.

<a id="api-uo-getdirection"></a>
### [UO.GetDirection](UO-Topic-movement#uo-getdirection)

[Рух](UO-Topic-movement)

Повертає напрямок (0–7), у якому звернено мобайл з ObjID .

<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](UO-Topic-world-geometry#uo-getnextstepz)

[Світ і геометрія](UO-Topic-world-geometry)

Обчислює очікуваний рівень Z для наступного кроку з (CurrX, CurrY) у напрямку (DestX, DestY) у світі WorldNum, починаючи з CurrZ.

<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](UO-Topic-movement#uo-getwalkmounttimer)

[Рух](UO-Topic-movement)

Повертає поточну затримку ходьби (у мілісекундах), що використовується, коли персонаж верхи і йде кроком.

<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](UO-Topic-movement#uo-getwalkunmounttimer)

[Рух](UO-Topic-movement)

Повертає поточну затримку ходьби (у мілісекундах), що використовується, коли персонаж іде пішки.

<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](UO-Topic-movement#uo-laststepquseddoor)

[Рух](UO-Topic-movement)

When `moveOpenDoor` is enabled, `StepQ` now probes the actual ClassicUO door in the step direction and updates this state automatically before queuing the step. If no represented door is found, the normal OpenDoor fallback is still attempted but the automatic recognized-door flag remains `0`.

<a id="api-uo-massmove"></a>
### [UO.MassMove](UO-Topic-items#uo-massmove)

[Предмети](UO-Topic-items)

Дозволяє продублювати переміщення одного еталонного предмета з багатьма тим самим типом.

<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](UO-Topic-shops-vendors#uo-masspricemove)

[Магазини та продавці](UO-Topic-shops-vendors)

Для шардів у яких ціна предмета задається в момент коли предмет лягає у сумку вендору (наприклад AoP, Wolfpack), можна використовувати команду MassPriceMove для завдання ціни великій кількості однакових предметів.

<a id="api-uo-move"></a>
### [UO.Move](UO-Topic-movement#uo-move)

[Рух](UO-Topic-movement)

Повертає поточний стан руху через IsMoving: 1 - персонаж рухається, 0 - не рухається. Не приймає координати та не запускає пошук маршруту. При ненульовому результаті оновлює TicksAnim. Для переміщення до точки використовуйте MoveXY, NewMoveXY або MoveXYZ.

<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Рух](UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. The Pathfinder applies it separately from moveThroughCorner when both orthogonal side cells of a diagonal are blocked.

<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](UO-Topic-boats#uo-moveboat)

[Човни](UO-Topic-boats)

Керує човном, яким править персонаж, через пакетне HS-управління (той самий механізм, що й керування мишею в офіційному клієнті; пакет 0xBF, субкоманда 0x33).

<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Рух](UO-Topic-movement)

The getter returns the current bool state; the setter normalizes to 0/1. When true, the wrapper and Pathfinder abort on disconnect. When false, out-of-game processing pauses without clearing the route, allowing later continuation after reconnection if the surrounding caller remains active.

<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Рух](UO-Topic-movement)

The getter returns the configured non-negative weight; the setter clamps negative input to 0. MoveTo applies max(1,value). Optimized=true uses that weight in the A* remaining-distance cost; Optimized=false forces an effective value of 1 for that request.

<a id="api-uo-moveitem"></a>
### [UO.MoveItem](UO-Topic-items-Part-2#uo-moveitem)

[Предмети](UO-Topic-items)

Переміщує предмет у зазначений контейнер чи землю.

<a id="api-uo-moveitems"></a>
### [UO.MoveItems](UO-Topic-items-Part-2#uo-moveitems)

[Предмети](UO-Topic-items)

Переміщує всі предмети із зазначеним типом та кольором із контейнера-джерела в контейнер-одержувач.

<a id="api-uo-moveoff"></a>
### [UO.MoveOff](UO-Topic-movement#uo-moveoff)

[Рух](UO-Topic-movement)

Забороняє подальше переміщення через менеджер скриптів. CancelMove викликає той самий шлях, що MoveOff. Для наступних команд переміщення роздільну здатність можна відновити MoveOn().

<a id="api-uo-moveon"></a>
### [UO.MoveOn](UO-Topic-movement#uo-moveon)

[Рух](UO-Topic-movement)

Дозволяє переміщення через клієнтський менеджер скриптів. Чи не ставить маршрут і не відправляє персонажа в точку.

<a id="api-uo-moverstop"></a>
### [UO.MoverStop](UO-Topic-movement#uo-moverstop)

[Рух](UO-Topic-movement)

Зупиняє поточний пошук клієнта шляхи/рух через StopMoving. Не ставить нову мету.

<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](UO-Topic-movement-Part-2#uo-moveturncost)

[Рух](UO-Topic-movement)

The getter returns the stored non-negative cost; the setter clamps negative input to 0. Scripted A* adds this cost whenever a candidate route changes direction after the first step, preferring straighter routes as the value grows.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](UO-Topic-movement#uo-movexy)

[Рух](UO-Topic-movement)

Переміщає персонажа до Xdst, Ydst з поточною висотою та допуском Accuracy. Повертає 1 тільки при досягненні кінцевого допуску, інакше 0. Optimized включає перевірку чотирьох наступних клітин маршруту; без нього перевіряється найближча. Використовується заздалегідь розрахований A* з переплануванням у разі зміни перешкод. Accuracy обмежується 0–20 клітинами, Running перетворюється на логічне значення. Це окремий механізм від повзунків ручного обходу мишею.

<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](UO-Topic-movement#uo-movexyz)

[Рух](UO-Topic-movement)

Переміщає до тривимірної точки x, y, z. accuracyXY - допуск по горизонталі (0 - 20), accuracyZ - по висоті (0 - 255), running - режим бігу. Повертає 1 тільки при досягненні обох допусків. У розширених формах timeout задається в мс, maxSteps обмежує кількість кроків; 0 означає відсутність додаткового обмеження. Опущені avoidMobiles/openDoors успадковуються з runtime.

<a id="api-uo-pmove"></a>
### [UO.PMove](UO-Topic-movement-Part-2#uo-pmove)

[Рух](UO-Topic-movement)

Застарілий послідовний хід до x,y: вибирає напрямок, робить крок і чекає 75 мс, повторюючи до досягнення точки або 30 секунд. Не використовує повноцінний A*. Трьохаргументна форма приймає z, але поточна реалізація його не використовує. Використовуйте MoveXYZ для обліку висоти та перешкод.

<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](UO-Topic-movement-Part-2#uo-predicteddirection)

[Рух](UO-Topic-movement)

Повертає передбачений напрямок персонажа на основі поточної траєкторії руху.

<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](UO-Topic-character-Part-4#uo-removeearrings)

[Персонаж](UO-Topic-character)

Зняти сережки

<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](UO-Topic-client-ui#uo-removefigure)

[Client UI](UO-Topic-client-ui)

Removes the corresponding client-side overlay from `WorldMapGump` and from C# runtime figure state.

<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](UO-Topic-party#uo-removefromparty)

[Група](UO-Topic-party)

Надсилає запит на виключення вказаного мобайла із групи (паті).

<a id="api-uo-removehat"></a>
### [UO.RemoveHat](UO-Topic-character-Part-4#uo-removehat)

[Персонаж](UO-Topic-character)

Знімає предмет із шару Hat через Unequip. Результат залежить від доступності предмета та серверного дозволу операції.

<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](UO-Topic-character-Part-4#uo-removeneckless)

[Персонаж](UO-Topic-character)

Зняти намисто

<a id="api-uo-removering"></a>
### [UO.RemoveRing](UO-Topic-character-Part-4#uo-removering)

[Персонаж](UO-Topic-character)

Знімає річ з шару Ring через Unequip.

<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[Світ і геометрія](UO-Topic-world-geometry)

Видаляє статичний об'єкт користувача за його ідентифікатором з локальних даних картки.

<a id="api-uo-specmove"></a>
### [UO.Specmove](UO-Topic-combat#uo-specmove)

[Бій](UO-Topic-combat)

Надсилає один крок: direction нормалізується через AND 7, необов'язковий running включає біг. Це не побудова маршруту до координат.

<a id="api-uo-step"></a>
### [UO.Step](UO-Topic-movement-Part-2#uo-step)

[Рух](UO-Topic-movement)

Queues the movement request and waits for the ACK/DENY associated with that exact sequence, returning the runtime movement result code.

<a id="api-uo-stepq"></a>
### [UO.StepQ](UO-Topic-movement-Part-2#uo-stepq)

[Рух](UO-Topic-movement)

Queues one movement request through PlayerMobile.Walker and returns the real walk sequence/request identifier without waiting for acknowledgement.

<a id="api-uo-stopboat"></a>
### [UO.StopBoat](UO-Topic-boats#uo-stopboat)

[Човни](UO-Topic-boats)

Зупиняє човен, яким править персонаж.
