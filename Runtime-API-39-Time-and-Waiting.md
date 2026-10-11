[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Runtime API — Час та очікування

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](UO-Topic-magic#uo-addrecall)

[Магія](UO-Topic-magic)

Команда служить додавання заряду рекола в стандартний рунбук Object.

<a id="api-uo-callsub"></a>
### [UO.CallSub](UO-Topic-scripts-runtime#uo-callsub)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Передає ім'я процедури менеджеру скриптів для запуску. Процедура має бути доступна клієнту; існування можна перевірити SubExists. Не приймає тіло програми замість імені.

<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](UO-Topic-client-connection#uo-connectedtime)

[Клієнт і підключення](UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-date"></a>
### [UO.Date](UO-Topic-scripts-runtime#uo-date)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Повертає число виду ?YYMMDD?, де ?DD? - день, ?MM? - місяць, ?YY? - рік (найближчі кілька років тільки одна цифра з двох)

<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](UO-Topic-client-connection#uo-disconnectedtime)

[Клієнт і підключення](UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-exec"></a>
### [UO.Exec](UO-Topic-scripts-runtime#uo-exec)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

У завантаженому файлі скрипта запускає виконання функцію name.

<a id="api-uo-getping"></a>
### [UO.GetPing](UO-Topic-client-connection#uo-getping)

[Клієнт і підключення](UO-Topic-client-connection)

Без аргументу повертає збережений ServerPing із статистики з'єднання. Форма з timeout ініціює перевірку ping через клієнтське з'єднання та чекає відповіді до вказаного терміну в мілісекундах. Не переплутайте окрему функцію ICMP Ping довільного вузла.

<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](UO-Topic-movement#uo-getrunmounttimer)

[Рух](UO-Topic-movement)

Повертає затримку (у мілісекундах) між кроками при бігу верхи (на коні і т.д.).

<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](UO-Topic-movement#uo-getrununmounttimer)

[Рух](UO-Topic-movement)

Повертає затримку (у мілісекундах) між кроками при бігу пішки (без маунта), що використовується функціями Move* та Step*.

<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](UO-Topic-scripts-runtime#uo-getscriptname)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](UO-Topic-scripts-runtime#uo-getscriptscount)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](UO-Topic-scripts-runtime#uo-getscriptslist)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](UO-Topic-scripts-runtime#uo-getscriptstate)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-hide"></a>
### [UO.Hide](UO-Topic-client-ui#uo-hide)

[Client UI](UO-Topic-client-ui)

Без аргументу включає приціл для локального приховування предмета чи персонажа. Hide(serial) приховує зазначений завантажений об'єкт за клієнта. Себе приховати не можна. Серверний об'єкт не видаляється, навичка Hiding не застосовується; серверні оновлення можуть знову зробити об'єкт видимим.

<a id="api-uo-linetime"></a>
### [UO.LineTime](UO-Topic-journal#uo-linetime)

[Journal](UO-Topic-journal)

Повертає тимчасову мітку знайденого рядка журналу через JournalTimestamp; якщо знайденого рядка немає - 0. Це не тривалість очікування. Одиниці відповідають тимчасовим міткам журналу цього runtime.

<a id="api-uo-openide"></a>
### [UO.OpenIDE](UO-Topic-client-ui#uo-openide)

[Client UI](UO-Topic-client-ui)

Відкриває редактор C#. Без аргументу відкриває просте вікно редактора; з шляхом - вказаний файл. Відносний шлях дозволяється від каталогу Autoload, абсолютний використовується безпосередньо.

<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](UO-Topic-scripts-runtime#uo-pauseresumescript)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](UO-Topic-movement-Part-2#uo-setrunmounttimer)

[Рух](UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](UO-Topic-movement-Part-2#uo-setrununmounttimer)

[Рух](UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](UO-Topic-scripts-runtime#uo-setscriptname)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-startscript"></a>
### [UO.StartScript](UO-Topic-scripts-runtime#uo-startscript)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](UO-Topic-scripts-runtime#uo-stopallscripts)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopscript"></a>
### [UO.StopScript](UO-Topic-scripts-runtime#uo-stopscript)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-subexists"></a>
### [UO.SubExists](UO-Topic-scripts-runtime#uo-subexists)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Повертає 1, якщо менеджер C# знаходить процедуру із заданим ім'ям, інакше 0. Наявність процедури не означає, що вона вже виконується.

<a id="api-uo-terminate"></a>
### [UO.Terminate](UO-Topic-scripts-runtime#uo-terminate)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Зупиняє знайдену менеджером C# процедуру на ім'я. Якщо її немає, нічого не робить. Команда не завершує Windows та не закриває весь клієнт.

<a id="api-uo-time"></a>
### [UO.Time](UO-Topic-scripts-runtime#uo-time)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Повертає число виду "HHMMSS", де "SS" - секунда, "MM" - хвилина, "YY" - годину.

<a id="api-uo-timer"></a>
### [UO.Timer](UO-Topic-scripts-runtime#uo-timer)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Повертає час із запуску runtime у десятих частках секунди як int. Різниця 10 відповідає приблизно одній секунді. Відрізняється від Timer() без UO., який повертає секунди як double. Значення обмежується діапазоном int за дуже довгої роботи.

<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](UO-Topic-client-ui#uo-updatefigure)

[Client UI](UO-Topic-client-ui)

Replaces the stored geometry/style/text for an existing figure and the next World Map render uses the updated values.

<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Зупиняє виконання скрипту на вказаний час.

<a id="api-uo-waiting"></a>
### [UO.Waiting](UO-Topic-scripts-runtime#uo-waiting)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Визначає, чи встановлена ​​пастка прицілу однієї з команд UO.Wait*, наприклад WaitTargetObject, або наприклад Cast 'Flame
