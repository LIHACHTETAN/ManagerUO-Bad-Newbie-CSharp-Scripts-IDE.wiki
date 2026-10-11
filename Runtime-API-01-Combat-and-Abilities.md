[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Runtime API — Бій та здібності

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-attack"></a>
### [UO.Attack](UO-Topic-combat#uo-attack)

[Бій](UO-Topic-combat)

Атакує мобайла із зазначеним ObjID .

<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](UO-Topic-combat#uo-attacknearest)

[Бій](UO-Topic-combat)

Вибирає персонажа за notoriety і додатковими фільтрами distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly, потім посилає запит атаки. classMask вибирає користувальницькі правила одягненого екіпірування та їх пріоритет; правила створюються через UO.SetClassMask. Ненульове значення, що повертається - обраний serial; 0 — потрібної мети немає. Підтримується 1–9 аргументів.

<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](UO-Topic-combat#uo-iswarmode)

[Бій](UO-Topic-combat)

true, якщо обраний персонаж чи істота перебуває у бойовому режимі; інакше false.

<a id="api-uo-lastattack"></a>
### [UO.LastAttack](UO-Topic-combat#uo-lastattack)

[Бій](UO-Topic-combat)

Повертає серійний номер (ID) останнього мобайла, якого атакував персонаж.

<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](UO-Topic-combat#uo-setwarmode)

[Бій](UO-Topic-combat)

Вмикає або вимикає бойовий режим персонажа (бойову стійку).

<a id="api-uo-warmode"></a>
### [UO.WarMode](UO-Topic-combat#uo-warmode)

[Бій](UO-Topic-combat)

Вмикає 1, вимикає 0 або перемикає flip бойовий режим.

<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](UO-Topic-combat#uo-wartargetid)

[Бій](UO-Topic-combat)

Повертає serial (ID) поточної бойової мети (мобайла, який зараз атакується).
