[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Runtime API — Час та очікування

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](API-UO-AddRecall)

[Магія](UO-Topic-magic)

Команда служить додавання заряду рекола в стандартний рунбук Object.

<a id="api-uo-callsub"></a>
### [UO.CallSub](API-UO-CallSub)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Передає ім'я процедури менеджеру скриптів для запуску. Процедура має бути доступна клієнту; існування можна перевірити SubExists. Не приймає тіло програми замість імені.

<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](API-UO-ConnectedTime)

[Клієнт і підключення](UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-date"></a>
### [UO.Date](API-UO-Date)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Повертає число виду ?YYMMDD?, де ?DD? - день, ?MM? - місяць, ?YY? - рік (найближчі кілька років тільки одна цифра з двох)

<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](API-UO-DisconnectedTime)

[Клієнт і підключення](UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-exec"></a>
### [UO.Exec](API-UO-Exec)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

У завантаженому файлі скрипта запускає виконання функцію name.

<a id="api-uo-getping"></a>
### [UO.GetPing](API-UO-GetPing)

[Клієнт і підключення](UO-Topic-client-connection)

Без аргументу повертає збережений ServerPing із статистики з'єднання. Форма з timeout ініціює перевірку ping через клієнтське з'єднання та чекає відповіді до вказаного терміну в мілісекундах. Не переплутайте окрему функцію ICMP Ping довільного вузла.

<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](API-UO-GetRunMountTimer)

[Рух](UO-Topic-movement)

Повертає затримку (у мілісекундах) між кроками при бігу верхи (на коні і т.д.).

<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](API-UO-GetRunUnMountTimer)

[Рух](UO-Topic-movement)

Повертає затримку (у мілісекундах) між кроками при бігу пішки (без маунта), що використовується функціями Move* та Step*.

<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](API-UO-GetScriptName)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](API-UO-GetScriptsCount)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](API-UO-GetScriptsList)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](API-UO-GetScriptState)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-hide"></a>
### [UO.Hide](API-UO-Hide)

[Client UI](UO-Topic-client-ui)

Без аргументу включає приціл для локального приховування предмета чи персонажа. Hide(serial) приховує зазначений завантажений об'єкт за клієнта. Себе приховати не можна. Серверний об'єкт не видаляється, навичка Hiding не застосовується; серверні оновлення можуть знову зробити об'єкт видимим.

<a id="api-uo-linetime"></a>
### [UO.LineTime](API-UO-LineTime)

[Journal](UO-Topic-journal)

Повертає тимчасову мітку знайденого рядка журналу через JournalTimestamp; якщо знайденого рядка немає - 0. Це не тривалість очікування. Одиниці відповідають тимчасовим міткам журналу цього runtime.

<a id="api-uo-openide"></a>
### [UO.OpenIDE](API-UO-OpenIDE)

[Client UI](UO-Topic-client-ui)

Відкриває редактор C#. Без аргументу відкриває просте вікно редактора; з шляхом - вказаний файл. Відносний шлях дозволяється від каталогу Autoload, абсолютний використовується безпосередньо.

<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](API-UO-PauseResumeScript)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](API-UO-SetRunMountTimer)

[Рух](UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](API-UO-SetRunUnmountTimer)

[Рух](UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](API-UO-SetScriptName)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-startscript"></a>
### [UO.StartScript](API-UO-StartScript)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](API-UO-StopAllScripts)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopscript"></a>
### [UO.StopScript](API-UO-StopScript)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-subexists"></a>
### [UO.SubExists](API-UO-SubExists)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Повертає 1, якщо менеджер C# знаходить процедуру із заданим ім'ям, інакше 0. Наявність процедури не означає, що вона вже виконується.

<a id="api-uo-terminate"></a>
### [UO.Terminate](API-UO-Terminate)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Зупиняє знайдену менеджером C# процедуру на ім'я. Якщо її немає, нічого не робить. Команда не завершує Windows та не закриває весь клієнт.

<a id="api-uo-time"></a>
### [UO.Time](API-UO-Time)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Повертає число виду "HHMMSS", де "SS" - секунда, "MM" - хвилина, "YY" - годину.

<a id="api-uo-timer"></a>
### [UO.Timer](API-UO-Timer)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Повертає час із запуску runtime у десятих частках секунди як int. Різниця 10 відповідає приблизно одній секунді. Відрізняється від Timer() без UO., який повертає секунди як double. Значення обмежується діапазоном int за дуже довгої роботи.

<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](API-UO-UpdateFigure)

[Client UI](UO-Topic-client-ui)

Replaces the stored geometry/style/text for an existing figure and the next World Map render uses the updated values.

<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Зупиняє виконання скрипту на вказаний час.

<a id="api-uo-waiting"></a>
### [UO.Waiting](API-UO-Waiting)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Визначає, чи встановлена ​​пастка прицілу однієї з команд UO.Wait*, наприклад WaitTargetObject, або наприклад Cast 'Flame
