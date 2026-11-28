[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# Runtime API — Бій та здібності

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-attack"></a>
### [UO.Attack](UO-Topic-combat#uo-attack)

[Бій](UO-Topic-combat)

Надсилає запит атаки на конкретний serial. Підходить, коли ціль вже обрана користувачем або знайдена іншою командою; самостійного пошуку по одягу/дистанції тут немає.


<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](UO-Topic-combat#uo-attacknearest)

[Бій](UO-Topic-combat)

Вибирає одну потрібну бойову мету і передає її обробникові атаки. Фільтри обмежують допустимі персонажі; користувальницький classMask задає екіпірування та пріоритет класів, nearest - вибір усередині класу.


<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](UO-Topic-combat#uo-iswarmode)

[Бій](UO-Topic-combat)

Перевіряє бойову стійку mobile.


<a id="api-uo-lastattack"></a>
### [UO.LastAttack](UO-Topic-combat#uo-lastattack)

[Бій](UO-Topic-combat)

Читає serial останньої мети атаки.


<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](UO-Topic-combat#uo-setwarmode)

[Бій](UO-Topic-combat)

Запитує бойовий чи мирний режим персонажа.


<a id="api-uo-warmode"></a>
### [UO.WarMode](UO-Topic-combat#uo-warmode)

[Бій](UO-Topic-combat)

Читає чи запитує бойовий режим персонажа.


<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](UO-Topic-combat#uo-wartargetid)

[Бій](UO-Topic-combat)

Читає serial останньої мети атаки.
