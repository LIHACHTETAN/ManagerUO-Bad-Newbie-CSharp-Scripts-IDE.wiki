[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# Runtime API — Здібності зброї

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](UO-Topic-combat#uo-getabilityid)

[Бій](UO-Topic-combat)

Дозволяє ім'я здатності зброї або числовий рядок у ID каталогу клієнта.


<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](UO-Topic-combat#uo-getabilityname)

[Бій](UO-Topic-combat)

Повертає ім'я здатності зброї за її ID каталогу.


<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](UO-Topic-combat#uo-getactiveability)

[Бій](UO-Topic-combat)

Читає ім'я активованої бойової здатності свого персонажа.


<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](UO-Topic-combat#uo-getweaponabilities)

[Бій](UO-Topic-combat)

Bridge читає Player.Abilities, застосовує ((byte) value & 0x7F), зберігає позитивні ID у вихідному порядку.


<a id="api-uo-useability"></a>
### [UO.UseAbility](UO-Topic-combat#uo-useability)

[Бій](UO-Topic-combat)

Запитує здатність, доступну поточній зброї.


<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](UO-Topic-combat#uo-useprimaryability)

[Бій](UO-Topic-combat)

Викликає основну здатність зброї.


<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](UO-Topic-combat#uo-usesecondaryability)

[Бій](UO-Topic-combat)

Викликає додаткову здатність до зброї.
