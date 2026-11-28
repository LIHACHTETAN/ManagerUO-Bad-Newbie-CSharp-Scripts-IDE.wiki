[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Runtime API — Пошук маршруту

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](UO-Topic-movement#uo-movexy)

[Рух](UO-Topic-movement)

Переміщає персонажа до X/Y з п'ятьма обов'язковими параметрами та очікує на результат. Після п’яти обов’язкових аргументів можна передати до восьми додаткових аргументів у вказаному порядку.


<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](UO-Topic-scripts-runtime#uo-getscriptpath)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Читає шлях вихідного файлу активного запуску.


<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](UO-Topic-profiles-configuration#uo-setmulpath)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Зберігає рядок шляху mulPath у runtime.


<a id="api-uo-shardpath"></a>
### [UO.ShardPath](UO-Topic-client-connection#uo-shardpath)

[Клієнт і підключення](UO-Topic-client-connection)

Читає шлях поточного профілю.


<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](UO-Topic-profiles-configuration#uo-clientpath)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Повертає каталог установки/виконуваних файлів клієнта.


<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](UO-Topic-profiles-configuration#uo-clientprofilepath)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Повертає поточний каталог профілю клієнта.


<a id="api-uo-track"></a>
### [UO.Track](UO-Topic-skills#uo-track)

[Навички](UO-Topic-skills)

Створює або видаляє локальну стрілку до координат. Допомагає відзначити місце повернення. Не запускає досвід Tracking, не шукає істот і не переміщає персонажа.

[UO.LimitMove](API-UO-LimitMove) — Межа дальності руху. Для дальності використовується UO.LimitMove: 2000 за промовчанням, 0 — без межі. Прихованих меж 4096 кроків/вузлів та 10000 вузлів немає. Робота розбита на порції з можливістю Stop. GetPathArray враховує числовий поріг moveThroughNPC і налаштування moveOpenDoor.
