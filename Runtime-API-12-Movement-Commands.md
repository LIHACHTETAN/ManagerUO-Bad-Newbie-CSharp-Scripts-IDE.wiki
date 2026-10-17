[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Runtime API — Команди руху

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addstep"></a>
### [UO.AddStep](UO-Topic-movement#uo-addstep)

[Рух](UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](UO-Topic-movement#uo-cancelmove)

[Рух](UO-Topic-movement)

Відключає дозвіл подальшого руху скриптом через MoveOff.


<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](UO-Topic-movement#uo-fixwalk)

[Рух](UO-Topic-movement)

Друкує повідомлення, що застарілий патч нативного клієнта FixWalk не потрібний ClassicUO.


<a id="api-uo-getdirection"></a>
### [UO.GetDirection](UO-Topic-movement#uo-getdirection)

[Рух](UO-Topic-movement)

Читає напрямок персонажа з моделі клієнта.


<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](UO-Topic-world-geometry#uo-getnextstepz)

[Світ і геометрія](UO-Topic-world-geometry)

Обчислює передбачувану висоту наступного кроку у вказаному напрямку.


<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](UO-Topic-movement#uo-getwalkmounttimer)

[Рух](UO-Topic-movement)

Показує налаштований інтервал одного кроку ходьби верхи в мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.


<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](UO-Topic-movement#uo-getwalkunmounttimer)

[Рух](UO-Topic-movement)

Показує налаштований інтервал одного кроку ходьби пішки у мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.


<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](UO-Topic-movement#uo-laststepquseddoor)

[Рух](UO-Topic-movement)

Читає або вручну змінює позначку спроби відкриття дверей останньою командою StepQ.


<a id="api-uo-massmove"></a>
### [UO.MassMove](UO-Topic-items#uo-massmove)

[Предмети](UO-Topic-items)

Включає одноразове масове перенесення предметів обраного типу. Після Activate MassMove перетягніть один потрібний предмет мишею: з нього визначається вихідний контейнер. Інші предмети цього з того самого джерела слідують автоматично. Третій параметр - TYPE/Graphic, не ID предмета. Усі форми включають очікування першого ручного перенесення; явне призначення ставить, куди він піде.


<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](UO-Topic-shops-vendors#uo-masspricemove)

[Магазини та продавці](UO-Topic-shops-vendors)

Включає масове перенесення предметів одного TYPE з автоматичним призначенням ціни в інвентарі свого вендора. Джерело визначається першим ручним перенесенням. Кожен стек переноситься повністю і вважається одним item; після його запиту ціни клієнт відповідає і лише потім продовжує чергу.


<a id="api-uo-move"></a>
### [UO.Move](UO-Topic-movement#uo-move)

[Рух](UO-Topic-movement)

Читає, чи є автоматичний маршрут, чи ще не завершені кроки персонажа.


<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Рух](UO-Topic-movement)

Роздільна здатність діагоналі при двох заблокованих бічних клітинах.


<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](UO-Topic-boats#uo-moveboat)

[Човни](UO-Topic-boats)

Запитує напрямок та швидкість руху човна.


<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Рух](UO-Topic-movement)

Припинення/відмова при відключеному з'єднанні.


<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Рух](UO-Topic-movement)

Чисельник евристики Pathfinder у відсотках.


<a id="api-uo-moveitem"></a>
### [UO.MoveItem](UO-Topic-items-Part-2#uo-moveitem)

[Предмети](UO-Topic-items)

Переносить один конкретний предмет/стек по serial: захоплення і скидання у контейнер чи землю.


<a id="api-uo-moveitems"></a>
### [UO.MoveItems](UO-Topic-items-Part-2#uo-moveitems)

[Предмети](UO-Topic-items)

Перекладає всі відповідні предмети безпосередньо з одного контейнера в інший або землю. Предмети вибираються за graphic та hue; кожен стос переноситься цілком. Це перенесення речей, а чи не ходьба персонажа і інтерактивне включення MassMove.


<a id="api-uo-moveoff"></a>
### [UO.MoveOff](UO-Topic-movement#uo-moveoff)

