[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Runtime API — Час та очікування

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](UO-Topic-magic#uo-addrecall)

[Магія](UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-callsub"></a>
### [UO.CallSub](UO-Topic-scripts-runtime#uo-callsub)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Запускає C#-делегат, заздалегідь зареєстрований у поточному виконанні через RegisterRoutine(name, handler). Виклик повертає керування до завершення помічника; одне зареєстроване завдання не можна накладати на себе.


<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](UO-Topic-client-connection#uo-connectedtime)

[Клієнт і підключення](UO-Topic-client-connection)

Повертає календарну позначку останнього успішного входу персонажа у світ. Допомагає зрозуміти, чи змінилося підключення за час очікування або паузи, перш ніж продовжувати колишнє завдання.


<a id="api-uo-date"></a>
### [UO.Date](UO-Topic-scripts-runtime#uo-date)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Читає місцеву календарну дату комп'ютера числом YYMMDD. Зручний для назви денної серії дій або виявлення зміни дати.


<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](UO-Topic-client-connection#uo-disconnectedtime)

[Клієнт і підключення](UO-Topic-client-connection)

Повертає календарну позначку останньої втрати ігрового підключення. Потрібна для діагностики обриву та оцінки тривалості завершеного підключення, а не для визначення кількості спроб входу.


<a id="api-uo-exec"></a>
### [UO.Exec](UO-Topic-scripts-runtime#uo-exec)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Виконує текстову ігрову команду або запускає зареєстрований C#-делегат або завантажений C#-файл.


<a id="api-uo-getping"></a>
### [UO.GetPing](UO-Topic-client-connection#uo-getping)

[Клієнт і підключення](UO-Topic-client-connection)

Читає затримку відповіді сервера. Без аргументу використовує останній вимір; з тайм-аутом запитує свіжу відповідь.


<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](UO-Topic-movement#uo-getrunmounttimer)

[Рух](UO-Topic-movement)

Показує налаштований інтервал одного кроку бігу верхи в мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.


<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](UO-Topic-movement#uo-getrununmounttimer)

[Рух](UO-Topic-movement)

Показує налаштований інтервал одного кроку бігу пішки у мілісекундах. Корисна для перевірки режиму, оцінки часу та збереження налаштувань перед тимчасовим уповільненням.


<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](UO-Topic-scripts-runtime#uo-getscriptname)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Читає відображене ім'я активного запуску.


<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](UO-Topic-scripts-runtime#uo-getscriptscount)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Вважає активні запуски у цьому клієнті.


<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](UO-Topic-scripts-runtime#uo-getscriptslist)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Повертає поточні числові індекси скриптів.


<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](UO-Topic-scripts-runtime#uo-getscriptstate)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Читає стан виконання за індексом.


<a id="api-uo-hide"></a>
### [UO.Hide](UO-Topic-client-ui#uo-hide)

[Client UI](UO-Topic-client-ui)

Без аргументу включає приціл для локального приховування предмета чи персонажа. Hide(serial) приховує зазначений завантажений об'єкт за клієнта. Себе приховати не можна. Серверний об'єкт не видаляється, навичка Hiding не застосовується; серверні оновлення можуть знову зробити об'єкт видимим.

<a id="api-uo-linetime"></a>
### [UO.LineTime](UO-Topic-journal#uo-linetime)

[Journal](UO-Topic-journal)

Повертає календарну позначку часу вибраного запису журналу.


<a id="api-uo-openide"></a>
### [UO.OpenIDE](UO-Topic-client-ui#uo-openide)

[Client UI](UO-Topic-client-ui)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](UO-Topic-scripts-runtime#uo-pauseresumescript)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Перемикає ручну паузу активного запуску. Використовуйте для тимчасової зупинки видобутку чи іншої процедури без втрати поточного виконання.


<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](UO-Topic-movement-Part-2#uo-setrunmounttimer)

[Рух](UO-Topic-movement)

Задає інтервал кроку бігу верхи. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.


<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](UO-Topic-movement-Part-2#uo-setrununmounttimer)

[Рух](UO-Topic-movement)

Задає інтервал кроку бігу пішки. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.


<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](UO-Topic-scripts-runtime#uo-setscriptname)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Змінює ім'я одного активного запуску. Допомагає розрізняти завдання в списку і через GetScriptName.


<a id="api-uo-startscript"></a>
### [UO.StartScript](UO-Topic-scripts-runtime#uo-startscript)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](UO-Topic-scripts-runtime#uo-stopallscripts)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopscript"></a>
### [UO.StopScript](UO-Topic-scripts-runtime#uo-stopscript)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Запитує скасування одного активного запуску, у тому числі на паузі. Використовуйте, коли роботу цього запуску потрібно закінчити, а не продовжити пізніше.


<a id="api-uo-subexists"></a>
### [UO.SubExists](UO-Topic-scripts-runtime#uo-subexists)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Перевіряє, чи зареєстрований C#-делегат із зазначеним ім'ям у поточному виконанні. Це реєстр callback-функцій цієї сесії, без автоматичного пошуку довільних методів через reflection; явно завантажені файлові входи доступні за ключом.


<a id="api-uo-terminate"></a>
### [UO.Terminate](UO-Topic-scripts-runtime#uo-terminate)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-time"></a>
### [UO.Time](UO-Topic-scripts-runtime#uo-time)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Читає місцеву добу комп'ютера числом HHMMSS. Зручна для вибору дозволеного часу, не для вимірювання тривалості.


<a id="api-uo-timer"></a>
### [UO.Timer](UO-Topic-scripts-runtime#uo-timer)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Читає час роботи поточного runtime в десятих частках секунди. Підходить для власних затримок та позначок дій.


<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](UO-Topic-client-ui#uo-updatefigure)

[Client UI](UO-Topic-client-ui)

Замінює опис наявної локальної фігури картки.


<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Зупиняє виконання скрипту на вказаний час.

<a id="api-uo-waiting"></a>
### [UO.Waiting](UO-Topic-scripts-runtime#uo-waiting)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Перевіряє, чи залишилися підготовлені відповіді у черзі target.
