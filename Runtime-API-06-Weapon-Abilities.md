[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# Runtime API — Здібності зброї

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](UO-Topic-combat#uo-getabilityid)

[Бій](UO-Topic-combat)

Дозволяє назву здатності зброї в її числовому ID через каталог здібностей клієнта. Для зворотного перетворення служить GetAbilityName.

<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](UO-Topic-combat#uo-getabilityname)

[Бій](UO-Topic-combat)

Повертає ім'я здатності зброї по ID, починаючи з 1. Невідомий ID повертає порожній рядок.

<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](UO-Topic-combat#uo-getactiveability)

[Бій](UO-Topic-combat)

Повертає ім'я активної бойової здатності персонажа у вигляді рядка.

<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](UO-Topic-combat#uo-getweaponabilities)

[Бій](UO-Topic-combat)

Повертає масив позитивних ID здібностей зброї поточного персонажа. Прапор активної здатності видаляється з ID. Якщо персонажа/здібностей немає, масив порожній.

<a id="api-uo-useability"></a>
### [UO.UseAbility](UO-Topic-combat#uo-useability)

[Бій](UO-Topic-combat)

Активує здатність зброї по її імені або числовому ID. CastAbility є аліасом UseAbility. Повертає 0 при невірному ID/відсутності персонажа; Прийняття запиту не гарантує успішного удару на сервері.

<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](UO-Topic-combat#uo-useprimaryability)

[Бій](UO-Topic-combat)

Активує основну здатність зброї (primary ability) поточної екіпірованої зброї.

<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](UO-Topic-combat#uo-usesecondaryability)

[Бій](UO-Topic-combat)

Активує вторинну здатність зброї (secondary ability) поточної екіпірованої зброї.
