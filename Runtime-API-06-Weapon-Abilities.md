# Runtime API — Способности оружия

**Версия 51.0.1 · Символов: 11**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-getabilityid"></a>
### [GetAbilityID](API-GetAbilityID)

Разрешает название способности оружия в её числовой ID через каталог способностей клиента. Для обратного преобразования служит GetAbilityName.

<a id="api-getabilityname"></a>
### [GetAbilityName](API-GetAbilityName)

Возвращает имя способности оружия по ID, начиная с 1. Неизвестный ID возвращает пустую строку.

<a id="api-getactiveability"></a>
### [GetActiveAbility](API-GetActiveAbility)

Возвращает имя текущей активной боевой способности персонажа в виде строки.

<a id="api-getweaponabilities"></a>
### [GetWeaponAbilities](API-GetWeaponAbilities)

Возвращает массив положительных ID способностей оружия текущего персонажа. Флаг активной способности удаляется из ID. Если персонажа/способностей нет, массив пустой.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](API-UO-GetAbilityID)

Разрешает название способности оружия в её числовой ID через каталог способностей клиента. Для обратного преобразования служит GetAbilityName.

<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](API-UO-GetAbilityName)

Возвращает имя способности оружия по ID, начиная с 1. Неизвестный ID возвращает пустую строку.

<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](API-UO-GetActiveAbility)

Возвращает имя текущей активной боевой способности персонажа в виде строки.

<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](API-UO-GetWeaponAbilities)

Возвращает массив положительных ID способностей оружия текущего персонажа. Флаг активной способности удаляется из ID. Если персонажа/способностей нет, массив пустой.

<a id="api-uo-useability"></a>
### [UO.UseAbility](API-UO-UseAbility)

Активирует способность оружия по её имени или числовому ID. CastAbility является алиасом UseAbility. Возвращает 0 при неверном ID/отсутствии персонажа; принятие запроса не гарантирует успешный удар на сервере.

<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](API-UO-UsePrimaryAbility)

Активирует основную способность оружия (primary ability) текущего экипированного оружия.

<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](API-UO-UseSecondaryAbility)

Активирует вторичную способность оружия (secondary ability) текущего экипированного оружия.
