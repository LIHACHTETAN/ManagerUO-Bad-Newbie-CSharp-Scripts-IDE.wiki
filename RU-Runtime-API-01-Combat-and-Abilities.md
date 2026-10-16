[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Runtime API — Бой и способности

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-attack"></a>
### [UO.Attack](RU-UO-Topic-combat#uo-attack)

[Бой](RU-UO-Topic-combat)

Направляет запрос атаки на конкретный serial. Подходит, когда цель уже выбрана пользователем или найдена другой командой; самостоятельного поиска по одежде/дистанции здесь нет.


<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](RU-UO-Topic-combat#uo-attacknearest)

[Бой](RU-UO-Topic-combat)

Выбирает одну подходящую боевую цель и передаёт её обработчику атаки. Фильтры ограничивают допустимых персонажей; пользовательский classMask задаёт экипировку и приоритет классов, nearest — выбор внутри класса.


<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](RU-UO-Topic-combat#uo-iswarmode)

[Бой](RU-UO-Topic-combat)

Проверяет боевую стойку mobile.


<a id="api-uo-lastattack"></a>
### [UO.LastAttack](RU-UO-Topic-combat#uo-lastattack)

[Бой](RU-UO-Topic-combat)

Читает serial последней цели атаки.


<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](RU-UO-Topic-combat#uo-setwarmode)

[Бой](RU-UO-Topic-combat)

Запрашивает боевой или мирный режим персонажа.


<a id="api-uo-warmode"></a>
### [UO.WarMode](RU-UO-Topic-combat#uo-warmode)

[Бой](RU-UO-Topic-combat)

Читает или запрашивает боевой режим персонажа.


<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](RU-UO-Topic-combat#uo-wartargetid)

[Бой](RU-UO-Topic-combat)

Читает serial последней цели атаки.
