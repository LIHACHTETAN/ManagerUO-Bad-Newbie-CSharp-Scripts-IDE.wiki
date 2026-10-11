[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# Runtime API — Способности оружия

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](RU-UO-Topic-combat#uo-getabilityid)

[Бой](RU-UO-Topic-combat)

Разрешает название способности оружия в её числовой ID через каталог способностей клиента. Для обратного преобразования служит GetAbilityName.

<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](RU-UO-Topic-combat#uo-getabilityname)

[Бой](RU-UO-Topic-combat)

Возвращает имя способности оружия по ID, начиная с 1. Неизвестный ID возвращает пустую строку.

<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](RU-UO-Topic-combat#uo-getactiveability)

[Бой](RU-UO-Topic-combat)

Возвращает имя текущей активной боевой способности персонажа в виде строки.

<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](RU-UO-Topic-combat#uo-getweaponabilities)

[Бой](RU-UO-Topic-combat)

Возвращает массив положительных ID способностей оружия текущего персонажа. Флаг активной способности удаляется из ID. Если персонажа/способностей нет, массив пустой.

<a id="api-uo-useability"></a>
### [UO.UseAbility](RU-UO-Topic-combat#uo-useability)

[Бой](RU-UO-Topic-combat)

Активирует способность оружия по её имени или числовому ID. CastAbility является алиасом UseAbility. Возвращает 0 при неверном ID/отсутствии персонажа; принятие запроса не гарантирует успешный удар на сервере.

<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](RU-UO-Topic-combat#uo-useprimaryability)

[Бой](RU-UO-Topic-combat)

Активирует основную способность оружия (primary ability) текущего экипированного оружия.

<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](RU-UO-Topic-combat#uo-usesecondaryability)

[Бой](RU-UO-Topic-combat)

Активирует вторичную способность оружия (secondary ability) текущего экипированного оружия.
