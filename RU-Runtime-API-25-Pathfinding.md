[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Runtime API — Поиск маршрута

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](RU-UO-Topic-scripts-runtime#uo-getscriptpath)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Возвращает полный путь к файлу скрипта с индексом ScriptIndex .

<a id="api-uo-newmovexy"></a>
### [UO.NewMoveXY](RU-UO-Topic-movement-Part-2#uo-newmovexy)

[Движение](RU-UO-Topic-movement)

Использует тот же поиск A*, что MoveXY, и возвращает 1 только при достижении точки с заданным допуском. Необязательный StepCallback — строка с именем процедуры/функции либо 0; вызывается после фактического изменения координат, возврат 0 останавливает движение. Дополнительные параметры: timeout в мс, maxSteps, maxDistance (0 — без дополнительного ограничения), AccuracyZ (по умолчанию 255), avoidMobiles и openDoors (если опущены, действуют настройки runtime), stopOnStuck (по умолчанию 0). Допуск XY ограничивается 0–20, Z — 0–255.

<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](RU-UO-Topic-profiles-configuration#uo-setmulpath)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Сохраняет строку mulPath в состоянии этого runtime. В  это поле не используется для переключения игровых данных: команда не перезагружает MUL и не меняет settings.json. Настройте путь к игре через конфигурацию клиента.

<a id="api-uo-shardpath"></a>
### [UO.ShardPath](RU-UO-Topic-client-connection#uo-shardpath)

[Клиент и подключение](RU-UO-Topic-client-connection)

Возвращает путь в файловой системе к каталогу данных приложения для шарда.

<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](RU-UO-Topic-profiles-configuration#uo-clientpath)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Совместимое имя для пути установки текущего клиента ClassicUO (bridge.ClientPath). Путь читается из текущего клиента.

<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](RU-UO-Topic-profiles-configuration#uo-clientprofilepath)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Совместимое имя для каталога текущего профиля ClassicUO (bridge.CurrentProfilePath). Путь относится к активному профилю ClassicUO.

<a id="api-uo-track"></a>
### [UO.Track](RU-UO-Topic-skills#uo-track)

[Навыки](RU-UO-Topic-skills)

Включает указующую стрелку трекинга (Quest Arrow) в клиенте в указаные координаты.