[Рух](UO-Topic-movement)

Забороняє сумісні кроки PMove.


<a id="api-uo-moveon"></a>
### [UO.MoveOn](UO-Topic-movement#uo-moveon)

[Рух](UO-Topic-movement)

Дозволяє сумісні клавіші PMove.


<a id="api-uo-moverstop"></a>
### [UO.MoverStop](UO-Topic-movement#uo-moverstop)

[Рух](UO-Topic-movement)

Зупиняє автоматичний маршрут Pathfinder.


<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](UO-Topic-movement-Part-2#uo-moveturncost)

[Рух](UO-Topic-movement)

Додаткова вартість зміни напрямку під час пошуку шляху.


<a id="api-uo-movexy"></a>
### [UO.MoveXY](UO-Topic-movement#uo-movexy)

[Рух](UO-Topic-movement)

Переміщає персонажа до X/Y з п'ятьма обов'язковими параметрами та очікує на результат.


<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](UO-Topic-movement#uo-movexyz)

[Рух](UO-Topic-movement)

Переміщає персонажа до точки світу з окремими допусками по горизонталі та висоті.


<a id="api-uo-pmove"></a>
### [UO.PMove](UO-Topic-movement-Part-2#uo-pmove)

[Рух](UO-Topic-movement)

Сумісна команда руху до X/Y через окремі клавішні кроки з межею 30 секунд.


<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](UO-Topic-movement-Part-2#uo-predicteddirection)

[Рух](UO-Topic-movement)

Читає прогнозовану сторону напряму після вже поставлених у чергу кроків персонажа.


<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](UO-Topic-character-Part-4#uo-removeearrings)

[Персонаж](UO-Topic-character)

Вимагає зняття предмета із шару Ear.


<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](UO-Topic-client-ui#uo-removefigure)

[Client UI](UO-Topic-client-ui)

Видаляє локальну фігуру карти за її ID.


<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](UO-Topic-party#uo-removefromparty)

[Група](UO-Topic-party)

Запитує видалення учасника групи по serial.


<a id="api-uo-removehat"></a>
### [UO.RemoveHat](UO-Topic-character-Part-4#uo-removehat)

[Персонаж](UO-Topic-character)

Запитує зняття предмета із шару Hat.


<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](UO-Topic-character-Part-4#uo-removeneckless)

[Персонаж](UO-Topic-character)

Вимагає зняття предмета з шару Neck.


<a id="api-uo-removering"></a>
### [UO.RemoveRing](UO-Topic-character-Part-4#uo-removering)

[Персонаж](UO-Topic-character)

Запитує зняття предмета із шару Ring.


<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[Світ і геометрія](UO-Topic-world-geometry)

Видаляє користувача static-запис по ID.


<a id="api-uo-specmove"></a>
### [UO.Specmove](UO-Topic-combat#uo-specmove)

[Бій](UO-Topic-combat)

Передає один крок кроку безпосередньо bridge.


<a id="api-uo-step"></a>
### [UO.Step](UO-Topic-movement-Part-2#uo-step)

[Рух](UO-Topic-movement)

Запитує одиночний крок/поворот і, якщо був відправлений крок, чекає на підтвердження сервера.


<a id="api-uo-stepq"></a>
### [UO.StepQ](UO-Topic-movement-Part-2#uo-stepq)

[Рух](UO-Topic-movement)

Запитує один крок через чергу; додаткова форма може чекати на звільнення черги та підтвердження.


<a id="api-uo-stopboat"></a>
### [UO.StopBoat](UO-Topic-boats#uo-stopboat)

[Човни](UO-Topic-boats)

Запитує зупинку руху човна.

[UO.LimitMove](API-UO-LimitMove) — Межа дальності руху. Для дальності використовується UO.LimitMove: 2000 за промовчанням, 0 — без межі. Прихованих меж 4096 кроків/вузлів та 10000 вузлів немає. Робота розбита на порції з можливістю Stop. GetPathArray враховує числовий поріг moveThroughNPC і налаштування moveOpenDoor.
