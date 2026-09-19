# Runtime API — Способности оружия

**Символов: 7**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](API-UO-GetAbilityID)

[Combat](UO-Topic-combat)

Разрешает название способности оружия в её числовой ID через каталог способностей клиента. Для обратного преобразования служит GetAbilityName.

<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](API-UO-GetAbilityName)

[Combat](UO-Topic-combat)

Возвращает имя способности оружия по ID, начиная с 1. Неизвестный ID возвращает пустую строку.

<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](API-UO-GetActiveAbility)

[Combat](UO-Topic-combat)

Возвращает имя текущей активной боевой способности персонажа в виде строки.

<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](API-UO-GetWeaponAbilities)

[Combat](UO-Topic-combat)

Возвращает массив положительных ID способностей оружия текущего персонажа. Флаг активной способности удаляется из ID. Если персонажа/способностей нет, массив пустой.

<a id="api-uo-useability"></a>
### [UO.UseAbility](API-UO-UseAbility)

[Combat](UO-Topic-combat)

Активирует способность оружия по её имени или числовому ID. CastAbility является алиасом UseAbility. Возвращает 0 при неверном ID/отсутствии персонажа; принятие запроса не гарантирует успешный удар на сервере.

<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](API-UO-UsePrimaryAbility)

[Combat](UO-Topic-combat)

Активирует основную способность оружия (primary ability) текущего экипированного оружия.

<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](API-UO-UseSecondaryAbility)

[Combat](UO-Topic-combat)

Активирует вторичную способность оружия (secondary ability) текущего экипированного оружия.
