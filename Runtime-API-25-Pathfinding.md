[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Runtime API — Пошук маршруту

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](API-UO-GetScriptPath)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Повертає повний шлях до файлу скрипта з індексом ScriptIndex .

<a id="api-uo-newmovexy"></a>
### [UO.NewMoveXY](API-UO-NewMoveXY)

[Рух](UO-Topic-movement)

Використовує той же пошук A*, що MoveXY, та повертає 1 тільки при досягненні точки із заданим допуском. Необов'язковий StepCallback - Рядок з ім'ям процедури/функції або 0; викликається після фактичної зміни координат, повернення 0 зупиняє рух. Додаткові параметри: timeout в мс, maxSteps, maxDistance (0 - без додаткового обмеження), AccuracyZ (за замовчуванням 255), avoidMobiles і openDoors (якщо опущені, діють налаштування runtime), stopOnStuck (за замовчуванням 0). Допуск XY обмежується 0–20, Z — 0–255.

<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](API-UO-SetMulPath)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Зберігає рядок mulPath може цього runtime. Це поле не використовується для перемикання ігрових даних: команда не перезавантажує MUL і не змінює settings.json. Налаштуйте шлях до гри через конфігурацію клієнта.

<a id="api-uo-shardpath"></a>
### [UO.ShardPath](API-UO-ShardPath)

[Клієнт і підключення](UO-Topic-client-connection)

Повертає шлях у файловій системі до каталогу даних програми для шарду.

<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](API-UO-ClientPath)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Сумісне ім'я для встановлення поточного клієнта ClassicUO (bridge.ClientPath). Шлях читається із поточного клієнта.

<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](API-UO-ClientProfilePath)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Сумісне ім'я для каталогу поточного профілю ClassicUO (bridge.CurrentProfilePath). Шлях відноситься до активного профілю ClassicUO.

<a id="api-uo-track"></a>
### [UO.Track](API-UO-Track)

[Навички](UO-Topic-skills)

Включає вказівну стрілку трекінгу (Quest Arrow) у клієнті у зазначені координати.
