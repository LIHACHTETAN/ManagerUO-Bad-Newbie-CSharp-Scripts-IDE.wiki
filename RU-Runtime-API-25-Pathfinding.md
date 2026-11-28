[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Runtime API — Поиск маршрута

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](RU-UO-Topic-movement#uo-movexy)

[Движение](RU-UO-Topic-movement)

Перемещает персонажа к X/Y с пятью обязательными параметрами и ожидает результат. После пяти обязательных аргументов можно передать до восьми дополнительных аргументов в указанном порядке.


<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](RU-UO-Topic-scripts-runtime#uo-getscriptpath)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Читает путь исходного файла активного запуска.


<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](RU-UO-Topic-profiles-configuration#uo-setmulpath)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Сохраняет строку пути mulPath в runtime.


<a id="api-uo-shardpath"></a>
### [UO.ShardPath](RU-UO-Topic-client-connection#uo-shardpath)

[Клиент и подключение](RU-UO-Topic-client-connection)

Читает путь текущего профиля.


<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](RU-UO-Topic-profiles-configuration#uo-clientpath)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Возвращает каталог установки/исполняемых файлов клиента.


<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](RU-UO-Topic-profiles-configuration#uo-clientprofilepath)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Возвращает текущий каталог профиля клиента.


<a id="api-uo-track"></a>
### [UO.Track](RU-UO-Topic-skills#uo-track)

[Навыки](RU-UO-Topic-skills)

Создаёт или убирает локальную стрелку к координатам. Помогает отметить место возвращения. Не запускает навык Tracking, не ищет существ и не перемещает персонажа.

[UO.LimitMove](RU-API-UO-LimitMove) — Предел дальности движения. Дальность задаёт UO.LimitMove: по умолчанию 2000, 0 — без предела. Скрытых границ 4096 шагов/узлов и 10000 узлов нет. Работа разбита на порции с возможностью Stop. GetPathArray учитывает числовой порог moveThroughNPC и настройку moveOpenDoor.
