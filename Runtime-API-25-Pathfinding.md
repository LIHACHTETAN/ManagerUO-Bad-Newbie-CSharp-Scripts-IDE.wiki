# Runtime API — Поиск маршрута

**Символов: 7**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](API-UO-GetScriptPath)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Возвращает полный путь к файлу скрипта с индексом ScriptIndex .

<a id="api-uo-newmovexy"></a>
### [UO.NewMoveXY](API-UO-NewMoveXY)

[Movement](UO-Topic-movement)

Использует тот же поиск A*, что MoveXY, и возвращает 1 только при достижении точки с заданным допуском. Необязательный StepCallback — строка с именем процедуры/функции либо 0; вызывается после фактического изменения координат, возврат 0 останавливает движение. Дополнительные параметры: timeout в мс, maxSteps, maxDistance (0 — без дополнительного ограничения), AccuracyZ (по умолчанию 255), avoidMobiles и openDoors (если опущены, действуют настройки runtime), stopOnStuck (по умолчанию 0). Допуск XY ограничивается 0–20, Z — 0–255.

<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](API-UO-SetMulPath)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Сохраняет строку mulPath в состоянии этого runtime. В  это поле не используется для переключения игровых данных: команда не перезагружает MUL и не меняет settings.json. Настройте путь к игре через конфигурацию клиента.

<a id="api-uo-shardpath"></a>
### [UO.ShardPath](API-UO-ShardPath)

[Client & Connection](UO-Topic-client-connection)

Возвращает путь в файловой системе к каталогу данных приложения для шарда.

<a id="api-uo-stealthpath"></a>
### [UO.StealthPath](API-UO-StealthPath)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Совместимое имя для пути установки текущего клиента ClassicUO (bridge.ClientPath). Внешний процесс Stealth для этого не используется.

<a id="api-uo-stealthprofilepath"></a>
### [UO.StealthProfilePath](API-UO-StealthProfilePath)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Совместимое имя для каталога текущего профиля ClassicUO (bridge.CurrentProfilePath). Это не папка чужой установки Stealth.

<a id="api-uo-track"></a>
### [UO.Track](API-UO-Track)

[Skills](UO-Topic-skills)

Включает указующую стрелку трекинга (Quest Arrow) в клиенте в указаные координаты.
