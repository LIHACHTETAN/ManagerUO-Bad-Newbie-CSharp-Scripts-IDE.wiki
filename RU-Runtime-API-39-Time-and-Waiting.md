[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Runtime API — Время и ожидание

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](RU-UO-Topic-magic#uo-addrecall)

[Магия](RU-UO-Topic-magic)

Команда служит для добавления заряда рекола в стандартный рунбук Object.

<a id="api-uo-callsub"></a>
### [UO.CallSub](RU-UO-Topic-scripts-runtime#uo-callsub)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Передаёт имя процедуры менеджеру скриптов для запуска. Процедура должна быть доступна клиенту; существование можно проверить SubExists. Не принимает тело программы вместо имени.

<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](RU-UO-Topic-client-connection#uo-connectedtime)

[Клиент и подключение](RU-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-date"></a>
### [UO.Date](RU-UO-Topic-scripts-runtime#uo-date)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Возвращает число вида YYMMDD, где DD - день, MM - месяц, YY - год (ближайшие несколько лет только одна цифра из двух)

<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](RU-UO-Topic-client-connection#uo-disconnectedtime)

[Клиент и подключение](RU-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-exec"></a>
### [UO.Exec](RU-UO-Topic-scripts-runtime#uo-exec)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

В загруженом файле скрипта запускает на выполнение функцию name.

<a id="api-uo-getping"></a>
### [UO.GetPing](RU-UO-Topic-client-connection#uo-getping)

[Клиент и подключение](RU-UO-Topic-client-connection)

Без аргумента возвращает сохранённый ServerPing из статистики соединения. Форма с timeout инициирует проверку ping через клиентское соединение и ждёт ответ до указанного срока в миллисекундах. Не перепутайте с отдельной функцией ICMP Ping произвольного узла.

<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](RU-UO-Topic-movement#uo-getrunmounttimer)

[Движение](RU-UO-Topic-movement)

Возвращает задержку (в миллисекундах) между шагами при беге в верхом (на лошади и т.

<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](RU-UO-Topic-movement#uo-getrununmounttimer)

[Движение](RU-UO-Topic-movement)

Возвращает задержку (в миллисекундах) между шагами при беге пешком (без маунта), используемую функциями Move* и Step*.

<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](RU-UO-Topic-scripts-runtime#uo-getscriptname)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](RU-UO-Topic-scripts-runtime#uo-getscriptscount)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](RU-UO-Topic-scripts-runtime#uo-getscriptslist)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](RU-UO-Topic-scripts-runtime#uo-getscriptstate)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-hide"></a>
### [UO.Hide](RU-UO-Topic-client-ui#uo-hide)

[Client UI](RU-UO-Topic-client-ui)

Без аргумента включает прицел для локального скрытия предмета или персонажа. Hide(serial) скрывает указанный загруженный объект на стороне клиента. Себя скрыть нельзя. Серверный объект не удаляется, навык Hiding не применяется; серверные обновления могут вновь сделать объект видимым.

<a id="api-uo-linetime"></a>
### [UO.LineTime](RU-UO-Topic-journal#uo-linetime)

[Journal](RU-UO-Topic-journal)

Возвращает временную метку найденной строки журнала через JournalTimestamp; если найденной строки нет — 0. Это не длительность ожидания. Единицы соответствуют временным меткам журнала этого runtime.

<a id="api-uo-openide"></a>
### [UO.OpenIDE](RU-UO-Topic-client-ui#uo-openide)

[Client UI](RU-UO-Topic-client-ui)

Открывает редактор C#. Без аргумента открывает обычное окно редактора; с путём — указанный файл. Относительный путь разрешается от каталога Autoload, абсолютный используется напрямую.

<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](RU-UO-Topic-scripts-runtime#uo-pauseresumescript)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[Движение](RU-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[Движение](RU-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](RU-UO-Topic-scripts-runtime#uo-setscriptname)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-startscript"></a>
### [UO.StartScript](RU-UO-Topic-scripts-runtime#uo-startscript)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](RU-UO-Topic-scripts-runtime#uo-stopallscripts)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopscript"></a>
### [UO.StopScript](RU-UO-Topic-scripts-runtime#uo-stopscript)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-subexists"></a>
### [UO.SubExists](RU-UO-Topic-scripts-runtime#uo-subexists)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Возвращает 1, если менеджер C# находит процедуру с заданным именем, иначе 0. Наличие процедуры не означает, что она уже выполняется.

<a id="api-uo-terminate"></a>
### [UO.Terminate](RU-UO-Topic-scripts-runtime#uo-terminate)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Останавливает найденную менеджером C# процедуру по имени. Если её нет, ничего не делает. Команда не завершает Windows и не закрывает весь клиент.

<a id="api-uo-time"></a>
### [UO.Time](RU-UO-Topic-scripts-runtime#uo-time)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Возвращает число вида HHMMSS, где SS - секунда, MM - минута, YY - час.

<a id="api-uo-timer"></a>
### [UO.Timer](RU-UO-Topic-scripts-runtime#uo-timer)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Возвращает время с запуска runtime в десятых долях секунды как int. Разность 10 соответствует примерно одной секунде. Отличается от Timer() без UO., который возвращает секунды как double. Значение ограничивается диапазоном int при очень долгой работе.

<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](RU-UO-Topic-client-ui#uo-updatefigure)

[Client UI](RU-UO-Topic-client-ui)

Replaces the stored geometry/style/text for an existing figure and the next World Map render uses the updated values.

<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Приостанавливает выполнение скрипта на указанное время.

<a id="api-uo-waiting"></a>
### [UO.Waiting](RU-UO-Topic-scripts-runtime#uo-waiting)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Определяет, установлена ли ловушка прицела одной из команд UO.Wait*, например WaitTargetObject, или например Cast 'Flame
