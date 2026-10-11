[Українська](Runtime-API-09-Client-Control) · [Русский](RU-Runtime-API-09-Client-Control) · [English](EN-Runtime-API-09-Client-Control) · [Deutsch](DE-Runtime-API-09-Client-Control) · [Français](FR-Runtime-API-09-Client-Control) · [Italiano](IT-Runtime-API-09-Client-Control) · [Español](ES-Runtime-API-09-Client-Control) · [繁體中文](ZH-TW-Runtime-API-09-Client-Control) · [日本語](JA-Runtime-API-09-Client-Control) · [한국어](KO-Runtime-API-09-Client-Control)

# Runtime API — Управление клиентом

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-click"></a>
### [UO.Click](RU-API-UO-Click)

[Мышь и клавиатура](RU-UO-Topic-mouse-keyboard)

Делает одинарный щелчок (не путать с применением прицела) на обьект, что обычно вызывает имя обьекта.

<a id="api-uo-clickonobject"></a>
### [UO.ClickOnObject](RU-API-UO-ClickOnObject)

[Предметы](RU-UO-Topic-items)

Отправляет одиночный клик по объекту с указанным ObjID .

<a id="api-uo-clienthide"></a>
### [UO.ClientHide](RU-API-UO-ClientHide)

[Client UI](RU-UO-Topic-client-ui)

Вызывает локальное скрытие указанного serial через клиентский bridge. Возвращает 1 после вызова, поэтому этот результат не доказывает, что объект существовал или был скрыт. Для интерактивного выбора используйте Hide().

<a id="api-uo-hide"></a>
### [UO.Hide](RU-API-UO-Hide)

[Client UI](RU-UO-Topic-client-ui)

Без аргумента включает прицел для локального скрытия предмета или персонажа. Hide(serial) скрывает указанный загруженный объект на стороне клиента. Себя скрыть нельзя. Серверный объект не удаляется, навык Hiding не применяется; серверные обновления могут вновь сделать объект видимым.

<a id="api-uo-lclick"></a>
### [UO.LClick](RU-API-UO-LClick)

[Мышь и клавиатура](RU-UO-Topic-mouse-keyboard)

Перемещает указатель к x,y и эмулирует левый/правый одиночный/двойной щелчок согласно имени команды. Координаты относятся к окну клиента, а не клеткам игрового мира.

<a id="api-uo-ldblclick"></a>
### [UO.LDblClick](RU-API-UO-LDblClick)

[Мышь и клавиатура](RU-UO-Topic-mouse-keyboard)

Перемещает указатель к x,y и эмулирует левый/правый одиночный/двойной щелчок согласно имени команды. Координаты относятся к окну клиента, а не клеткам игрового мира.

<a id="api-uo-rclick"></a>
### [UO.RClick](RU-API-UO-RClick)

[Мышь и клавиатура](RU-UO-Topic-mouse-keyboard)

Перемещает указатель к x,y и эмулирует левый/правый одиночный/двойной щелчок согласно имени команды. Координаты относятся к окну клиента, а не клеткам игрового мира.

<a id="api-uo-rdblclick"></a>
### [UO.RDblClick](RU-API-UO-RDblClick)

[Мышь и клавиатура](RU-UO-Topic-mouse-keyboard)

Перемещает указатель к x,y и эмулирует левый/правый одиночный/двойной щелчок согласно имени команды. Координаты относятся к окну клиента, а не клеткам игрового мира.
