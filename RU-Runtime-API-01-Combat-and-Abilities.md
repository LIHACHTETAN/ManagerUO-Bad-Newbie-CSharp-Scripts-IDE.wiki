[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Runtime API — Бой и способности

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-attack"></a>
### [UO.Attack](RU-UO-Topic-combat#uo-attack)

[Бой](RU-UO-Topic-combat)

Атакует мобайла с указанным ObjID .

<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](RU-UO-Topic-combat#uo-attacknearest)

[Бой](RU-UO-Topic-combat)

Выбирает персонажа по notoriety и дополнительным фильтрам distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly, затем посылает запрос атаки. classMask выбирает пользовательские правила надетой экипировки и их приоритет; правила создаются через UO.SetClassMask. Возвращаемое ненулевое значение — выбранный serial; 0 — подходящей цели нет. Поддерживается 1–9 аргументов.

<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](RU-UO-Topic-combat#uo-iswarmode)

[Бой](RU-UO-Topic-combat)

true, если выбранный персонаж или существо находится в боевом режиме; иначе false.

<a id="api-uo-lastattack"></a>
### [UO.LastAttack](RU-UO-Topic-combat#uo-lastattack)

[Бой](RU-UO-Topic-combat)

Возвращает серийный номер (ID) последнего мобайла, которого атаковал персонаж.

<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](RU-UO-Topic-combat#uo-setwarmode)

[Бой](RU-UO-Topic-combat)

Включает или отключает режим войны (боевую стойку) персонажа.

<a id="api-uo-warmode"></a>
### [UO.WarMode](RU-UO-Topic-combat#uo-warmode)

[Бой](RU-UO-Topic-combat)

Включает 1, выключает 0 или переключает flip боевой режим.

<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](RU-UO-Topic-combat#uo-wartargetid)

[Бой](RU-UO-Topic-combat)

Возвращает serial (ID) текущей боевой цели (мобайла, который сейчас атакуется).
