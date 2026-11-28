[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# Runtime API — Способности оружия

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](RU-UO-Topic-combat#uo-getabilityid)

[Бой](RU-UO-Topic-combat)

Разрешает имя способности оружия или числовую строку в ID каталога клиента.


<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](RU-UO-Topic-combat#uo-getabilityname)

[Бой](RU-UO-Topic-combat)

Возвращает имя способности оружия по её ID каталога.


<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](RU-UO-Topic-combat#uo-getactiveability)

[Бой](RU-UO-Topic-combat)

Читает имя активированной боевой способности своего персонажа.


<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](RU-UO-Topic-combat#uo-getweaponabilities)

[Бой](RU-UO-Topic-combat)

Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке.


<a id="api-uo-useability"></a>
### [UO.UseAbility](RU-UO-Topic-combat#uo-useability)

[Бой](RU-UO-Topic-combat)

Запрашивает способность, доступную текущему оружию.


<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](RU-UO-Topic-combat#uo-useprimaryability)

[Бой](RU-UO-Topic-combat)

Вызывает основную способность оружия.


<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](RU-UO-Topic-combat#uo-usesecondaryability)

[Бой](RU-UO-Topic-combat)

Вызывает дополнительную способность оружия.
