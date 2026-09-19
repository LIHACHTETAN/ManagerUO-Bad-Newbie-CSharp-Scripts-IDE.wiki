# Runtime API — Время и ожидание

**Символов: 31**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](API-UO-AddRecall)

[Magic](UO-Topic-magic)

Команда служит для добавления заряда рекола в стандартный рунбук Object.

<a id="api-uo-callsub"></a>
### [UO.CallSub](API-UO-CallSub)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Передаёт имя процедуры менеджеру скриптов для запуска. Процедура должна быть доступна клиенту; существование можно проверить SubExists. Не принимает тело программы вместо имени.

<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](API-UO-ConnectedTime)

[Client & Connection](UO-Topic-client-connection)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-date"></a>
### [UO.Date](API-UO-Date)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Возвращает число вида YYMMDD, где DD - день, MM - месяц, YY - год (ближайшие несколько лет только одна цифра из двух)

<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](API-UO-DisconnectedTime)

[Client & Connection](UO-Topic-client-connection)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-exec"></a>
### [UO.Exec](API-UO-Exec)

[Scripts & Runtime](UO-Topic-scripts-runtime)

В загруженом файле скрипта запускает на выполнение функцию name.

<a id="api-uo-getping"></a>
### [UO.GetPing](API-UO-GetPing)

[Client & Connection](UO-Topic-client-connection)

Без аргумента возвращает сохранённый ServerPing из статистики соединения. Форма с timeout инициирует проверку ping через клиентское соединение и ждёт ответ до указанного срока в миллисекундах. Не перепутайте с отдельной функцией ICMP Ping произвольного узла.

<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](API-UO-GetRunMountTimer)

[Movement](UO-Topic-movement)

Возвращает задержку (в миллисекундах) между шагами при беге в верхом (на лошади и т.

<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](API-UO-GetRunUnMountTimer)

[Movement](UO-Topic-movement)

Возвращает задержку (в миллисекундах) между шагами при беге пешком (без маунта), используемую функциями Move* и Step*.

<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](API-UO-GetScriptName)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](API-UO-GetScriptsCount)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](API-UO-GetScriptsList)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](API-UO-GetScriptState)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-hide"></a>
### [UO.Hide](API-UO-Hide)

[Client UI](UO-Topic-client-ui)

Без аргумента включает прицел для локального скрытия предмета или персонажа. Hide(serial) скрывает указанный загруженный объект на стороне клиента. Себя скрыть нельзя. Серверный объект не удаляется, навык Hiding не применяется; серверные обновления могут вновь сделать объект видимым.

<a id="api-uo-linetime"></a>
### [UO.LineTime](API-UO-LineTime)

[Journal](UO-Topic-journal)

Возвращает временную метку найденной строки журнала через JournalTimestamp; если найденной строки нет — 0. Это не длительность ожидания. Единицы соответствуют временным меткам журнала этого runtime.

<a id="api-uo-openide"></a>
### [UO.OpenIDE](API-UO-OpenIDE)

[Client UI](UO-Topic-client-ui)

Открывает редактор Basic. Без аргумента открывает обычное окно редактора; с путём — указанный файл. Относительный путь разрешается от каталога Autoload, абсолютный используется напрямую.

<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](API-UO-PauseResumeScript)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-recall"></a>
### [UO.Recall](API-UO-Recall)

[Magic](UO-Topic-magic)

Команда служит для рекола по руне runenumber в стандартном рунбуке.

<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](API-UO-SetRunMountTimer)

[Movement](UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running while mounted**. The value is propagated from Basic runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](API-UO-SetRunUnmountTimer)

[Movement](UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running on foot**. The value is propagated from Basic runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](API-UO-SetScriptName)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-startscript"></a>
### [UO.StartScript](API-UO-StartScript)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](API-UO-StopAllScripts)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopscript"></a>
### [UO.StopScript](API-UO-StopScript)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-subexists"></a>
### [UO.SubExists](API-UO-SubExists)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Возвращает 1, если менеджер Basic находит процедуру с заданным именем, иначе 0. Наличие процедуры не означает, что она уже выполняется.

<a id="api-uo-terminate"></a>
### [UO.Terminate](API-UO-Terminate)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Останавливает найденную менеджером Basic процедуру по имени. Если её нет, ничего не делает. Команда не завершает Windows и не закрывает весь клиент.

<a id="api-uo-time"></a>
### [UO.Time](API-UO-Time)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Возвращает число вида HHMMSS, где SS - секунда, MM - минута, YY - час.

<a id="api-uo-timer"></a>
### [UO.Timer](API-UO-Timer)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Возвращает время с запуска runtime в десятых долях секунды как Integer. Разность 10 соответствует примерно одной секунде. Отличается от Timer() без UO., который возвращает секунды как Decimal. Значение ограничивается диапазоном Integer при очень долгой работе.

<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](API-UO-UpdateFigure)

[Client UI](UO-Topic-client-ui)

Replaces the stored geometry/style/text for an existing figure and the next World Map render uses the updated values.

<a id="api-uo-wait"></a>
### [UO.Wait](API-UO-Wait)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Приостанавливает выполнение скрипта на указанное время.

<a id="api-uo-waiting"></a>
### [UO.Waiting](API-UO-Waiting)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Определяет, установлена ли ловушка прицела одной из команд wait*, например WaitTargetObject, или например Cast 'Flame
