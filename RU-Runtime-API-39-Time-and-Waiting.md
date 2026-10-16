[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Runtime API — Время и ожидание

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](RU-UO-Topic-magic#uo-addrecall)

[Магия](RU-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-callsub"></a>
### [UO.CallSub](RU-UO-Topic-scripts-runtime#uo-callsub)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Запускает C#-делегат, заранее зарегистрированный в текущем выполнении через RegisterRoutine(name, handler). Вызов возвращает управление до завершения помощника; одну зарегистрированную задачу нельзя накладывать саму на себя.


<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](RU-UO-Topic-client-connection#uo-connectedtime)

[Клиент и подключение](RU-UO-Topic-client-connection)

Возвращает календарную отметку последнего успешного входа персонажа в мир. Помогает понять, изменилось ли подключение за время ожидания или паузы, прежде чем продолжать прежнюю задачу.


<a id="api-uo-date"></a>
### [UO.Date](RU-UO-Topic-scripts-runtime#uo-date)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Читает местную календарную дату компьютера числом YYMMDD. Удобна для названия дневной серии действий или обнаружения смены даты.


<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](RU-UO-Topic-client-connection#uo-disconnectedtime)

[Клиент и подключение](RU-UO-Topic-client-connection)

Возвращает календарную отметку последней потери игрового подключения. Нужна для диагностики обрыва и оценки длительности завершённого подключения, а не для определения числа попыток входа.


<a id="api-uo-exec"></a>
### [UO.Exec](RU-UO-Topic-scripts-runtime#uo-exec)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Выполняет текстовую игровую команду либо запускает зарегистрированный C#-делегат или загруженный C#-файл.


<a id="api-uo-getping"></a>
### [UO.GetPing](RU-UO-Topic-client-connection#uo-getping)

[Клиент и подключение](RU-UO-Topic-client-connection)

Читает задержку ответа игрового сервера. Без аргумента использует последнее измерение; с тайм-аутом запрашивает свежий ответ.


<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](RU-UO-Topic-movement#uo-getrunmounttimer)

[Движение](RU-UO-Topic-movement)

Показывает настроенный интервал одного шага бега верхом в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.


<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](RU-UO-Topic-movement#uo-getrununmounttimer)

[Движение](RU-UO-Topic-movement)

Показывает настроенный интервал одного шага бега пешком в миллисекундах. Полезна для проверки режима, оценки времени и сохранения настройки перед временным замедлением.


<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](RU-UO-Topic-scripts-runtime#uo-getscriptname)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Читает отображаемое имя активного запуска.


<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](RU-UO-Topic-scripts-runtime#uo-getscriptscount)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Считает активные запуски в этом клиенте.


<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](RU-UO-Topic-scripts-runtime#uo-getscriptslist)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Возвращает текущие числовые индексы скриптов.


<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](RU-UO-Topic-scripts-runtime#uo-getscriptstate)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Читает состояние выполнения по индексу.


<a id="api-uo-hide"></a>
### [UO.Hide](RU-UO-Topic-client-ui#uo-hide)

[Client UI](RU-UO-Topic-client-ui)

Без аргумента включает прицел для локального скрытия предмета или персонажа. Hide(serial) скрывает указанный загруженный объект на стороне клиента. Себя скрыть нельзя. Серверный объект не удаляется, навык Hiding не применяется; серверные обновления могут вновь сделать объект видимым.

<a id="api-uo-linetime"></a>
### [UO.LineTime](RU-UO-Topic-journal#uo-linetime)

[Journal](RU-UO-Topic-journal)

Возвращает календарную метку времени выбранной записи журнала.


<a id="api-uo-openide"></a>
### [UO.OpenIDE](RU-UO-Topic-client-ui#uo-openide)

[Client UI](RU-UO-Topic-client-ui)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](RU-UO-Topic-scripts-runtime#uo-pauseresumescript)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Переключает ручную паузу одного активного запуска. Используйте для временной остановки добычи или другой процедуры без потери её текущего выполнения.


<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[Движение](RU-UO-Topic-movement)

Задаёт интервал шага бега верхом. Используйте для намеренного замедления или возврата к стандартной скорости. Ускорить движение сверх стандартного темпа этой командой нельзя.


<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[Движение](RU-UO-Topic-movement)

Задаёт интервал шага бега пешком. Используйте для намеренного замедления или возврата к стандартной скорости. Ускорить движение сверх стандартного темпа этой командой нельзя.


<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](RU-UO-Topic-scripts-runtime#uo-setscriptname)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Меняет отображаемое имя одного активного запуска. Помогает различать выполняющиеся задачи в списке и через GetScriptName.


<a id="api-uo-startscript"></a>
### [UO.StartScript](RU-UO-Topic-scripts-runtime#uo-startscript)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](RU-UO-Topic-scripts-runtime#uo-stopallscripts)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopscript"></a>
### [UO.StopScript](RU-UO-Topic-scripts-runtime#uo-stopscript)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Запрашивает отмену одного активного запуска, в том числе стоящего на паузе. Используйте, когда работу этого запуска нужно закончить, а не продолжить позже.


<a id="api-uo-subexists"></a>
### [UO.SubExists](RU-UO-Topic-scripts-runtime#uo-subexists)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Проверяет, зарегистрирован ли C#-делегат с указанным именем в текущем выполнении. Это реестр callback-функций данной сессии, без автоматического поиска произвольных методов через reflection; явно загруженные файловые входы также доступны по ключу.


<a id="api-uo-terminate"></a>
### [UO.Terminate](RU-UO-Topic-scripts-runtime#uo-terminate)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-time"></a>
### [UO.Time](RU-UO-Topic-scripts-runtime#uo-time)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Читает местное время суток компьютера числом HHMMSS. Удобна для выбора разрешённого времени работы, не для измерения длительности.


<a id="api-uo-timer"></a>
### [UO.Timer](RU-UO-Topic-scripts-runtime#uo-timer)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Читает время работы текущего runtime в десятых долях секунды. Подходит для собственных задержек и отметок действий.


<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](RU-UO-Topic-client-ui#uo-updatefigure)

[Client UI](RU-UO-Topic-client-ui)

Заменяет описание существующей локальной фигуры карты.


<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Приостанавливает выполнение скрипта на указанное время.

<a id="api-uo-waiting"></a>
### [UO.Waiting](RU-UO-Topic-scripts-runtime#uo-waiting)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Проверяет, остались ли подготовленные ответы в очереди target.
