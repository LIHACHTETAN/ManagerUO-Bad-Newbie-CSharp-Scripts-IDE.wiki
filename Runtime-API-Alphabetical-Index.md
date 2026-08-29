# Runtime API — алфавитный указатель

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Yoko Runtime и IDE](Yoko-Injection-Runtime)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Полный Runtime API](Runtime-API-Manual)
- [Сборка и тестирование](Build-from-Source)
- [Устранение неполадок](Troubleshooting)
- [Языки](Languages)

**Age of Power:**
- [Обзор](Age-of-Power)
- [Команды сервера](Age-of-Power-Console-Commands)
- [Квесты](Age-of-Power-Quests)
- [Крафт](Age-of-Power-Crafting)
- [Ресурсы](Age-of-Power-Resources)
- [Каталог предметов](Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

Всего зарегистрированных элементов: **1088**. Ссылки ведут на точную карточку команды в тематическом разделе.

[Оглавление API](Runtime-API-Manual) · [Отчёт аудита](Runtime-API-Audit)

| API-элемент | Тип | Раздел |
| --- | --- | --- |
| [`above`](Runtime-API-08-Named-Parameters#api-above) | `Property` | Именованные параметры |
| [`Abs`](Runtime-API-24-Persistent-State#api-abs) | `Function` | Постоянное состояние |
| [`Alive`](Runtime-API-28-State-Flags#api-alive) | `Function` | Флаги состояния |
| [`all`](Runtime-API-08-Named-Parameters#api-all) | `Property` | Именованные параметры |
| [`Armor`](Runtime-API-38-Character-Stats#api-armor) | `Function` | Характеристики персонажа |
| [`Arms`](Runtime-API-41-Layers-and-Equipment#api-arms) | `Constant` | Слои и экипировка |
| [`ArrayContains`](Runtime-API-42-Yoko-BASIC#api-arraycontains) | `Function` | Yoko BASIC |
| [`ASC`](Runtime-API-24-Persistent-State#api-asc) | `Function` | Постоянное состояние |
| [`Atn`](Runtime-API-24-Persistent-State#api-atn) | `Function` | Постоянное состояние |
| [`backpack`](Runtime-API-08-Named-Parameters#api-backpack) | `Property` | Именованные параметры |
| [`BackpackLayer`](Runtime-API-41-Layers-and-Equipment#api-backpacklayer) | `Constant` | Слои и экипировка |
| [`Bank`](Runtime-API-41-Layers-and-Equipment#api-bank) | `Constant` | Слои и экипировка |
| [`BasicMod`](Runtime-API-42-Yoko-BASIC#api-basicmod) | `Function` | Yoko BASIC |
| [`BasicXor`](Runtime-API-42-Yoko-BASIC#api-basicxor) | `Function` | Yoko BASIC |
| [`Beard`](Runtime-API-41-Layers-and-Equipment#api-beard) | `Constant` | Слои и экипировка |
| [`below`](Runtime-API-08-Named-Parameters#api-below) | `Property` | Именованные параметры |
| [`Bpack`](Runtime-API-41-Layers-and-Equipment#api-bpack) | `Constant` | Слои и экипировка |
| [`Brace`](Runtime-API-41-Layers-and-Equipment#api-brace) | `Constant` | Слои и экипировка |
| [`Bracelet`](Runtime-API-41-Layers-and-Equipment#api-bracelet) | `Constant` | Слои и экипировка |
| [`CBool`](Runtime-API-24-Persistent-State#api-cbool) | `Function` | Постоянное состояние |
| [`CDbl`](Runtime-API-24-Persistent-State#api-cdbl) | `Function` | Постоянное состояние |
| [`CharacterTitle`](Runtime-API-07-Identification#api-charactertitle) | `Function` | Идентификация |
| [`CharName`](Runtime-API-07-Identification#api-charname) | `Function` | Идентификация |
| [`CharTitle`](Runtime-API-07-Identification#api-chartitle) | `Function` | Идентификация |
| [`Chr`](Runtime-API-24-Persistent-State#api-chr) | `Function` | Постоянное состояние |
| [`CInt`](Runtime-API-24-Persistent-State#api-cint) | `Function` | Постоянное состояние |
| [`CLng`](Runtime-API-24-Persistent-State#api-clng) | `Function` | Постоянное состояние |
| [`Cloak`](Runtime-API-41-Layers-and-Equipment#api-cloak) | `Constant` | Слои и экипировка |
| [`ColdResist`](Runtime-API-21-Resistances#api-coldresist) | `Function` | Сопротивления |
| [`Connected`](Runtime-API-08-Named-Parameters#api-connected) | `Function` | Именованные параметры |
| [`contains`](Runtime-API-24-Persistent-State#api-contains) | `Function` | Постоянное состояние |
| [`Cos`](Runtime-API-24-Persistent-State#api-cos) | `Function` | Постоянное состояние |
| [`CSng`](Runtime-API-24-Persistent-State#api-csng) | `Function` | Постоянное состояние |
| [`CStr`](Runtime-API-24-Persistent-State#api-cstr) | `Function` | Постоянное состояние |
| [`Dead`](Runtime-API-28-State-Flags#api-dead) | `Function` | Флаги состояния |
| [`Dex`](Runtime-API-38-Character-Stats#api-dex) | `Function` | Характеристики персонажа |
| [`Dexterity`](Runtime-API-38-Character-Stats#api-dexterity) | `Function` | Характеристики персонажа |
| [`Dir`](Runtime-API-08-Named-Parameters#api-dir) | `Function` | Именованные параметры |
| [`Direction`](Runtime-API-08-Named-Parameters#api-direction) | `Function` | Именованные параметры |
| [`Ear`](Runtime-API-41-Layers-and-Equipment#api-ear) | `Constant` | Слои и экипировка |
| [`Earrings`](Runtime-API-41-Layers-and-Equipment#api-earrings) | `Constant` | Слои и экипировка |
| [`east`](Runtime-API-08-Named-Parameters#api-east) | `Property` | Именованные параметры |
| [`EnergyResist`](Runtime-API-21-Resistances#api-energyresist) | `Function` | Сопротивления |
| [`Exp`](Runtime-API-24-Persistent-State#api-exp) | `Function` | Постоянное состояние |
| [`Face`](Runtime-API-41-Layers-and-Equipment#api-face) | `Constant` | Слои и экипировка |
| [`false`](Runtime-API-16-Boolean-Constants#api-false) | `Constant` | Логические константы |
| [`far`](Runtime-API-08-Named-Parameters#api-far) | `Property` | Именованные параметры |
| [`File`](Runtime-API-36-Files#api-file) | `Function` | Файлы |
| [`finditem`](Runtime-API-08-Named-Parameters#api-finditem) | `Property` | Именованные параметры |
| [`FireResist`](Runtime-API-21-Resistances#api-fireresist) | `Function` | Сопротивления |
| [`Fix`](Runtime-API-24-Persistent-State#api-fix) | `Function` | Постоянное состояние |
| [`Flying`](Runtime-API-24-Persistent-State#api-flying) | `Function` | Постоянное состояние |
| [`Followers`](Runtime-API-08-Named-Parameters#api-followers) | `Function` | Именованные параметры |
| [`FollowersMax`](Runtime-API-08-Named-Parameters#api-followersmax) | `Function` | Именованные параметры |
| [`Frozen`](Runtime-API-24-Persistent-State#api-frozen) | `Function` | Постоянное состояние |
| [`GetAbilityID`](Runtime-API-06-Weapon-Abilities#api-getabilityid) | `Function` | Способности оружия |
| [`GetAbilityName`](Runtime-API-06-Weapon-Abilities#api-getabilityname) | `Function` | Способности оружия |
| [`GetActiveAbility`](Runtime-API-06-Weapon-Abilities#api-getactiveability) | `Function` | Способности оружия |
| [`GetAlive`](Runtime-API-28-State-Flags#api-getalive) | `Function` | Флаги состояния |
| [`GetAltName`](Runtime-API-24-Persistent-State#api-getaltname) | `Function` | Постоянное состояние |
| [`GetArmor`](Runtime-API-38-Character-Stats#api-getarmor) | `Function` | Характеристики персонажа |
| [`GetArrayLength`](Runtime-API-42-Yoko-BASIC#api-getarraylength) | `Function` | Yoko BASIC |
| [`GetARStatus`](Runtime-API-38-Character-Stats#api-getarstatus) | `Function` | Характеристики персонажа |
| [`GetAutoBuyDelay`](Runtime-API-24-Persistent-State#api-getautobuydelay) | `Function` | Постоянное состояние |
| [`GetAutoSellDelay`](Runtime-API-24-Persistent-State#api-getautoselldelay) | `Function` | Постоянное состояние |
| [`GetBuffBarInfo`](Runtime-API-24-Persistent-State#api-getbuffbarinfo) | `Function` | Постоянное состояние |
| [`GetCharsListForShard`](Runtime-API-38-Character-Stats#api-getcharslistforshard) | `Function` | Характеристики персонажа |
| [`GetCliloc`](Runtime-API-24-Persistent-State#api-getcliloc) | `Function` | Постоянное состояние |
| [`GetClilocByID`](Runtime-API-24-Persistent-State#api-getclilocbyid) | `Function` | Постоянное состояние |
| [`GetColdResist`](Runtime-API-21-Resistances#api-getcoldresist) | `Function` | Сопротивления |
| [`GetColor`](Runtime-API-24-Persistent-State#api-getcolor) | `Function` | Постоянное состояние |
| [`GetContent`](Runtime-API-24-Persistent-State#api-getcontent) | `Function` | Постоянное состояние |
| [`GetContextMenu`](Runtime-API-23-Client-Messages#api-getcontextmenu) | `Function` | Сообщения клиента |
| [`GetDead`](Runtime-API-28-State-Flags#api-getdead) | `Function` | Флаги состояния |
| [`GetDex`](Runtime-API-24-Persistent-State#api-getdex) | `Function` | Постоянное состояние |
| [`GetDexterity`](Runtime-API-38-Character-Stats#api-getdexterity) | `Function` | Характеристики персонажа |
| [`GetDir`](Runtime-API-24-Persistent-State#api-getdir) | `Function` | Постоянное состояние |
| [`GetDirection`](Runtime-API-12-Movement-Commands#api-getdirection) | `Function` | Команды движения |
| [`GetDistance`](Runtime-API-03-Distance-and-Direction#api-getdistance) | `Function` | Расстояние и направление |
| [`GetEasyUO`](Runtime-API-24-Persistent-State#api-geteasyuo) | `Function` | Постоянное состояние |
| [`GetEnergyResist`](Runtime-API-21-Resistances#api-getenergyresist) | `Function` | Сопротивления |
| [`GetEquipment`](Runtime-API-20-Equipment-Operations#api-getequipment) | `Function` | Операции экипировки |
| [`GetFindedList`](Runtime-API-27-Item-Search#api-getfindedlist) | `Function` | Поиск предметов |
| [`GetFireResist`](Runtime-API-21-Resistances#api-getfireresist) | `Function` | Сопротивления |
| [`GetFlags`](Runtime-API-24-Persistent-State#api-getflags) | `Function` | Постоянное состояние |
| [`GetFlying`](Runtime-API-24-Persistent-State#api-getflying) | `Function` | Постоянное состояние |
| [`GetFollowers`](Runtime-API-08-Named-Parameters#api-getfollowers) | `Function` | Именованные параметры |
| [`GetFollowersMax`](Runtime-API-08-Named-Parameters#api-getfollowersmax) | `Function` | Именованные параметры |
| [`GetFoundedText`](Runtime-API-23-Client-Messages#api-getfoundedtext) | `Function` | Сообщения клиента |
| [`GetFoundedTextColor`](Runtime-API-23-Client-Messages#api-getfoundedtextcolor) | `Function` | Сообщения клиента |
| [`GetFoundedTextID`](Runtime-API-23-Client-Messages#api-getfoundedtextid) | `Function` | Сообщения клиента |
| [`GetFoundedTextIndex`](Runtime-API-23-Client-Messages#api-getfoundedtextindex) | `Function` | Сообщения клиента |
| [`GetFoundedTextSerial`](Runtime-API-23-Client-Messages#api-getfoundedtextserial) | `Function` | Сообщения клиента |
| [`GetFoundedTextTimer`](Runtime-API-23-Client-Messages#api-getfoundedtexttimer) | `Function` | Сообщения клиента |
| [`GetFoundItems`](Runtime-API-29-Items#api-getfounditems) | `Function` | Предметы |
| [`GetFrozen`](Runtime-API-24-Persistent-State#api-getfrozen) | `Function` | Постоянное состояние |
| [`GetGlobal`](Runtime-API-33-Lists-and-Globals#api-getglobal) | `Function` | Списки и глобальные значения |
| [`GetGold`](Runtime-API-08-Named-Parameters#api-getgold) | `Function` | Именованные параметры |
| [`GetGraphic`](Runtime-API-24-Persistent-State#api-getgraphic) | `Function` | Постоянное состояние |
| [`GetGump`](Runtime-API-04-Gumps-and-Menus#api-getgump) | `Function` | Гампы и меню |
| [`GetGumpButtonsDescription`](Runtime-API-04-Gumps-and-Menus#api-getgumpbuttonsdescription) | `Function` | Гампы и меню |
| [`GetGumpCount`](Runtime-API-04-Gumps-and-Menus#api-getgumpcount) | `Function` | Гампы и меню |
| [`GetGumpFullLines`](Runtime-API-04-Gumps-and-Menus#api-getgumpfulllines) | `Function` | Гампы и меню |
| [`GetGumpID`](Runtime-API-04-Gumps-and-Menus#api-getgumpid) | `Function` | Гампы и меню |
| [`GetGumpInfo`](Runtime-API-04-Gumps-and-Menus#api-getgumpinfo) | `Function` | Гампы и меню |
| [`GetGumpsCount`](Runtime-API-04-Gumps-and-Menus#api-getgumpscount) | `Function` | Гампы и меню |
| [`GetGumpSerial`](Runtime-API-04-Gumps-and-Menus#api-getgumpserial) | `Function` | Гампы и меню |
| [`GetGumpShortLines`](Runtime-API-04-Gumps-and-Menus#api-getgumpshortlines) | `Function` | Гампы и меню |
| [`GetGumpTextLines`](Runtime-API-40-Journal-Reading#api-getgumptextlines) | `Function` | Чтение журнала |
| [`GetHidden`](Runtime-API-28-State-Flags#api-gethidden) | `Function` | Флаги состояния |
| [`GetHP`](Runtime-API-38-Character-Stats#api-gethp) | `Function` | Характеристики персонажа |
| [`GetIgnoreList`](Runtime-API-37-Search-Filters#api-getignorelist) | `Function` | Фильтры поиска |
| [`GetInfo`](Runtime-API-24-Persistent-State#api-getinfo) | `Function` | Постоянное состояние |
| [`GetInt`](Runtime-API-24-Persistent-State#api-getint) | `Function` | Постоянное состояние |
| [`GetIntelligence`](Runtime-API-38-Character-Stats#api-getintelligence) | `Function` | Характеристики персонажа |
| [`GetLandscapeTile`](Runtime-API-34-Tiles-and-Statics#api-getlandscapetile) | `Function` | Тайлы и статика |
| [`GetLandTileAt`](Runtime-API-34-Tiles-and-Statics#api-getlandtileat) | `Function` | Тайлы и статика |
| [`GetLandTileData`](Runtime-API-34-Tiles-and-Statics#api-getlandtiledata) | `Function` | Тайлы и статика |
| [`GetLandTilesArray`](Runtime-API-42-Yoko-BASIC#api-getlandtilesarray) | `Function` | Yoko BASIC |
| [`GetLandTilesArrayEx`](Runtime-API-42-Yoko-BASIC#api-getlandtilesarrayex) | `Function` | Yoko BASIC |
| [`GetLastMenuItems`](Runtime-API-04-Gumps-and-Menus#api-getlastmenuitems) | `Function` | Гампы и меню |
| [`GetLayer`](Runtime-API-20-Equipment-Operations#api-getlayer) | `Function` | Операции экипировки |
| [`GetLayerCount`](Runtime-API-20-Equipment-Operations#api-getlayercount) | `Function` | Операции экипировки |
| [`GetLife`](Runtime-API-38-Character-Stats#api-getlife) | `Function` | Характеристики персонажа |
| [`GetLocked`](Runtime-API-24-Persistent-State#api-getlocked) | `Function` | Постоянное состояние |
| [`GetLuck`](Runtime-API-38-Character-Stats#api-getluck) | `Function` | Характеристики персонажа |
| [`GetMana`](Runtime-API-38-Character-Stats#api-getmana) | `Function` | Характеристики персонажа |
| [`GetMapCell`](Runtime-API-24-Persistent-State#api-getmapcell) | `Function` | Постоянное состояние |
| [`GetMaxHP`](Runtime-API-38-Character-Stats#api-getmaxhp) | `Function` | Характеристики персонажа |
| [`GetMaxLife`](Runtime-API-38-Character-Stats#api-getmaxlife) | `Function` | Характеристики персонажа |
| [`GetMaxMana`](Runtime-API-38-Character-Stats#api-getmaxmana) | `Function` | Характеристики персонажа |
| [`GetMaxStam`](Runtime-API-38-Character-Stats#api-getmaxstam) | `Function` | Характеристики персонажа |
| [`GetMaxStamina`](Runtime-API-38-Character-Stats#api-getmaxstamina) | `Function` | Характеристики персонажа |
| [`GetMaxWeight`](Runtime-API-38-Character-Stats#api-getmaxweight) | `Function` | Характеристики персонажа |
| [`GetMenuItems`](Runtime-API-04-Gumps-and-Menus#api-getmenuitems) | `Function` | Гампы и меню |
| [`GetMenuItemsEx`](Runtime-API-04-Gumps-and-Menus#api-getmenuitemsex) | `Function` | Гампы и меню |
| [`GetMobile`](Runtime-API-24-Persistent-State#api-getmobile) | `Function` | Постоянное состояние |
| [`GetMobiles`](Runtime-API-24-Persistent-State#api-getmobiles) | `Function` | Постоянное состояние |
| [`GetMultiAllParts`](Runtime-API-32-World-and-Client#api-getmultiallparts) | `Function` | Мир и клиент |
| [`GetMultiPartsAtPosition`](Runtime-API-32-World-and-Client#api-getmultipartsatposition) | `Function` | Мир и клиент |
| [`GetMultis`](Runtime-API-32-World-and-Client#api-getmultis) | `Function` | Мир и клиент |
| [`GetName`](Runtime-API-24-Persistent-State#api-getname) | `Function` | Постоянное состояние |
| [`GetNextStepZ`](Runtime-API-12-Movement-Commands#api-getnextstepz) | `Function` | Команды движения |
| [`GetNotoriety`](Runtime-API-31-Notoriety-and-Relations#api-getnotoriety) | `Function` | Репутация и отношения |
| [`GetParalisa`](Runtime-API-24-Persistent-State#api-getparalisa) | `Function` | Постоянное состояние |
| [`GetParalysed`](Runtime-API-24-Persistent-State#api-getparalysed) | `Function` | Постоянное состояние |
| [`GetParalyzed`](Runtime-API-24-Persistent-State#api-getparalyzed) | `Function` | Постоянное состояние |
| [`GetParent`](Runtime-API-24-Persistent-State#api-getparent) | `Function` | Постоянное состояние |
| [`GetPathArray`](Runtime-API-42-Yoko-BASIC#api-getpatharray) | `Function` | Yoko BASIC |
| [`GetPathArray3D`](Runtime-API-42-Yoko-BASIC#api-getpatharray3d) | `Function` | Yoko BASIC |
| [`GetPauseScriptOnDisconnectStatus`](Runtime-API-38-Character-Stats#api-getpausescriptondisconnectstatus) | `Function` | Характеристики персонажа |
| [`GetPetsCurrent`](Runtime-API-08-Named-Parameters#api-getpetscurrent) | `Function` | Именованные параметры |
| [`GetPetsMax`](Runtime-API-08-Named-Parameters#api-getpetsmax) | `Function` | Именованные параметры |
| [`GetPhysicalResist`](Runtime-API-21-Resistances#api-getphysicalresist) | `Function` | Сопротивления |
| [`GetPlayerStatusText`](Runtime-API-20-Equipment-Operations#api-getplayerstatustext) | `Function` | Операции экипировки |
| [`GetPoisoned`](Runtime-API-28-State-Flags#api-getpoisoned) | `Function` | Флаги состояния |
| [`GetPoisonResist`](Runtime-API-21-Resistances#api-getpoisonresist) | `Function` | Сопротивления |
| [`GetPrice`](Runtime-API-24-Persistent-State#api-getprice) | `Function` | Постоянное состояние |
| [`GetProfile`](Runtime-API-36-Files#api-getprofile) | `Function` | Файлы |
| [`GetQuantity`](Runtime-API-24-Persistent-State#api-getquantity) | `Function` | Постоянное состояние |
| [`GetQuestArrow`](Runtime-API-24-Persistent-State#api-getquestarrow) | `Function` | Постоянное состояние |
| [`GetRace`](Runtime-API-07-Identification#api-getrace) | `Function` | Идентификация |
| [`GetResist`](Runtime-API-24-Persistent-State#api-getresist) | `Function` | Постоянное состояние |
| [`GetResistCold`](Runtime-API-21-Resistances#api-getresistcold) | `Function` | Сопротивления |
| [`GetResistEnergy`](Runtime-API-21-Resistances#api-getresistenergy) | `Function` | Сопротивления |
| [`GetResistFire`](Runtime-API-21-Resistances#api-getresistfire) | `Function` | Сопротивления |
| [`GetResistPhysical`](Runtime-API-21-Resistances#api-getresistphysical) | `Function` | Сопротивления |
| [`GetResistPoison`](Runtime-API-21-Resistances#api-getresistpoison) | `Function` | Сопротивления |
| [`GetRun`](Runtime-API-24-Persistent-State#api-getrun) | `Function` | Постоянное состояние |
| [`GetRunMountTimer`](Runtime-API-39-Time-and-Waiting#api-getrunmounttimer) | `Function` | Время и ожидание |
| [`GetRunUnMountTimer`](Runtime-API-39-Time-and-Waiting#api-getrununmounttimer) | `Function` | Время и ожидание |
| [`GetScriptName`](Runtime-API-39-Time-and-Waiting#api-getscriptname) | `Function` | Время и ожидание |
| [`GetScriptPath`](Runtime-API-25-Pathfinding#api-getscriptpath) | `Function` | Поиск маршрута |
| [`GetScriptsCount`](Runtime-API-39-Time-and-Waiting#api-getscriptscount) | `Function` | Время и ожидание |
| [`GetScriptsList`](Runtime-API-39-Time-and-Waiting#api-getscriptslist) | `Function` | Время и ожидание |
| [`GetScriptState`](Runtime-API-39-Time-and-Waiting#api-getscriptstate) | `Function` | Время и ожидание |
| [`GetSerial`](Runtime-API-29-Items#api-getserial) | `Function` | Предметы |
| [`GetSex`](Runtime-API-07-Identification#api-getsex) | `Function` | Идентификация |
| [`GetShopList`](Runtime-API-35-Trade-and-Vendors#api-getshoplist) | `Function` | Торговля и продавцы |
| [`GetSkillCap`](Runtime-API-18-Skills#api-getskillcap) | `Function` | Навыки |
| [`GetSkillCurrentValue`](Runtime-API-18-Skills#api-getskillcurrentvalue) | `Function` | Навыки |
| [`GetSkillLockState`](Runtime-API-18-Skills#api-getskilllockstate) | `Function` | Навыки |
| [`GetSkillValue`](Runtime-API-18-Skills#api-getskillvalue) | `Function` | Навыки |
| [`GetStam`](Runtime-API-38-Character-Stats#api-getstam) | `Function` | Характеристики персонажа |
| [`GetStamina`](Runtime-API-38-Character-Stats#api-getstamina) | `Function` | Характеристики персонажа |
| [`GetStaticArt`](Runtime-API-34-Tiles-and-Statics#api-getstaticart) | `Function` | Тайлы и статика |
| [`GetStaticTileAt`](Runtime-API-34-Tiles-and-Statics#api-getstatictileat) | `Function` | Тайлы и статика |
| [`GetStaticTileData`](Runtime-API-34-Tiles-and-Statics#api-getstatictiledata) | `Function` | Тайлы и статика |
| [`GetStaticTiles`](Runtime-API-34-Tiles-and-Statics#api-getstatictiles) | `Function` | Тайлы и статика |
| [`GetStaticTilesArray`](Runtime-API-42-Yoko-BASIC#api-getstatictilesarray) | `Function` | Yoko BASIC |
| [`GetStaticTilesArrayEx`](Runtime-API-42-Yoko-BASIC#api-getstatictilesarrayex) | `Function` | Yoko BASIC |
| [`GetStatLockState`](Runtime-API-24-Persistent-State#api-getstatlockstate) | `Function` | Постоянное состояние |
| [`GetStatus`](Runtime-API-38-Character-Stats#api-getstatus) | `Command` | Характеристики персонажа |
| [`GetStr`](Runtime-API-24-Persistent-State#api-getstr) | `Function` | Постоянное состояние |
| [`GetStrength`](Runtime-API-38-Character-Stats#api-getstrength) | `Function` | Характеристики персонажа |
| [`GetSurfaceZ`](Runtime-API-24-Persistent-State#api-getsurfacez) | `Function` | Постоянное состояние |
| [`GetTileFlags`](Runtime-API-34-Tiles-and-Statics#api-gettileflags) | `Function` | Тайлы и статика |
| [`GetTileHeight`](Runtime-API-34-Tiles-and-Statics#api-gettileheight) | `Function` | Тайлы и статика |
| [`GetTileLayer`](Runtime-API-20-Equipment-Operations#api-gettilelayer) | `Function` | Операции экипировки |
| [`GetTileName`](Runtime-API-34-Tiles-and-Statics#api-gettilename) | `Function` | Тайлы и статика |
| [`GetTileXYM`](Runtime-API-34-Tiles-and-Statics#api-gettilexym) | `Function` | Тайлы и статика |
| [`GetTitle`](Runtime-API-24-Persistent-State#api-gettitle) | `Function` | Постоянное состояние |
| [`GetTooltip`](Runtime-API-24-Persistent-State#api-gettooltip) | `Function` | Постоянное состояние |
| [`GetTooltipRec`](Runtime-API-24-Persistent-State#api-gettooltiprec) | `Function` | Постоянное состояние |
| [`GetTradeContainer`](Runtime-API-35-Trade-and-Vendors#api-gettradecontainer) | `Function` | Торговля и продавцы |
| [`GetTradeOpponent`](Runtime-API-35-Trade-and-Vendors#api-gettradeopponent) | `Function` | Торговля и продавцы |
| [`GetTradeOpponentName`](Runtime-API-35-Trade-and-Vendors#api-gettradeopponentname) | `Function` | Торговля и продавцы |
| [`GetType`](Runtime-API-29-Items#api-gettype) | `Function` | Предметы |
| [`GetUserCodepage`](Runtime-API-24-Persistent-State#api-getusercodepage) | `Function` | Постоянное состояние |
| [`GetUserStatic`](Runtime-API-34-Tiles-and-Statics#api-getuserstatic) | `Function` | Тайлы и статика |
| [`GetUserStatics`](Runtime-API-34-Tiles-and-Statics#api-getuserstatics) | `Function` | Тайлы и статика |
| [`GetWalkMountTimer`](Runtime-API-12-Movement-Commands#api-getwalkmounttimer) | `Function` | Команды движения |
| [`GetWalkUnmountTimer`](Runtime-API-12-Movement-Commands#api-getwalkunmounttimer) | `Function` | Команды движения |
| [`GetWeaponAbilities`](Runtime-API-06-Weapon-Abilities#api-getweaponabilities) | `Function` | Способности оружия |
| [`GetWeight`](Runtime-API-38-Character-Stats#api-getweight) | `Function` | Характеристики персонажа |
| [`GetWord`](Runtime-API-24-Persistent-State#api-getword) | `Function` | Постоянное состояние |
| [`GetWordCount`](Runtime-API-29-Items#api-getwordcount) | `Function` | Предметы |
| [`GetWorldCell`](Runtime-API-32-World-and-Client#api-getworldcell) | `Function` | Мир и клиент |
| [`GetWorldItems`](Runtime-API-32-World-and-Client#api-getworlditems) | `Function` | Мир и клиент |
| [`GetWorldNum`](Runtime-API-08-Named-Parameters#api-getworldnum) | `Function` | Именованные параметры |
| [`GetWorldTilesArray`](Runtime-API-42-Yoko-BASIC#api-getworldtilesarray) | `Function` | Yoko BASIC |
| [`GetX`](Runtime-API-14-Coordinates#api-getx) | `Function` | Координаты |
| [`GetY`](Runtime-API-14-Coordinates#api-gety) | `Function` | Координаты |
| [`GetYellowBar`](Runtime-API-14-Coordinates#api-getyellowbar) | `Function` | Координаты |
| [`GetZ`](Runtime-API-14-Coordinates#api-getz) | `Function` | Координаты |
| [`Gloves`](Runtime-API-41-Layers-and-Equipment#api-gloves) | `Constant` | Слои и экипировка |
| [`Gold`](Runtime-API-08-Named-Parameters#api-gold) | `Function` | Именованные параметры |
| [`Hair`](Runtime-API-41-Layers-and-Equipment#api-hair) | `Constant` | Слои и экипировка |
| [`Hat`](Runtime-API-41-Layers-and-Equipment#api-hat) | `Constant` | Слои и экипировка |
| [`Helmet`](Runtime-API-41-Layers-and-Equipment#api-helmet) | `Constant` | Слои и экипировка |
| [`Hex`](Runtime-API-24-Persistent-State#api-hex) | `Function` | Постоянное состояние |
| [`Hidden`](Runtime-API-28-State-Flags#api-hidden) | `Function` | Флаги состояния |
| [`HP`](Runtime-API-38-Character-Stats#api-hp) | `Function` | Характеристики персонажа |
| [`human`](Runtime-API-08-Named-Parameters#api-human) | `Property` | Именованные параметры |
| [`InStr`](Runtime-API-24-Persistent-State#api-instr) | `Function` | Постоянное состояние |
| [`InStrRev`](Runtime-API-24-Persistent-State#api-instrrev) | `Function` | Постоянное состояние |
| [`Int`](Runtime-API-24-Persistent-State#api-int) | `Function` | Постоянное состояние |
| [`Intelligence`](Runtime-API-38-Character-Stats#api-intelligence) | `Function` | Характеристики персонажа |
| [`Invalid`](Runtime-API-41-Layers-and-Equipment#api-invalid) | `Constant` | Слои и экипировка |
| [`IsAlive`](Runtime-API-28-State-Flags#api-isalive) | `Function` | Флаги состояния |
| [`IsDead`](Runtime-API-28-State-Flags#api-isdead) | `Function` | Флаги состояния |
| [`IsFlying`](Runtime-API-24-Persistent-State#api-isflying) | `Function` | Постоянное состояние |
| [`IsFrozen`](Runtime-API-24-Persistent-State#api-isfrozen) | `Function` | Постоянное состояние |
| [`IsHidden`](Runtime-API-28-State-Flags#api-ishidden) | `Function` | Флаги состояния |
| [`IsMoving`](Runtime-API-08-Named-Parameters#api-ismoving) | `Function` | Именованные параметры |
| [`IsNumeric`](Runtime-API-24-Persistent-State#api-isnumeric) | `Function` | Постоянное состояние |
| [`IsOnline`](Runtime-API-08-Named-Parameters#api-isonline) | `Function` | Именованные параметры |
| [`IsParalysed`](Runtime-API-24-Persistent-State#api-isparalysed) | `Function` | Постоянное состояние |
| [`IsParalyzed`](Runtime-API-24-Persistent-State#api-isparalyzed) | `Function` | Постоянное состояние |
| [`IsPoisoned`](Runtime-API-28-State-Flags#api-ispoisoned) | `Function` | Флаги состояния |
| [`lastattack`](Runtime-API-01-Combat-and-Abilities#api-lastattack) | `Property` | Бой и способности |
| [`lastcorpse`](Runtime-API-08-Named-Parameters#api-lastcorpse) | `Property` | Именованные параметры |
| [`laststatus`](Runtime-API-08-Named-Parameters#api-laststatus) | `Property` | Именованные параметры |
| [`lasttarget`](Runtime-API-08-Named-Parameters#api-lasttarget) | `Property` | Именованные параметры |
| [`LCase`](Runtime-API-24-Persistent-State#api-lcase) | `Function` | Постоянное состояние |
| [`left`](Runtime-API-24-Persistent-State#api-left) | `Function` | Постоянное состояние |
| [`LeftHand`](Runtime-API-41-Layers-and-Equipment#api-lefthand) | `Constant` | Слои и экипировка |
| [`Legs`](Runtime-API-41-Layers-and-Equipment#api-legs) | `Constant` | Слои и экипировка |
| [`len`](Runtime-API-24-Persistent-State#api-len) | `Function` | Постоянное состояние |
| [`Lhand`](Runtime-API-41-Layers-and-Equipment#api-lhand) | `Constant` | Слои и экипировка |
| [`Life`](Runtime-API-38-Character-Stats#api-life) | `Function` | Характеристики персонажа |
| [`Log`](Runtime-API-24-Persistent-State#api-log) | `Function` | Постоянное состояние |
| [`LTrim`](Runtime-API-24-Persistent-State#api-ltrim) | `Function` | Постоянное состояние |
| [`Luck`](Runtime-API-38-Character-Stats#api-luck) | `Function` | Характеристики персонажа |
| [`Mana`](Runtime-API-38-Character-Stats#api-mana) | `Function` | Характеристики персонажа |
| [`MaxHP`](Runtime-API-38-Character-Stats#api-maxhp) | `Function` | Характеристики персонажа |
| [`MaxLife`](Runtime-API-38-Character-Stats#api-maxlife) | `Function` | Характеристики персонажа |
| [`MaxMana`](Runtime-API-38-Character-Stats#api-maxmana) | `Function` | Характеристики персонажа |
| [`MaxStam`](Runtime-API-38-Character-Stats#api-maxstam) | `Function` | Характеристики персонажа |
| [`MaxStamina`](Runtime-API-38-Character-Stats#api-maxstamina) | `Function` | Характеристики персонажа |
| [`MaxWeight`](Runtime-API-38-Character-Stats#api-maxweight) | `Function` | Характеристики персонажа |
| [`medium`](Runtime-API-08-Named-Parameters#api-medium) | `Property` | Именованные параметры |
| [`message`](Runtime-API-40-Journal-Reading#api-message) | `Command` | Чтение журнала |
| [`messagebox`](Runtime-API-23-Client-Messages#api-messagebox) | `Command` | Сообщения клиента |
| [`mid`](Runtime-API-24-Persistent-State#api-mid) | `Function` | Постоянное состояние |
| [`mob`](Runtime-API-08-Named-Parameters#api-mob) | `Property` | Именованные параметры |
| [`Mount`](Runtime-API-41-Layers-and-Equipment#api-mount) | `Constant` | Слои и экипировка |
| [`Moving`](Runtime-API-08-Named-Parameters#api-moving) | `Function` | Именованные параметры |
| [`Name`](Runtime-API-08-Named-Parameters#api-name) | `Function` | Именованные параметры |
| [`near`](Runtime-API-08-Named-Parameters#api-near) | `Property` | Именованные параметры |
| [`Neck`](Runtime-API-41-Layers-and-Equipment#api-neck) | `Constant` | Слои и экипировка |
| [`Necklace`](Runtime-API-41-Layers-and-Equipment#api-necklace) | `Constant` | Слои и экипировка |
| [`north`](Runtime-API-08-Named-Parameters#api-north) | `Property` | Именованные параметры |
| [`Notoriety`](Runtime-API-31-Notoriety-and-Relations#api-notoriety) | `Function` | Репутация и отношения |
| [`Now`](Runtime-API-24-Persistent-State#api-now) | `Function` | Постоянное состояние |
| [`npc`](Runtime-API-08-Named-Parameters#api-npc) | `Property` | Именованные параметры |
| [`NRstk`](Runtime-API-41-Layers-and-Equipment#api-nrstk) | `Constant` | Слои и экипировка |
| [`OneHanded`](Runtime-API-41-Layers-and-Equipment#api-onehanded) | `Constant` | Слои и экипировка |
| [`Online`](Runtime-API-08-Named-Parameters#api-online) | `Function` | Именованные параметры |
| [`Pants`](Runtime-API-41-Layers-and-Equipment#api-pants) | `Constant` | Слои и экипировка |
| [`Paralysed`](Runtime-API-24-Persistent-State#api-paralysed) | `Function` | Постоянное состояние |
| [`Paralyzed`](Runtime-API-24-Persistent-State#api-paralyzed) | `Function` | Постоянное состояние |
| [`PetsCurrent`](Runtime-API-08-Named-Parameters#api-petscurrent) | `Function` | Именованные параметры |
| [`PetsMax`](Runtime-API-08-Named-Parameters#api-petsmax) | `Function` | Именованные параметры |
| [`PhysicalResist`](Runtime-API-21-Resistances#api-physicalresist) | `Function` | Сопротивления |
| [`Poisoned`](Runtime-API-28-State-Flags#api-poisoned) | `Function` | Флаги состояния |
| [`PoisonResist`](Runtime-API-21-Resistances#api-poisonresist) | `Function` | Сопротивления |
| [`Race`](Runtime-API-07-Identification#api-race) | `Function` | Идентификация |
| [`remain`](Runtime-API-24-Persistent-State#api-remain) | `Function` | Постоянное состояние |
| [`Replace`](Runtime-API-24-Persistent-State#api-replace) | `Function` | Постоянное состояние |
| [`ResistCold`](Runtime-API-21-Resistances#api-resistcold) | `Function` | Сопротивления |
| [`ResistEnergy`](Runtime-API-21-Resistances#api-resistenergy) | `Function` | Сопротивления |
| [`ResistFire`](Runtime-API-21-Resistances#api-resistfire) | `Function` | Сопротивления |
| [`ResistPhysical`](Runtime-API-21-Resistances#api-resistphysical) | `Function` | Сопротивления |
| [`ResistPoison`](Runtime-API-21-Resistances#api-resistpoison) | `Function` | Сопротивления |
| [`RGB`](Runtime-API-24-Persistent-State#api-rgb) | `Function` | Постоянное состояние |
| [`Rhand`](Runtime-API-41-Layers-and-Equipment#api-rhand) | `Constant` | Слои и экипировка |
| [`right`](Runtime-API-24-Persistent-State#api-right) | `Function` | Постоянное состояние |
| [`RightHand`](Runtime-API-41-Layers-and-Equipment#api-righthand) | `Constant` | Слои и экипировка |
| [`Ring`](Runtime-API-41-Layers-and-Equipment#api-ring) | `Constant` | Слои и экипировка |
| [`Rnd`](Runtime-API-24-Persistent-State#api-rnd) | `Function` | Постоянное состояние |
| [`Robe`](Runtime-API-41-Layers-and-Equipment#api-robe) | `Constant` | Слои и экипировка |
| [`Round`](Runtime-API-24-Persistent-State#api-round) | `Function` | Постоянное состояние |
| [`Rstk`](Runtime-API-41-Layers-and-Equipment#api-rstk) | `Constant` | Слои и экипировка |
| [`RTrim`](Runtime-API-24-Persistent-State#api-rtrim) | `Function` | Постоянное состояние |
| [`self`](Runtime-API-08-Named-Parameters#api-self) | `Property` | Именованные параметры |
| [`Sell`](Runtime-API-41-Layers-and-Equipment#api-sell) | `Constant` | Слои и экипировка |
| [`Sex`](Runtime-API-07-Identification#api-sex) | `Function` | Идентификация |
| [`Sgn`](Runtime-API-24-Persistent-State#api-sgn) | `Function` | Постоянное состояние |
| [`Shirt`](Runtime-API-41-Layers-and-Equipment#api-shirt) | `Constant` | Слои и экипировка |
| [`Shoes`](Runtime-API-41-Layers-and-Equipment#api-shoes) | `Constant` | Слои и экипировка |
| [`ShopBuy`](Runtime-API-41-Layers-and-Equipment#api-shopbuy) | `Constant` | Слои и экипировка |
| [`ShopBuyRestock`](Runtime-API-41-Layers-and-Equipment#api-shopbuyrestock) | `Constant` | Слои и экипировка |
| [`ShopSell`](Runtime-API-41-Layers-and-Equipment#api-shopsell) | `Constant` | Слои и экипировка |
| [`Sin`](Runtime-API-24-Persistent-State#api-sin) | `Function` | Постоянное состояние |
| [`Skirt`](Runtime-API-41-Layers-and-Equipment#api-skirt) | `Constant` | Слои и экипировка |
| [`sleep`](Runtime-API-24-Persistent-State#api-sleep) | `Command` | Постоянное состояние |
| [`south`](Runtime-API-08-Named-Parameters#api-south) | `Property` | Именованные параметры |
| [`Space`](Runtime-API-24-Persistent-State#api-space) | `Function` | Постоянное состояние |
| [`Sqr`](Runtime-API-24-Persistent-State#api-sqr) | `Function` | Постоянное состояние |
| [`Stam`](Runtime-API-38-Character-Stats#api-stam) | `Function` | Характеристики персонажа |
| [`Stamina`](Runtime-API-38-Character-Stats#api-stamina) | `Function` | Характеристики персонажа |
| [`str`](Runtime-API-24-Persistent-State#api-str) | `Function` | Постоянное состояние |
| [`StrComp`](Runtime-API-24-Persistent-State#api-strcomp) | `Function` | Постоянное состояние |
| [`Strength`](Runtime-API-38-Character-Stats#api-strength) | `Function` | Характеристики персонажа |
| [`String`](Runtime-API-24-Persistent-State#api-string) | `Function` | Постоянное состояние |
| [`Talisman`](Runtime-API-41-Layers-and-Equipment#api-talisman) | `Constant` | Слои и экипировка |
| [`Tan`](Runtime-API-24-Persistent-State#api-tan) | `Function` | Постоянное состояние |
| [`Timer`](Runtime-API-39-Time-and-Waiting#api-timer) | `Function` | Время и ожидание |
| [`Torso`](Runtime-API-41-Layers-and-Equipment#api-torso) | `Constant` | Слои и экипировка |
| [`Trim`](Runtime-API-24-Persistent-State#api-trim) | `Function` | Постоянное состояние |
| [`true`](Runtime-API-16-Boolean-Constants#api-true) | `Constant` | Логические константы |
| [`Tunic`](Runtime-API-41-Layers-and-Equipment#api-tunic) | `Constant` | Слои и экипировка |
| [`TwoHanded`](Runtime-API-41-Layers-and-Equipment#api-twohanded) | `Constant` | Слои и экипировка |
| [`UCase`](Runtime-API-24-Persistent-State#api-ucase) | `Function` | Постоянное состояние |
| [`UO.ActivateHandle`](Runtime-API-32-World-and-Client#api-uo-activatehandle) | `Command` | Мир и клиент |
| [`UO.AddChatUserIgnore`](Runtime-API-37-Search-Filters#api-uo-addchatuserignore) | `Function` | Фильтры поиска |
| [`UO.AddDir`](Runtime-API-24-Persistent-State#api-uo-adddir) | `Command` | Постоянное состояние |
| [`UO.AddFigure`](Runtime-API-24-Persistent-State#api-uo-addfigure) | `Function` | Постоянное состояние |
| [`UO.AddFindList`](Runtime-API-27-Item-Search#api-uo-addfindlist) | `Command` | Поиск предметов |
| [`UO.AddGate`](Runtime-API-24-Persistent-State#api-uo-addgate) | `Command` | Постоянное состояние |
| [`UO.AddGumpIgnoreByID`](Runtime-API-37-Search-Filters#api-uo-addgumpignorebyid) | `Function` | Фильтры поиска |
| [`UO.AddGumpIgnoreBySerial`](Runtime-API-37-Search-Filters#api-uo-addgumpignorebyserial) | `Function` | Фильтры поиска |
| [`UO.AddIgnoreList`](Runtime-API-37-Search-Filters#api-uo-addignorelist) | `Command` | Фильтры поиска |
| [`UO.AddJournalIgnore`](Runtime-API-37-Search-Filters#api-uo-addjournalignore) | `Function` | Фильтры поиска |
| [`UO.AddObject`](Runtime-API-05-Stored-Objects#api-uo-addobject) | `Command` | Сохранённые объекты |
| [`UO.AddRecall`](Runtime-API-39-Time-and-Waiting#api-uo-addrecall) | `Command` | Время и ожидание |
| [`UO.AddStep`](Runtime-API-12-Movement-Commands#api-uo-addstep) | `Command` | Команды движения |
| [`UO.AddToJournal`](Runtime-API-40-Journal-Reading#api-uo-addtojournal) | `Function` | Чтение журнала |
| [`UO.AddToSystemJournal`](Runtime-API-40-Journal-Reading#api-uo-addtosystemjournal) | `Function` | Чтение журнала |
| [`UO.AddToSystemJournalEx`](Runtime-API-40-Journal-Reading#api-uo-addtosystemjournalex) | `Function` | Чтение журнала |
| [`UO.AddType`](Runtime-API-29-Items#api-uo-addtype) | `Command` | Предметы |
| [`UO.AddUserStatic`](Runtime-API-34-Tiles-and-Statics#api-uo-adduserstatic) | `Function` | Тайлы и статика |
| [`UO.Alarm`](Runtime-API-24-Persistent-State#api-uo-alarm) | `Function` | Постоянное состояние |
| [`UO.Alive`](Runtime-API-28-State-Flags#api-uo-alive) | `Function` | Флаги состояния |
| [`UO.AlwaysRun`](Runtime-API-24-Persistent-State#api-uo-alwaysrun) | `Command` | Постоянное состояние |
| [`UO.ApiNameExists`](Runtime-API-24-Persistent-State#api-uo-apinameexists) | `Function` | Постоянное состояние |
| [`UO.ApiParameterExists`](Runtime-API-24-Persistent-State#api-uo-apiparameterexists) | `Function` | Постоянное состояние |
| [`UO.ApiSignatureExists`](Runtime-API-24-Persistent-State#api-uo-apisignatureexists) | `Function` | Постоянное состояние |
| [`UO.Arm`](Runtime-API-24-Persistent-State#api-uo-arm) | `Command` | Постоянное состояние |
| [`UO.Armor`](Runtime-API-38-Character-Stats#api-uo-armor) | `Function` | Характеристики персонажа |
| [`UO.Attack`](Runtime-API-01-Combat-and-Abilities#api-uo-attack) | `Function` | Бой и способности |
| [`UO.AutoBuy`](Runtime-API-24-Persistent-State#api-uo-autobuy) | `Function` | Постоянное состояние |
| [`UO.AutoBuyEx`](Runtime-API-24-Persistent-State#api-uo-autobuyex) | `Function` | Постоянное состояние |
| [`UO.AutoMenu`](Runtime-API-04-Gumps-and-Menus#api-uo-automenu) | `Command` | Гампы и меню |
| [`UO.AutoSell`](Runtime-API-24-Persistent-State#api-uo-autosell) | `Function` | Постоянное состояние |
| [`UO.Backpack`](Runtime-API-08-Named-Parameters#api-uo-backpack) | `Function` | Именованные параметры |
| [`UO.BandageSelf`](Runtime-API-24-Persistent-State#api-uo-bandageself) | `Command` | Постоянное состояние |
| [`UO.BookClearText`](Runtime-API-23-Client-Messages#api-uo-bookcleartext) | `Function` | Сообщения клиента |
| [`UO.BookGetPageText`](Runtime-API-23-Client-Messages#api-uo-bookgetpagetext) | `Function` | Сообщения клиента |
| [`UO.BookSetHeader`](Runtime-API-24-Persistent-State#api-uo-booksetheader) | `Function` | Постоянное состояние |
| [`UO.BookSetPageText`](Runtime-API-23-Client-Messages#api-uo-booksetpagetext) | `Function` | Сообщения клиента |
| [`UO.BookSetText`](Runtime-API-23-Client-Messages#api-uo-booksettext) | `Function` | Сообщения клиента |
| [`UO.Bow`](Runtime-API-24-Persistent-State#api-uo-bow) | `Function` | Постоянное состояние |
| [`UO.BoxHack`](Runtime-API-24-Persistent-State#api-uo-boxhack) | `Command` | Постоянное состояние |
| [`UO.Buy`](Runtime-API-24-Persistent-State#api-uo-buy) | `Command` | Постоянное состояние |
| [`UO.CalcDir`](Runtime-API-03-Distance-and-Direction#api-uo-calcdir) | `Function` | Расстояние и направление |
| [`UO.CallSub`](Runtime-API-39-Time-and-Waiting#api-uo-callsub) | `Command` | Время и ожидание |
| [`UO.CancelAllMenuHooks`](Runtime-API-04-Gumps-and-Menus#api-uo-cancelallmenuhooks) | `Function` | Гампы и меню |
| [`UO.CancelGump`](Runtime-API-04-Gumps-and-Menus#api-uo-cancelgump) | `Command` | Гампы и меню |
| [`UO.CancelMenu`](Runtime-API-04-Gumps-and-Menus#api-uo-cancelmenu) | `Command` | Гампы и меню |
| [`UO.CancelMove`](Runtime-API-12-Movement-Commands#api-uo-cancelmove) | `Command` | Команды движения |
| [`UO.CancelTarget`](Runtime-API-30-Targeting#api-uo-canceltarget) | `Command` | Прицел и цели |
| [`UO.CancelTrade`](Runtime-API-35-Trade-and-Vendors#api-uo-canceltrade) | `Function` | Торговля и продавцы |
| [`UO.CancelWaitTarget`](Runtime-API-30-Targeting#api-uo-cancelwaittarget) | `Function` | Прицел и цели |
| [`UO.CanChangeName`](Runtime-API-24-Persistent-State#api-uo-canchangename) | `Function` | Постоянное состояние |
| [`UO.Cast`](Runtime-API-11-Casting-Commands#api-uo-cast) | `Function` | Команды каста |
| [`UO.CastAbility`](Runtime-API-11-Casting-Commands#api-uo-castability) | `Function` | Команды каста |
| [`UO.CastToObject`](Runtime-API-11-Casting-Commands#api-uo-casttoobject) | `Function` | Команды каста |
| [`UO.ChangeJournalLength`](Runtime-API-40-Journal-Reading#api-uo-changejournallength) | `Command` | Чтение журнала |
| [`UO.ChangeProfile`](Runtime-API-36-Files#api-uo-changeprofile) | `Function` | Файлы |
| [`UO.CharacterTitle`](Runtime-API-07-Identification#api-uo-charactertitle) | `Function` | Идентификация |
| [`UO.CharName`](Runtime-API-07-Identification#api-uo-charname) | `Function` | Идентификация |
| [`UO.CharPrint`](Runtime-API-38-Character-Stats#api-uo-charprint) | `Command` | Характеристики персонажа |
| [`UO.CharTitle`](Runtime-API-07-Identification#api-uo-chartitle) | `Function` | Идентификация |
| [`UO.CheckLag`](Runtime-API-24-Persistent-State#api-uo-checklag) | `Function` | Постоянное состояние |
| [`UO.CheckLOS`](Runtime-API-24-Persistent-State#api-uo-checklos) | `Function` | Постоянное состояние |
| [`UO.CircleTrans`](Runtime-API-24-Persistent-State#api-uo-circletrans) | `Command` | Постоянное состояние |
| [`UO.ClearBadLocationList`](Runtime-API-33-Lists-and-Globals#api-uo-clearbadlocationlist) | `Function` | Списки и глобальные значения |
| [`UO.ClearBadObjectList`](Runtime-API-33-Lists-and-Globals#api-uo-clearbadobjectlist) | `Function` | Списки и глобальные значения |
| [`UO.ClearChatUserIgnore`](Runtime-API-37-Search-Filters#api-uo-clearchatuserignore) | `Function` | Фильтры поиска |
| [`UO.ClearContextMenu`](Runtime-API-23-Client-Messages#api-uo-clearcontextmenu) | `Function` | Сообщения клиента |
| [`UO.ClearFigures`](Runtime-API-24-Persistent-State#api-uo-clearfigures) | `Function` | Постоянное состояние |
| [`UO.ClearFindList`](Runtime-API-27-Item-Search#api-uo-clearfindlist) | `Command` | Поиск предметов |
| [`UO.ClearGumpsIgnore`](Runtime-API-37-Search-Filters#api-uo-cleargumpsignore) | `Function` | Фильтры поиска |
| [`UO.ClearIgnoreList`](Runtime-API-37-Search-Filters#api-uo-clearignorelist) | `Command` | Фильтры поиска |
| [`UO.ClearInfoWindow`](Runtime-API-24-Persistent-State#api-uo-clearinfowindow) | `Function` | Постоянное состояние |
| [`UO.ClearJournal`](Runtime-API-40-Journal-Reading#api-uo-clearjournal) | `Function` | Чтение журнала |
| [`UO.ClearJournalIgnore`](Runtime-API-37-Search-Filters#api-uo-clearjournalignore) | `Function` | Фильтры поиска |
| [`UO.ClearShopList`](Runtime-API-35-Trade-and-Vendors#api-uo-clearshoplist) | `Function` | Торговля и продавцы |
| [`UO.ClearSystemJournal`](Runtime-API-40-Journal-Reading#api-uo-clearsystemjournal) | `Function` | Чтение журнала |
| [`UO.ClearUserStatics`](Runtime-API-34-Tiles-and-Statics#api-uo-clearuserstatics) | `Function` | Тайлы и статика |
| [`UO.Click`](Runtime-API-09-Client-Control#api-uo-click) | `Command` | Управление клиентом |
| [`UO.ClickOnObject`](Runtime-API-09-Client-Control#api-uo-clickonobject) | `Function` | Управление клиентом |
| [`UO.ClientHide`](Runtime-API-09-Client-Control#api-uo-clienthide) | `Function` | Управление клиентом |
| [`UO.ClientMarkChar`](Runtime-API-38-Character-Stats#api-uo-clientmarkchar) | `Command` | Характеристики персонажа |
| [`UO.ClientPrint`](Runtime-API-40-Journal-Reading#api-uo-clientprint) | `Function` | Чтение журнала |
| [`UO.ClientPrintEx`](Runtime-API-23-Client-Messages#api-uo-clientprintex) | `Function` | Сообщения клиента |
| [`UO.ClientRequestObjectTarget`](Runtime-API-30-Targeting#api-uo-clientrequestobjecttarget) | `Function` | Прицел и цели |
| [`UO.ClientRequestTileTarget`](Runtime-API-30-Targeting#api-uo-clientrequesttiletarget) | `Function` | Прицел и цели |
| [`UO.ClientTargetResponse`](Runtime-API-30-Targeting#api-uo-clienttargetresponse) | `Function` | Прицел и цели |
| [`UO.ClientTargetResponsePresent`](Runtime-API-30-Targeting#api-uo-clienttargetresponsepresent) | `Function` | Прицел и цели |
| [`UO.CloseClientGump`](Runtime-API-04-Gumps-and-Menus#api-uo-closeclientgump) | `Function` | Гампы и меню |
| [`UO.CloseClientUIWindow`](Runtime-API-15-Line-of-Sight#api-uo-closeclientuiwindow) | `Function` | Линия видимости |
| [`UO.CloseHandle`](Runtime-API-15-Line-of-Sight#api-uo-closehandle) | `Command` | Линия видимости |
| [`UO.CloseMenu`](Runtime-API-04-Gumps-and-Menus#api-uo-closemenu) | `Function` | Гампы и меню |
| [`UO.CloseSimpleGump`](Runtime-API-04-Gumps-and-Menus#api-uo-closesimplegump) | `Function` | Гампы и меню |
| [`UO.CloseUO`](Runtime-API-24-Persistent-State#api-uo-closeuo) | `Command` | Постоянное состояние |
| [`UO.ColdResist`](Runtime-API-21-Resistances#api-uo-coldresist) | `Function` | Сопротивления |
| [`UO.ColorPrint`](Runtime-API-40-Journal-Reading#api-uo-colorprint) | `Command` | Чтение журнала |
| [`UO.ConColor`](Runtime-API-24-Persistent-State#api-uo-concolor) | `Command` | Постоянное состояние |
| [`UO.ConfirmTrade`](Runtime-API-35-Trade-and-Vendors#api-uo-confirmtrade) | `Function` | Торговля и продавцы |
| [`UO.Connect`](Runtime-API-24-Persistent-State#api-uo-connect) | `Function` | Постоянное состояние |
| [`UO.Connected`](Runtime-API-08-Named-Parameters#api-uo-connected) | `Function` | Именованные параметры |
| [`UO.ConnectedTime`](Runtime-API-39-Time-and-Waiting#api-uo-connectedtime) | `Function` | Время и ожидание |
| [`UO.ConsoleEntryReply`](Runtime-API-24-Persistent-State#api-uo-consoleentryreply) | `Function` | Постоянное состояние |
| [`UO.ConsoleEntryUnicodeReply`](Runtime-API-24-Persistent-State#api-uo-consoleentryunicodereply) | `Function` | Постоянное состояние |
| [`UO.ConsolePrint`](Runtime-API-40-Journal-Reading#api-uo-consoleprint) | `Command` | Чтение журнала |
| [`UO.ContainerOf`](Runtime-API-13-Containers#api-uo-containerof) | `Function` | Контейнеры |
| [`UO.ContainerOff`](Runtime-API-13-Containers#api-uo-containeroff) | `Command` | Контейнеры |
| [`UO.ConvertIntegerToFlags`](Runtime-API-24-Persistent-State#api-uo-convertintegertoflags) | `Function` | Постоянное состояние |
| [`UO.Count`](Runtime-API-29-Items#api-uo-count) | `Function` | Предметы |
| [`UO.CountEx`](Runtime-API-29-Items#api-uo-countex) | `Function` | Предметы |
| [`UO.CountGround`](Runtime-API-29-Items#api-uo-countground) | `Function` | Предметы |
| [`UO.Date`](Runtime-API-39-Time-and-Waiting#api-uo-date) | `Function` | Время и ожидание |
| [`UO.Dead`](Runtime-API-28-State-Flags#api-uo-dead) | `Function` | Флаги состояния |
| [`UO.DeleteFindList`](Runtime-API-27-Item-Search#api-uo-deletefindlist) | `Command` | Поиск предметов |
| [`UO.DeleteIgnoreList`](Runtime-API-37-Search-Filters#api-uo-deleteignorelist) | `Command` | Фильтры поиска |
| [`UO.DeleteJournal`](Runtime-API-40-Journal-Reading#api-uo-deletejournal) | `Command` | Чтение журнала |
| [`UO.DeleteObject`](Runtime-API-29-Items#api-uo-deleteobject) | `Command` | Предметы |
| [`UO.Dex`](Runtime-API-38-Character-Stats#api-uo-dex) | `Function` | Характеристики персонажа |
| [`UO.Dexterity`](Runtime-API-38-Character-Stats#api-uo-dexterity) | `Function` | Характеристики персонажа |
| [`UO.Dir`](Runtime-API-08-Named-Parameters#api-uo-dir) | `Function` | Именованные параметры |
| [`UO.Direction`](Runtime-API-08-Named-Parameters#api-uo-direction) | `Function` | Именованные параметры |
| [`UO.Disarm`](Runtime-API-24-Persistent-State#api-uo-disarm) | `Function` | Постоянное состояние |
| [`UO.Disconnect`](Runtime-API-24-Persistent-State#api-uo-disconnect) | `Function` | Постоянное состояние |
| [`UO.DisconnectedTime`](Runtime-API-39-Time-and-Waiting#api-uo-disconnectedtime) | `Function` | Время и ожидание |
| [`UO.Dismount`](Runtime-API-24-Persistent-State#api-uo-dismount) | `Command` | Постоянное состояние |
| [`UO.Dist`](Runtime-API-24-Persistent-State#api-uo-dist) | `Function` | Постоянное состояние |
| [`UO.Drag`](Runtime-API-24-Persistent-State#api-uo-drag) | `Command` | Постоянное состояние |
| [`UO.DragItem`](Runtime-API-29-Items#api-uo-dragitem) | `Function` | Предметы |
| [`UO.Dress`](Runtime-API-20-Equipment-Operations#api-uo-dress) | `Command` | Операции экипировки |
| [`UO.DressSavedSet`](Runtime-API-20-Equipment-Operations#api-uo-dresssavedset) | `Function` | Операции экипировки |
| [`UO.DressSpeed`](Runtime-API-20-Equipment-Operations#api-uo-dressspeed) | `Function` | Операции экипировки |
| [`UO.Drop`](Runtime-API-22-Item-Movement#api-uo-drop) | `Function` | Перемещение предметов |
| [`UO.DropCheckCoord`](Runtime-API-22-Item-Movement#api-uo-dropcheckcoord) | `Function` | Перемещение предметов |
| [`UO.DropDelay`](Runtime-API-22-Item-Movement#api-uo-dropdelay) | `Function` | Перемещение предметов |
| [`UO.DropHere`](Runtime-API-22-Item-Movement#api-uo-drophere) | `Function` | Перемещение предметов |
| [`UO.DropItem`](Runtime-API-22-Item-Movement#api-uo-dropitem) | `Function` | Перемещение предметов |
| [`UO.Dump`](Runtime-API-24-Persistent-State#api-uo-dump) | `Command` | Постоянное состояние |
| [`UO.Dye`](Runtime-API-24-Persistent-State#api-uo-dye) | `Command` | Постоянное состояние |
| [`UO.EasyObject`](Runtime-API-05-Stored-Objects#api-uo-easyobject) | `Command` | Сохранённые объекты |
| [`UO.EmoteAction`](Runtime-API-24-Persistent-State#api-uo-emoteaction) | `Command` | Постоянное состояние |
| [`UO.EmptyContainer`](Runtime-API-13-Containers#api-uo-emptycontainer) | `Function` | Контейнеры |
| [`UO.EnergyResist`](Runtime-API-21-Resistances#api-uo-energyresist) | `Function` | Сопротивления |
| [`UO.Equip`](Runtime-API-20-Equipment-Operations#api-uo-equip) | `Function` | Операции экипировки |
| [`UO.EquipDressSet`](Runtime-API-20-Equipment-Operations#api-uo-equipdressset) | `Function` | Операции экипировки |
| [`UO.EquipItems`](Runtime-API-20-Equipment-Operations#api-uo-equipitems) | `Function` | Операции экипировки |
| [`UO.EquipLastWeapon`](Runtime-API-20-Equipment-Operations#api-uo-equiplastweapon) | `Function` | Операции экипировки |
| [`UO.Equipt`](Runtime-API-20-Equipment-Operations#api-uo-equipt) | `Function` | Операции экипировки |
| [`UO.EUO2ID`](Runtime-API-24-Persistent-State#api-uo-euo2id) | `Function` | Постоянное состояние |
| [`UO.EUO2Inj`](Runtime-API-24-Persistent-State#api-uo-euo2inj) | `Function` | Постоянное состояние |
| [`UO.EUO2Type`](Runtime-API-29-Items#api-uo-euo2type) | `Function` | Предметы |
| [`UO.Exec`](Runtime-API-39-Time-and-Waiting#api-uo-exec) | `Command` | Время и ожидание |
| [`UO.Exists`](Runtime-API-24-Persistent-State#api-uo-exists) | `Function` | Постоянное состояние |
| [`UO.ExtChangeProfile`](Runtime-API-36-Files#api-uo-extchangeprofile) | `Function` | Файлы |
| [`UO.ExtendedInfo`](Runtime-API-24-Persistent-State#api-uo-extendedinfo) | `Function` | Постоянное состояние |
| [`UO.FillInfoWindow`](Runtime-API-24-Persistent-State#api-uo-fillinfowindow) | `Function` | Постоянное состояние |
| [`UO.FillNewWindow`](Runtime-API-24-Persistent-State#api-uo-fillnewwindow) | `Function` | Постоянное состояние |
| [`UO.FilterSpeech`](Runtime-API-24-Persistent-State#api-uo-filterspeech) | `Command` | Постоянное состояние |
| [`UO.FilterWeather`](Runtime-API-24-Persistent-State#api-uo-filterweather) | `Command` | Постоянное состояние |
| [`UO.FindAtCoord`](Runtime-API-27-Item-Search#api-uo-findatcoord) | `Function` | Поиск предметов |
| [`UO.FindCount`](Runtime-API-27-Item-Search#api-uo-findcount) | `Function` | Поиск предметов |
| [`UO.FindDistance`](Runtime-API-03-Distance-and-Direction#api-uo-finddistance) | `Function` | Расстояние и направление |
| [`UO.FindFullQuantity`](Runtime-API-27-Item-Search#api-uo-findfullquantity) | `Function` | Поиск предметов |
| [`UO.FindItem`](Runtime-API-08-Named-Parameters#api-uo-finditem) | `Function` | Именованные параметры |
| [`UO.FindList`](Runtime-API-27-Item-Search#api-uo-findlist) | `Function` | Поиск предметов |
| [`UO.FindMan`](Runtime-API-27-Item-Search#api-uo-findman) | `Command` | Поиск предметов |
| [`UO.FindMobile`](Runtime-API-26-Mobile-Search#api-uo-findmobile) | `Function` | Поиск персонажей |
| [`UO.FindNotoriety`](Runtime-API-27-Item-Search#api-uo-findnotoriety) | `Function` | Поиск предметов |
| [`UO.FindQuantity`](Runtime-API-27-Item-Search#api-uo-findquantity) | `Function` | Поиск предметов |
| [`UO.FindType`](Runtime-API-27-Item-Search#api-uo-findtype) | `Function` | Поиск предметов |
| [`UO.FindTypeEx`](Runtime-API-27-Item-Search#api-uo-findtypeex) | `Function` | Поиск предметов |
| [`UO.FindTypesArrayEx`](Runtime-API-42-Yoko-BASIC#api-uo-findtypesarrayex) | `Function` | Yoko BASIC |
| [`UO.FindVertical`](Runtime-API-27-Item-Search#api-uo-findvertical) | `Function` | Поиск предметов |
| [`UO.FireResist`](Runtime-API-21-Resistances#api-uo-fireresist) | `Function` | Сопротивления |
| [`UO.FixTalk`](Runtime-API-24-Persistent-State#api-uo-fixtalk) | `Command` | Постоянное состояние |
| [`UO.FixWalk`](Runtime-API-12-Movement-Commands#api-uo-fixwalk) | `Command` | Команды движения |
| [`UO.Flying`](Runtime-API-24-Persistent-State#api-uo-flying) | `Function` | Постоянное состояние |
| [`UO.Followers`](Runtime-API-08-Named-Parameters#api-uo-followers) | `Function` | Именованные параметры |
| [`UO.FollowersMax`](Runtime-API-08-Named-Parameters#api-uo-followersmax) | `Function` | Именованные параметры |
| [`UO.FontColor`](Runtime-API-24-Persistent-State#api-uo-fontcolor) | `Command` | Постоянное состояние |
| [`UO.Forget`](Runtime-API-24-Persistent-State#api-uo-forget) | `Command` | Постоянное состояние |
| [`UO.FoundedParamId`](Runtime-API-24-Persistent-State#api-uo-foundedparamid) | `Function` | Постоянное состояние |
| [`UO.Frozen`](Runtime-API-24-Persistent-State#api-uo-frozen) | `Function` | Постоянное состояние |
| [`UO.FunRunning`](Runtime-API-24-Persistent-State#api-uo-funrunning) | `Function` | Постоянное состояние |
| [`UO.GameServerIPString`](Runtime-API-24-Persistent-State#api-uo-gameserveripstring) | `Function` | Постоянное состояние |
| [`UO.Gate`](Runtime-API-24-Persistent-State#api-uo-gate) | `Command` | Постоянное состояние |
| [`UO.GetAbilityID`](Runtime-API-06-Weapon-Abilities#api-uo-getabilityid) | `Function` | Способности оружия |
| [`UO.GetAbilityName`](Runtime-API-06-Weapon-Abilities#api-uo-getabilityname) | `Function` | Способности оружия |
| [`UO.GetActiveAbility`](Runtime-API-06-Weapon-Abilities#api-uo-getactiveability) | `Function` | Способности оружия |
| [`UO.GetAlive`](Runtime-API-28-State-Flags#api-uo-getalive) | `Function` | Флаги состояния |
| [`UO.GetAltName`](Runtime-API-24-Persistent-State#api-uo-getaltname) | `Function` | Постоянное состояние |
| [`UO.GetArmor`](Runtime-API-38-Character-Stats#api-uo-getarmor) | `Function` | Характеристики персонажа |
| [`UO.GetArrayLength`](Runtime-API-42-Yoko-BASIC#api-uo-getarraylength) | `Function` | Yoko BASIC |
| [`UO.GetARStatus`](Runtime-API-38-Character-Stats#api-uo-getarstatus) | `Function` | Характеристики персонажа |
| [`UO.GetAutoBuyDelay`](Runtime-API-24-Persistent-State#api-uo-getautobuydelay) | `Function` | Постоянное состояние |
| [`UO.GetAutoSellDelay`](Runtime-API-24-Persistent-State#api-uo-getautoselldelay) | `Function` | Постоянное состояние |
| [`UO.GetBuffBarInfo`](Runtime-API-24-Persistent-State#api-uo-getbuffbarinfo) | `Function` | Постоянное состояние |
| [`UO.GetCharsListForShard`](Runtime-API-38-Character-Stats#api-uo-getcharslistforshard) | `Function` | Характеристики персонажа |
| [`UO.GetCliloc`](Runtime-API-24-Persistent-State#api-uo-getcliloc) | `Function` | Постоянное состояние |
| [`UO.GetClilocByID`](Runtime-API-24-Persistent-State#api-uo-getclilocbyid) | `Function` | Постоянное состояние |
| [`UO.GetColdResist`](Runtime-API-21-Resistances#api-uo-getcoldresist) | `Function` | Сопротивления |
| [`UO.GetColor`](Runtime-API-24-Persistent-State#api-uo-getcolor) | `Function` | Постоянное состояние |
| [`UO.GetContent`](Runtime-API-24-Persistent-State#api-uo-getcontent) | `Function` | Постоянное состояние |
| [`UO.GetContextMenu`](Runtime-API-23-Client-Messages#api-uo-getcontextmenu) | `Function` | Сообщения клиента |
| [`UO.GetDead`](Runtime-API-28-State-Flags#api-uo-getdead) | `Function` | Флаги состояния |
| [`UO.GetDex`](Runtime-API-24-Persistent-State#api-uo-getdex) | `Function` | Постоянное состояние |
| [`UO.GetDexterity`](Runtime-API-38-Character-Stats#api-uo-getdexterity) | `Function` | Характеристики персонажа |
| [`UO.GetDir`](Runtime-API-24-Persistent-State#api-uo-getdir) | `Function` | Постоянное состояние |
| [`UO.GetDirection`](Runtime-API-12-Movement-Commands#api-uo-getdirection) | `Function` | Команды движения |
| [`UO.GetDistance`](Runtime-API-03-Distance-and-Direction#api-uo-getdistance) | `Function` | Расстояние и направление |
| [`UO.GetEasyUO`](Runtime-API-24-Persistent-State#api-uo-geteasyuo) | `Function` | Постоянное состояние |
| [`UO.GetEnergyResist`](Runtime-API-21-Resistances#api-uo-getenergyresist) | `Function` | Сопротивления |
| [`UO.GetEquipment`](Runtime-API-20-Equipment-Operations#api-uo-getequipment) | `Function` | Операции экипировки |
| [`UO.GetFindedList`](Runtime-API-27-Item-Search#api-uo-getfindedlist) | `Function` | Поиск предметов |
| [`UO.GetFireResist`](Runtime-API-21-Resistances#api-uo-getfireresist) | `Function` | Сопротивления |
| [`UO.GetFlags`](Runtime-API-24-Persistent-State#api-uo-getflags) | `Function` | Постоянное состояние |
| [`UO.GetFlying`](Runtime-API-24-Persistent-State#api-uo-getflying) | `Function` | Постоянное состояние |
| [`UO.GetFollowers`](Runtime-API-08-Named-Parameters#api-uo-getfollowers) | `Function` | Именованные параметры |
| [`UO.GetFollowersMax`](Runtime-API-08-Named-Parameters#api-uo-getfollowersmax) | `Function` | Именованные параметры |
| [`UO.GetFoundedText`](Runtime-API-23-Client-Messages#api-uo-getfoundedtext) | `Function` | Сообщения клиента |
| [`UO.GetFoundedTextColor`](Runtime-API-23-Client-Messages#api-uo-getfoundedtextcolor) | `Function` | Сообщения клиента |
| [`UO.GetFoundedTextID`](Runtime-API-23-Client-Messages#api-uo-getfoundedtextid) | `Function` | Сообщения клиента |
| [`UO.GetFoundedTextIndex`](Runtime-API-23-Client-Messages#api-uo-getfoundedtextindex) | `Function` | Сообщения клиента |
| [`UO.GetFoundedTextSerial`](Runtime-API-23-Client-Messages#api-uo-getfoundedtextserial) | `Function` | Сообщения клиента |
| [`UO.GetFoundedTextTimer`](Runtime-API-23-Client-Messages#api-uo-getfoundedtexttimer) | `Function` | Сообщения клиента |
| [`UO.GetFoundItems`](Runtime-API-29-Items#api-uo-getfounditems) | `Function` | Предметы |
| [`UO.GetFrozen`](Runtime-API-24-Persistent-State#api-uo-getfrozen) | `Function` | Постоянное состояние |
| [`UO.GetGlobal`](Runtime-API-33-Lists-and-Globals#api-uo-getglobal) | `Function` | Списки и глобальные значения |
| [`UO.GetGold`](Runtime-API-08-Named-Parameters#api-uo-getgold) | `Function` | Именованные параметры |
| [`UO.GetGraphic`](Runtime-API-24-Persistent-State#api-uo-getgraphic) | `Function` | Постоянное состояние |
| [`UO.GetGump`](Runtime-API-04-Gumps-and-Menus#api-uo-getgump) | `Function` | Гампы и меню |
| [`UO.GetGumpButtonsDescription`](Runtime-API-04-Gumps-and-Menus#api-uo-getgumpbuttonsdescription) | `Function` | Гампы и меню |
| [`UO.GetGumpCount`](Runtime-API-04-Gumps-and-Menus#api-uo-getgumpcount) | `Function` | Гампы и меню |
| [`UO.GetGumpFullLines`](Runtime-API-04-Gumps-and-Menus#api-uo-getgumpfulllines) | `Function` | Гампы и меню |
| [`UO.GetGumpID`](Runtime-API-04-Gumps-and-Menus#api-uo-getgumpid) | `Function` | Гампы и меню |
| [`UO.GetGumpInfo`](Runtime-API-04-Gumps-and-Menus#api-uo-getgumpinfo) | `Function` | Гампы и меню |
| [`UO.GetGumpsCount`](Runtime-API-04-Gumps-and-Menus#api-uo-getgumpscount) | `Function` | Гампы и меню |
| [`UO.GetGumpSerial`](Runtime-API-04-Gumps-and-Menus#api-uo-getgumpserial) | `Function` | Гампы и меню |
| [`UO.GetGumpShortLines`](Runtime-API-04-Gumps-and-Menus#api-uo-getgumpshortlines) | `Function` | Гампы и меню |
| [`UO.GetGumpTextLines`](Runtime-API-40-Journal-Reading#api-uo-getgumptextlines) | `Function` | Чтение журнала |
| [`UO.GetHidden`](Runtime-API-28-State-Flags#api-uo-gethidden) | `Function` | Флаги состояния |
| [`UO.GetHP`](Runtime-API-38-Character-Stats#api-uo-gethp) | `Function` | Характеристики персонажа |
| [`UO.GetIgnoreList`](Runtime-API-37-Search-Filters#api-uo-getignorelist) | `Function` | Фильтры поиска |
| [`UO.GetInfo`](Runtime-API-24-Persistent-State#api-uo-getinfo) | `Function` | Постоянное состояние |
| [`UO.GetInt`](Runtime-API-24-Persistent-State#api-uo-getint) | `Function` | Постоянное состояние |
| [`UO.GetIntelligence`](Runtime-API-38-Character-Stats#api-uo-getintelligence) | `Function` | Характеристики персонажа |
| [`UO.GetLandscapeTile`](Runtime-API-34-Tiles-and-Statics#api-uo-getlandscapetile) | `Function` | Тайлы и статика |
| [`UO.GetLandTileAt`](Runtime-API-34-Tiles-and-Statics#api-uo-getlandtileat) | `Function` | Тайлы и статика |
| [`UO.GetLandTileData`](Runtime-API-34-Tiles-and-Statics#api-uo-getlandtiledata) | `Function` | Тайлы и статика |
| [`UO.GetLandTilesArray`](Runtime-API-42-Yoko-BASIC#api-uo-getlandtilesarray) | `Function` | Yoko BASIC |
| [`UO.GetLandTilesArrayEx`](Runtime-API-42-Yoko-BASIC#api-uo-getlandtilesarrayex) | `Function` | Yoko BASIC |
| [`UO.GetLastMenuItems`](Runtime-API-04-Gumps-and-Menus#api-uo-getlastmenuitems) | `Function` | Гампы и меню |
| [`UO.GetLayer`](Runtime-API-20-Equipment-Operations#api-uo-getlayer) | `Function` | Операции экипировки |
| [`UO.GetLayerCount`](Runtime-API-20-Equipment-Operations#api-uo-getlayercount) | `Function` | Операции экипировки |
| [`UO.GetLife`](Runtime-API-38-Character-Stats#api-uo-getlife) | `Function` | Характеристики персонажа |
| [`UO.GetLocked`](Runtime-API-24-Persistent-State#api-uo-getlocked) | `Function` | Постоянное состояние |
| [`UO.GetLuck`](Runtime-API-38-Character-Stats#api-uo-getluck) | `Function` | Характеристики персонажа |
| [`UO.GetMana`](Runtime-API-38-Character-Stats#api-uo-getmana) | `Function` | Характеристики персонажа |
| [`UO.GetMapCell`](Runtime-API-24-Persistent-State#api-uo-getmapcell) | `Function` | Постоянное состояние |
| [`UO.GetMaxHP`](Runtime-API-38-Character-Stats#api-uo-getmaxhp) | `Function` | Характеристики персонажа |
| [`UO.GetMaxLife`](Runtime-API-38-Character-Stats#api-uo-getmaxlife) | `Function` | Характеристики персонажа |
| [`UO.GetMaxMana`](Runtime-API-38-Character-Stats#api-uo-getmaxmana) | `Function` | Характеристики персонажа |
| [`UO.GetMaxStam`](Runtime-API-38-Character-Stats#api-uo-getmaxstam) | `Function` | Характеристики персонажа |
| [`UO.GetMaxStamina`](Runtime-API-38-Character-Stats#api-uo-getmaxstamina) | `Function` | Характеристики персонажа |
| [`UO.GetMaxWeight`](Runtime-API-38-Character-Stats#api-uo-getmaxweight) | `Function` | Характеристики персонажа |
| [`UO.GetMenuItems`](Runtime-API-04-Gumps-and-Menus#api-uo-getmenuitems) | `Function` | Гампы и меню |
| [`UO.GetMenuItemsEx`](Runtime-API-04-Gumps-and-Menus#api-uo-getmenuitemsex) | `Function` | Гампы и меню |
| [`UO.GetMobile`](Runtime-API-24-Persistent-State#api-uo-getmobile) | `Function` | Постоянное состояние |
| [`UO.GetMobiles`](Runtime-API-24-Persistent-State#api-uo-getmobiles) | `Function` | Постоянное состояние |
| [`UO.GetMultiAllParts`](Runtime-API-32-World-and-Client#api-uo-getmultiallparts) | `Function` | Мир и клиент |
| [`UO.GetMultiPartsAtPosition`](Runtime-API-32-World-and-Client#api-uo-getmultipartsatposition) | `Function` | Мир и клиент |
| [`UO.GetMultis`](Runtime-API-32-World-and-Client#api-uo-getmultis) | `Function` | Мир и клиент |
| [`UO.GetName`](Runtime-API-24-Persistent-State#api-uo-getname) | `Function` | Постоянное состояние |
| [`UO.GetNextStepZ`](Runtime-API-12-Movement-Commands#api-uo-getnextstepz) | `Function` | Команды движения |
| [`UO.GetNotoriety`](Runtime-API-31-Notoriety-and-Relations#api-uo-getnotoriety) | `Function` | Репутация и отношения |
| [`UO.GetParalisa`](Runtime-API-24-Persistent-State#api-uo-getparalisa) | `Function` | Постоянное состояние |
| [`UO.GetParalysed`](Runtime-API-24-Persistent-State#api-uo-getparalysed) | `Function` | Постоянное состояние |
| [`UO.GetParalyzed`](Runtime-API-24-Persistent-State#api-uo-getparalyzed) | `Function` | Постоянное состояние |
| [`UO.GetParent`](Runtime-API-24-Persistent-State#api-uo-getparent) | `Function` | Постоянное состояние |
| [`UO.GetPathArray`](Runtime-API-42-Yoko-BASIC#api-uo-getpatharray) | `Function` | Yoko BASIC |
| [`UO.GetPathArray3D`](Runtime-API-42-Yoko-BASIC#api-uo-getpatharray3d) | `Function` | Yoko BASIC |
| [`UO.GetPauseScriptOnDisconnectStatus`](Runtime-API-38-Character-Stats#api-uo-getpausescriptondisconnectstatus) | `Function` | Характеристики персонажа |
| [`UO.GetPetsCurrent`](Runtime-API-08-Named-Parameters#api-uo-getpetscurrent) | `Function` | Именованные параметры |
| [`UO.GetPetsMax`](Runtime-API-08-Named-Parameters#api-uo-getpetsmax) | `Function` | Именованные параметры |
| [`UO.GetPhysicalResist`](Runtime-API-21-Resistances#api-uo-getphysicalresist) | `Function` | Сопротивления |
| [`UO.GetPlayerStatusText`](Runtime-API-20-Equipment-Operations#api-uo-getplayerstatustext) | `Function` | Операции экипировки |
| [`UO.GetPoisoned`](Runtime-API-28-State-Flags#api-uo-getpoisoned) | `Function` | Флаги состояния |
| [`UO.GetPoisonResist`](Runtime-API-21-Resistances#api-uo-getpoisonresist) | `Function` | Сопротивления |
| [`UO.GetPrice`](Runtime-API-24-Persistent-State#api-uo-getprice) | `Function` | Постоянное состояние |
| [`UO.GetProfile`](Runtime-API-36-Files#api-uo-getprofile) | `Function` | Файлы |
| [`UO.GetQuantity`](Runtime-API-24-Persistent-State#api-uo-getquantity) | `Function` | Постоянное состояние |
| [`UO.GetQuestArrow`](Runtime-API-24-Persistent-State#api-uo-getquestarrow) | `Function` | Постоянное состояние |
| [`UO.GetRace`](Runtime-API-07-Identification#api-uo-getrace) | `Function` | Идентификация |
| [`UO.GetResist`](Runtime-API-24-Persistent-State#api-uo-getresist) | `Function` | Постоянное состояние |
| [`UO.GetResistCold`](Runtime-API-21-Resistances#api-uo-getresistcold) | `Function` | Сопротивления |
| [`UO.GetResistEnergy`](Runtime-API-21-Resistances#api-uo-getresistenergy) | `Function` | Сопротивления |
| [`UO.GetResistFire`](Runtime-API-21-Resistances#api-uo-getresistfire) | `Function` | Сопротивления |
| [`UO.GetResistPhysical`](Runtime-API-21-Resistances#api-uo-getresistphysical) | `Function` | Сопротивления |
| [`UO.GetResistPoison`](Runtime-API-21-Resistances#api-uo-getresistpoison) | `Function` | Сопротивления |
| [`UO.GetRun`](Runtime-API-24-Persistent-State#api-uo-getrun) | `Function` | Постоянное состояние |
| [`UO.GetRunMountTimer`](Runtime-API-39-Time-and-Waiting#api-uo-getrunmounttimer) | `Function` | Время и ожидание |
| [`UO.GetRunUnMountTimer`](Runtime-API-39-Time-and-Waiting#api-uo-getrununmounttimer) | `Function` | Время и ожидание |
| [`UO.GetScriptName`](Runtime-API-39-Time-and-Waiting#api-uo-getscriptname) | `Function` | Время и ожидание |
| [`UO.GetScriptPath`](Runtime-API-25-Pathfinding#api-uo-getscriptpath) | `Function` | Поиск маршрута |
| [`UO.GetScriptsCount`](Runtime-API-39-Time-and-Waiting#api-uo-getscriptscount) | `Function` | Время и ожидание |
| [`UO.GetScriptsList`](Runtime-API-39-Time-and-Waiting#api-uo-getscriptslist) | `Function` | Время и ожидание |
| [`UO.GetScriptState`](Runtime-API-39-Time-and-Waiting#api-uo-getscriptstate) | `Function` | Время и ожидание |
| [`UO.GetSerial`](Runtime-API-29-Items#api-uo-getserial) | `Function` | Предметы |
| [`UO.GetSex`](Runtime-API-07-Identification#api-uo-getsex) | `Function` | Идентификация |
| [`UO.GetShopList`](Runtime-API-35-Trade-and-Vendors#api-uo-getshoplist) | `Function` | Торговля и продавцы |
| [`UO.GetSkillCap`](Runtime-API-18-Skills#api-uo-getskillcap) | `Function` | Навыки |
| [`UO.GetSkillCurrentValue`](Runtime-API-18-Skills#api-uo-getskillcurrentvalue) | `Function` | Навыки |
| [`UO.GetSkillLockState`](Runtime-API-18-Skills#api-uo-getskilllockstate) | `Function` | Навыки |
| [`UO.GetSkillValue`](Runtime-API-18-Skills#api-uo-getskillvalue) | `Function` | Навыки |
| [`UO.GetStam`](Runtime-API-38-Character-Stats#api-uo-getstam) | `Function` | Характеристики персонажа |
| [`UO.GetStamina`](Runtime-API-38-Character-Stats#api-uo-getstamina) | `Function` | Характеристики персонажа |
| [`UO.GetStaticArt`](Runtime-API-34-Tiles-and-Statics#api-uo-getstaticart) | `Function` | Тайлы и статика |
| [`UO.GetStaticTileAt`](Runtime-API-34-Tiles-and-Statics#api-uo-getstatictileat) | `Function` | Тайлы и статика |
| [`UO.GetStaticTileData`](Runtime-API-34-Tiles-and-Statics#api-uo-getstatictiledata) | `Function` | Тайлы и статика |
| [`UO.GetStaticTiles`](Runtime-API-34-Tiles-and-Statics#api-uo-getstatictiles) | `Function` | Тайлы и статика |
| [`UO.GetStaticTilesArray`](Runtime-API-42-Yoko-BASIC#api-uo-getstatictilesarray) | `Function` | Yoko BASIC |
| [`UO.GetStaticTilesArrayEx`](Runtime-API-42-Yoko-BASIC#api-uo-getstatictilesarrayex) | `Function` | Yoko BASIC |
| [`UO.GetStatLockState`](Runtime-API-24-Persistent-State#api-uo-getstatlockstate) | `Function` | Постоянное состояние |
| [`UO.GetStatus`](Runtime-API-38-Character-Stats#api-uo-getstatus) | `Command` | Характеристики персонажа |
| [`UO.GetStr`](Runtime-API-24-Persistent-State#api-uo-getstr) | `Function` | Постоянное состояние |
| [`UO.GetStrength`](Runtime-API-38-Character-Stats#api-uo-getstrength) | `Function` | Характеристики персонажа |
| [`UO.GetSurfaceZ`](Runtime-API-24-Persistent-State#api-uo-getsurfacez) | `Function` | Постоянное состояние |
| [`UO.GetTileFlags`](Runtime-API-34-Tiles-and-Statics#api-uo-gettileflags) | `Function` | Тайлы и статика |
| [`UO.GetTileHeight`](Runtime-API-34-Tiles-and-Statics#api-uo-gettileheight) | `Function` | Тайлы и статика |
| [`UO.GetTileLayer`](Runtime-API-20-Equipment-Operations#api-uo-gettilelayer) | `Function` | Операции экипировки |
| [`UO.GetTileName`](Runtime-API-34-Tiles-and-Statics#api-uo-gettilename) | `Function` | Тайлы и статика |
| [`UO.GetTileXYM`](Runtime-API-34-Tiles-and-Statics#api-uo-gettilexym) | `Function` | Тайлы и статика |
| [`UO.GetTitle`](Runtime-API-24-Persistent-State#api-uo-gettitle) | `Function` | Постоянное состояние |
| [`UO.GetTooltip`](Runtime-API-24-Persistent-State#api-uo-gettooltip) | `Function` | Постоянное состояние |
| [`UO.GetTooltipRec`](Runtime-API-24-Persistent-State#api-uo-gettooltiprec) | `Function` | Постоянное состояние |
| [`UO.GetTradeContainer`](Runtime-API-35-Trade-and-Vendors#api-uo-gettradecontainer) | `Function` | Торговля и продавцы |
| [`UO.GetTradeOpponent`](Runtime-API-35-Trade-and-Vendors#api-uo-gettradeopponent) | `Function` | Торговля и продавцы |
| [`UO.GetTradeOpponentName`](Runtime-API-35-Trade-and-Vendors#api-uo-gettradeopponentname) | `Function` | Торговля и продавцы |
| [`UO.GetType`](Runtime-API-29-Items#api-uo-gettype) | `Function` | Предметы |
| [`UO.GetUserCodepage`](Runtime-API-24-Persistent-State#api-uo-getusercodepage) | `Function` | Постоянное состояние |
| [`UO.GetUserStatic`](Runtime-API-34-Tiles-and-Statics#api-uo-getuserstatic) | `Function` | Тайлы и статика |
| [`UO.GetUserStatics`](Runtime-API-34-Tiles-and-Statics#api-uo-getuserstatics) | `Function` | Тайлы и статика |
| [`UO.GetWalkMountTimer`](Runtime-API-12-Movement-Commands#api-uo-getwalkmounttimer) | `Function` | Команды движения |
| [`UO.GetWalkUnmountTimer`](Runtime-API-12-Movement-Commands#api-uo-getwalkunmounttimer) | `Function` | Команды движения |
| [`UO.GetWeaponAbilities`](Runtime-API-06-Weapon-Abilities#api-uo-getweaponabilities) | `Function` | Способности оружия |
| [`UO.GetWeight`](Runtime-API-38-Character-Stats#api-uo-getweight) | `Function` | Характеристики персонажа |
| [`UO.GetWord`](Runtime-API-24-Persistent-State#api-uo-getword) | `Function` | Постоянное состояние |
| [`UO.GetWordCount`](Runtime-API-29-Items#api-uo-getwordcount) | `Function` | Предметы |
| [`UO.GetWorldCell`](Runtime-API-32-World-and-Client#api-uo-getworldcell) | `Function` | Мир и клиент |
| [`UO.GetWorldItems`](Runtime-API-32-World-and-Client#api-uo-getworlditems) | `Function` | Мир и клиент |
| [`UO.GetWorldNum`](Runtime-API-08-Named-Parameters#api-uo-getworldnum) | `Function` | Именованные параметры |
| [`UO.GetWorldTilesArray`](Runtime-API-42-Yoko-BASIC#api-uo-getworldtilesarray) | `Function` | Yoko BASIC |
| [`UO.GetX`](Runtime-API-14-Coordinates#api-uo-getx) | `Function` | Координаты |
| [`UO.GetY`](Runtime-API-14-Coordinates#api-uo-gety) | `Function` | Координаты |
| [`UO.GetYellowBar`](Runtime-API-14-Coordinates#api-uo-getyellowbar) | `Function` | Координаты |
| [`UO.GetZ`](Runtime-API-14-Coordinates#api-uo-getz) | `Function` | Координаты |
| [`UO.GListClear`](Runtime-API-33-Lists-and-Globals#api-uo-glistclear) | `Command` | Списки и глобальные значения |
| [`UO.GListGet`](Runtime-API-33-Lists-and-Globals#api-uo-glistget) | `Function` | Списки и глобальные значения |
| [`UO.GListPosName`](Runtime-API-33-Lists-and-Globals#api-uo-glistposname) | `Function` | Списки и глобальные значения |
| [`UO.GListPosValue`](Runtime-API-33-Lists-and-Globals#api-uo-glistposvalue) | `Function` | Списки и глобальные значения |
| [`UO.GListSet`](Runtime-API-33-Lists-and-Globals#api-uo-glistset) | `Command` | Списки и глобальные значения |
| [`UO.GListSize`](Runtime-API-33-Lists-and-Globals#api-uo-glistsize) | `Function` | Списки и глобальные значения |
| [`UO.GlobalChatActiveChannel`](Runtime-API-40-Journal-Reading#api-uo-globalchatactivechannel) | `Function` | Чтение журнала |
| [`UO.GlobalChatChannelsList`](Runtime-API-40-Journal-Reading#api-uo-globalchatchannelslist) | `Function` | Чтение журнала |
| [`UO.GlobalChatJoinChannel`](Runtime-API-40-Journal-Reading#api-uo-globalchatjoinchannel) | `Function` | Чтение журнала |
| [`UO.GlobalChatLeaveChannel`](Runtime-API-40-Journal-Reading#api-uo-globalchatleavechannel) | `Function` | Чтение журнала |
| [`UO.GlobalChatSendMsg`](Runtime-API-40-Journal-Reading#api-uo-globalchatsendmsg) | `Function` | Чтение журнала |
| [`UO.Gold`](Runtime-API-08-Named-Parameters#api-uo-gold) | `Function` | Именованные параметры |
| [`UO.Grab`](Runtime-API-22-Item-Movement#api-uo-grab) | `Function` | Перемещение предметов |
| [`UO.Ground`](Runtime-API-24-Persistent-State#api-uo-ground) | `Function` | Постоянное состояние |
| [`UO.GumpAutoCheckBox`](Runtime-API-04-Gumps-and-Menus#api-uo-gumpautocheckbox) | `Function` | Гампы и меню |
| [`UO.GumpAutoRadiobutton`](Runtime-API-04-Gumps-and-Menus#api-uo-gumpautoradiobutton) | `Function` | Гампы и меню |
| [`UO.GumpAutoTextEntry`](Runtime-API-23-Client-Messages#api-uo-gumpautotextentry) | `Function` | Сообщения клиента |
| [`UO.GumpExists`](Runtime-API-04-Gumps-and-Menus#api-uo-gumpexists) | `Function` | Гампы и меню |
| [`UO.GumpObject`](Runtime-API-04-Gumps-and-Menus#api-uo-gumpobject) | `Command` | Гампы и меню |
| [`UO.Help`](Runtime-API-24-Persistent-State#api-uo-help) | `Command` | Постоянное состояние |
| [`UO.HelpRequest`](Runtime-API-24-Persistent-State#api-uo-helprequest) | `Function` | Постоянное состояние |
| [`UO.Hex2Int`](Runtime-API-24-Persistent-State#api-uo-hex2int) | `Function` | Постоянное состояние |
| [`UO.Hidden`](Runtime-API-28-State-Flags#api-uo-hidden) | `Function` | Флаги состояния |
| [`UO.Hide`](Runtime-API-39-Time-and-Waiting#api-uo-hide) | `Command` | Время и ожидание |
| [`UO.HighJournal`](Runtime-API-40-Journal-Reading#api-uo-highjournal) | `Function` | Чтение журнала |
| [`UO.HP`](Runtime-API-38-Character-Stats#api-uo-hp) | `Function` | Характеристики персонажа |
| [`UO.HTTP_Body`](Runtime-API-24-Persistent-State#api-uo-http-body) | `Function` | Постоянное состояние |
| [`UO.HTTP_Get`](Runtime-API-24-Persistent-State#api-uo-http-get) | `Function` | Постоянное состояние |
| [`UO.HTTP_Header`](Runtime-API-24-Persistent-State#api-uo-http-header) | `Function` | Постоянное состояние |
| [`UO.HTTP_Post`](Runtime-API-24-Persistent-State#api-uo-http-post) | `Function` | Постоянное состояние |
| [`UO.Ignore`](Runtime-API-37-Search-Filters#api-uo-ignore) | `Command` | Фильтры поиска |
| [`UO.IgnoreOff`](Runtime-API-37-Search-Filters#api-uo-ignoreoff) | `Function` | Фильтры поиска |
| [`UO.IgnoreReset`](Runtime-API-37-Search-Filters#api-uo-ignorereset) | `Command` | Фильтры поиска |
| [`UO.Info`](Runtime-API-24-Persistent-State#api-uo-info) | `Command` | Постоянное состояние |
| [`UO.InfoColor`](Runtime-API-24-Persistent-State#api-uo-infocolor) | `Command` | Постоянное состояние |
| [`UO.InfoFindList`](Runtime-API-27-Item-Search#api-uo-infofindlist) | `Command` | Поиск предметов |
| [`UO.InfoGump`](Runtime-API-04-Gumps-and-Menus#api-uo-infogump) | `Command` | Гампы и меню |
| [`UO.InfoGumps`](Runtime-API-04-Gumps-and-Menus#api-uo-infogumps) | `Command` | Гампы и меню |
| [`UO.InfoTile`](Runtime-API-34-Tiles-and-Statics#api-uo-infotile) | `Command` | Тайлы и статика |
| [`UO.Inj2EUO`](Runtime-API-24-Persistent-State#api-uo-inj2euo) | `Function` | Постоянное состояние |
| [`UO.InJournal`](Runtime-API-40-Journal-Reading#api-uo-injournal) | `Function` | Чтение журнала |
| [`UO.InJournalBetweenTimes`](Runtime-API-40-Journal-Reading#api-uo-injournalbetweentimes) | `Function` | Чтение журнала |
| [`UO.InParty`](Runtime-API-24-Persistent-State#api-uo-inparty) | `Function` | Постоянное состояние |
| [`UO.Int`](Runtime-API-24-Persistent-State#api-uo-int) | `Function` | Постоянное состояние |
| [`UO.Int2Hex`](Runtime-API-24-Persistent-State#api-uo-int2hex) | `Function` | Постоянное состояние |
| [`UO.Intelligence`](Runtime-API-38-Character-Stats#api-uo-intelligence) | `Function` | Характеристики персонажа |
| [`UO.InviteToParty`](Runtime-API-24-Persistent-State#api-uo-invitetoparty) | `Function` | Постоянное состояние |
| [`UO.IsActiveSpellAbility`](Runtime-API-11-Casting-Commands#api-uo-isactivespellability) | `Function` | Команды каста |
| [`UO.IsAlive`](Runtime-API-28-State-Flags#api-uo-isalive) | `Function` | Флаги состояния |
| [`UO.IsContainer`](Runtime-API-13-Containers#api-uo-iscontainer) | `Function` | Контейнеры |
| [`UO.IsDead`](Runtime-API-28-State-Flags#api-uo-isdead) | `Function` | Флаги состояния |
| [`UO.IsFemale`](Runtime-API-24-Persistent-State#api-uo-isfemale) | `Function` | Постоянное состояние |
| [`UO.IsFlying`](Runtime-API-24-Persistent-State#api-uo-isflying) | `Function` | Постоянное состояние |
| [`UO.IsFrozen`](Runtime-API-24-Persistent-State#api-uo-isfrozen) | `Function` | Постоянное состояние |
| [`UO.IsGump`](Runtime-API-04-Gumps-and-Menus#api-uo-isgump) | `Function` | Гампы и меню |
| [`UO.IsGumpCanBeClosed`](Runtime-API-04-Gumps-and-Menus#api-uo-isgumpcanbeclosed) | `Function` | Гампы и меню |
| [`UO.IsHidden`](Runtime-API-28-State-Flags#api-uo-ishidden) | `Function` | Флаги состояния |
| [`UO.IsHouse`](Runtime-API-24-Persistent-State#api-uo-ishouse) | `Function` | Постоянное состояние |
| [`UO.IsMineTile`](Runtime-API-34-Tiles-and-Statics#api-uo-isminetile) | `Function` | Тайлы и статика |
| [`UO.IsMovable`](Runtime-API-24-Persistent-State#api-uo-ismovable) | `Function` | Постоянное состояние |
| [`UO.IsMoving`](Runtime-API-08-Named-Parameters#api-uo-ismoving) | `Function` | Именованные параметры |
| [`UO.IsNPC`](Runtime-API-38-Character-Stats#api-uo-isnpc) | `Function` | Характеристики персонажа |
| [`UO.IsObjectExists`](Runtime-API-29-Items#api-uo-isobjectexists) | `Function` | Предметы |
| [`UO.IsOnline`](Runtime-API-08-Named-Parameters#api-uo-isonline) | `Function` | Именованные параметры |
| [`UO.IsParalysed`](Runtime-API-24-Persistent-State#api-uo-isparalysed) | `Function` | Постоянное состояние |
| [`UO.IsParalyzed`](Runtime-API-24-Persistent-State#api-uo-isparalyzed) | `Function` | Постоянное состояние |
| [`UO.IsPoisoned`](Runtime-API-28-State-Flags#api-uo-ispoisoned) | `Function` | Флаги состояния |
| [`UO.IsRunning`](Runtime-API-24-Persistent-State#api-uo-isrunning) | `Function` | Постоянное состояние |
| [`UO.IsTrade`](Runtime-API-35-Trade-and-Vendors#api-uo-istrade) | `Function` | Торговля и продавцы |
| [`UO.IsTreeTile`](Runtime-API-34-Tiles-and-Statics#api-uo-istreetile) | `Function` | Тайлы и статика |
| [`UO.IsWaitTargetActive`](Runtime-API-30-Targeting#api-uo-iswaittargetactive) | `Function` | Прицел и цели |
| [`UO.IsWarMode`](Runtime-API-01-Combat-and-Abilities#api-uo-iswarmode) | `Function` | Бой и способности |
| [`UO.IsWaterTile`](Runtime-API-34-Tiles-and-Statics#api-uo-iswatertile) | `Function` | Тайлы и статика |
| [`UO.IsWorldCellPassable`](Runtime-API-32-World-and-Client#api-uo-isworldcellpassable) | `Function` | Мир и клиент |
| [`UO.IsYellowHits`](Runtime-API-24-Persistent-State#api-uo-isyellowhits) | `Function` | Постоянное состояние |
| [`UO.Journal`](Runtime-API-40-Journal-Reading#api-uo-journal) | `Function` | Чтение журнала |
| [`UO.JournalColor`](Runtime-API-40-Journal-Reading#api-uo-journalcolor) | `Function` | Чтение журнала |
| [`UO.JournalSerial`](Runtime-API-40-Journal-Reading#api-uo-journalserial) | `Function` | Чтение журнала |
| [`UO.JournalTimer`](Runtime-API-40-Journal-Reading#api-uo-journaltimer) | `Function` | Чтение журнала |
| [`UO.KeyPress`](Runtime-API-24-Persistent-State#api-uo-keypress) | `Command` | Постоянное состояние |
| [`UO.LastAttack`](Runtime-API-01-Combat-and-Abilities#api-uo-lastattack) | `Function` | Бой и способности |
| [`UO.LastContainer`](Runtime-API-13-Containers#api-uo-lastcontainer) | `Function` | Контейнеры |
| [`UO.LastGump`](Runtime-API-04-Gumps-and-Menus#api-uo-lastgump) | `Function` | Гампы и меню |
| [`UO.LastJournalMessage`](Runtime-API-40-Journal-Reading#api-uo-lastjournalmessage) | `Function` | Чтение журнала |
| [`UO.LastMessage`](Runtime-API-40-Journal-Reading#api-uo-lastmessage) | `Function` | Чтение журнала |
| [`UO.LastObject`](Runtime-API-29-Items#api-uo-lastobject) | `Function` | Предметы |
| [`UO.LastStatus`](Runtime-API-08-Named-Parameters#api-uo-laststatus) | `Function` | Именованные параметры |
| [`UO.LastStatusX`](Runtime-API-38-Character-Stats#api-uo-laststatusx) | `Function` | Характеристики персонажа |
| [`UO.LastStatusY`](Runtime-API-38-Character-Stats#api-uo-laststatusy) | `Function` | Характеристики персонажа |
| [`UO.LastStepQUsedDoor`](Runtime-API-12-Movement-Commands#api-uo-laststepquseddoor) | `Function` | Команды движения |
| [`UO.LastTarget`](Runtime-API-08-Named-Parameters#api-uo-lasttarget) | `Function` | Именованные параметры |
| [`UO.LastTargetX`](Runtime-API-14-Coordinates#api-uo-lasttargetx) | `Function` | Координаты |
| [`UO.LastTargetY`](Runtime-API-14-Coordinates#api-uo-lasttargety) | `Function` | Координаты |
| [`UO.LastTile`](Runtime-API-34-Tiles-and-Statics#api-uo-lasttile) | `Function` | Тайлы и статика |
| [`UO.Launch`](Runtime-API-24-Persistent-State#api-uo-launch) | `Command` | Постоянное состояние |
| [`UO.LClick`](Runtime-API-09-Client-Control#api-uo-lclick) | `Command` | Управление клиентом |
| [`UO.LDblClick`](Runtime-API-09-Client-Control#api-uo-ldblclick) | `Command` | Управление клиентом |
| [`UO.Life`](Runtime-API-38-Character-Stats#api-uo-life) | `Function` | Характеристики персонажа |
| [`UO.Light`](Runtime-API-24-Persistent-State#api-uo-light) | `Command` | Постоянное состояние |
| [`UO.LineCount`](Runtime-API-29-Items#api-uo-linecount) | `Function` | Предметы |
| [`UO.LineID`](Runtime-API-24-Persistent-State#api-uo-lineid) | `Function` | Постоянное состояние |
| [`UO.LineIndex`](Runtime-API-24-Persistent-State#api-uo-lineindex) | `Function` | Постоянное состояние |
| [`UO.LineMsgType`](Runtime-API-29-Items#api-uo-linemsgtype) | `Function` | Предметы |
| [`UO.LineName`](Runtime-API-24-Persistent-State#api-uo-linename) | `Function` | Постоянное состояние |
| [`UO.LineTextColor`](Runtime-API-40-Journal-Reading#api-uo-linetextcolor) | `Function` | Чтение журнала |
| [`UO.LineTextFont`](Runtime-API-40-Journal-Reading#api-uo-linetextfont) | `Function` | Чтение журнала |
| [`UO.LineTime`](Runtime-API-39-Time-and-Waiting#api-uo-linetime) | `Function` | Время и ожидание |
| [`UO.LineType`](Runtime-API-29-Items#api-uo-linetype) | `Function` | Предметы |
| [`UO.LoadHotkeys`](Runtime-API-36-Files#api-uo-loadhotkeys) | `Command` | Файлы |
| [`UO.LOSOptions`](Runtime-API-24-Persistent-State#api-uo-losoptions) | `Function` | Постоянное состояние |
| [`UO.LowJournal`](Runtime-API-40-Journal-Reading#api-uo-lowjournal) | `Function` | Чтение журнала |
| [`UO.Luck`](Runtime-API-38-Character-Stats#api-uo-luck) | `Function` | Характеристики персонажа |
| [`UO.MakeFakeItem`](Runtime-API-29-Items#api-uo-makefakeitem) | `Command` | Предметы |
| [`UO.Mana`](Runtime-API-38-Character-Stats#api-uo-mana) | `Function` | Характеристики персонажа |
| [`UO.MassMove`](Runtime-API-12-Movement-Commands#api-uo-massmove) | `Command` | Команды движения |
| [`UO.MassPriceMove`](Runtime-API-12-Movement-Commands#api-uo-masspricemove) | `Command` | Команды движения |
| [`UO.MaxHP`](Runtime-API-38-Character-Stats#api-uo-maxhp) | `Function` | Характеристики персонажа |
| [`UO.MaxLife`](Runtime-API-38-Character-Stats#api-uo-maxlife) | `Function` | Характеристики персонажа |
| [`UO.MaxMana`](Runtime-API-38-Character-Stats#api-uo-maxmana) | `Function` | Характеристики персонажа |
| [`UO.MaxStam`](Runtime-API-38-Character-Stats#api-uo-maxstam) | `Function` | Характеристики персонажа |
| [`UO.MaxStamina`](Runtime-API-38-Character-Stats#api-uo-maxstamina) | `Function` | Характеристики персонажа |
| [`UO.MaxWeight`](Runtime-API-38-Character-Stats#api-uo-maxweight) | `Function` | Характеристики персонажа |
| [`UO.MenuHookPresent`](Runtime-API-04-Gumps-and-Menus#api-uo-menuhookpresent) | `Function` | Гампы и меню |
| [`UO.MenuPresent`](Runtime-API-04-Gumps-and-Menus#api-uo-menupresent) | `Function` | Гампы и меню |
| [`UO.MFGI`](Runtime-API-24-Persistent-State#api-uo-mfgi) | `Command` | Постоянное состояние |
| [`UO.MobileCanBeRenamed`](Runtime-API-24-Persistent-State#api-uo-mobilecanberenamed) | `Function` | Постоянное состояние |
| [`UO.Morph`](Runtime-API-24-Persistent-State#api-uo-morph) | `Command` | Постоянное состояние |
| [`UO.Mount`](Runtime-API-41-Layers-and-Equipment#api-uo-mount) | `Command` | Слои и экипировка |
| [`UO.Move`](Runtime-API-12-Movement-Commands#api-uo-move) | `Function` | Команды движения |
| [`UO.moveBetweenTwoCorners`](Runtime-API-12-Movement-Commands#api-uo-movebetweentwocorners) | `Function` | Команды движения |
| [`UO.MoveBoat`](Runtime-API-12-Movement-Commands#api-uo-moveboat) | `Function` | Команды движения |
| [`UO.moveCheckStamina`](Runtime-API-19-Movement-Settings#api-uo-movecheckstamina) | `Function` | Настройки движения |
| [`UO.moveExitOnDisconnect`](Runtime-API-12-Movement-Commands#api-uo-moveexitondisconnect) | `Function` | Команды движения |
| [`UO.moveHeuristicMult`](Runtime-API-12-Movement-Commands#api-uo-moveheuristicmult) | `Function` | Команды движения |
| [`UO.MoveItem`](Runtime-API-12-Movement-Commands#api-uo-moveitem) | `Function` | Команды движения |
| [`UO.MoveItems`](Runtime-API-12-Movement-Commands#api-uo-moveitems) | `Function` | Команды движения |
| [`UO.MoveOff`](Runtime-API-12-Movement-Commands#api-uo-moveoff) | `Command` | Команды движения |
| [`UO.MoveOn`](Runtime-API-12-Movement-Commands#api-uo-moveon) | `Command` | Команды движения |
| [`UO.moveOpenDoor`](Runtime-API-19-Movement-Settings#api-uo-moveopendoor) | `Function` | Настройки движения |
| [`UO.MoverStop`](Runtime-API-12-Movement-Commands#api-uo-moverstop) | `Function` | Команды движения |
| [`UO.moveThroughCorner`](Runtime-API-19-Movement-Settings#api-uo-movethroughcorner) | `Function` | Настройки движения |
| [`UO.moveThroughNPC`](Runtime-API-19-Movement-Settings#api-uo-movethroughnpc) | `Function` | Настройки движения |
| [`UO.moveTurnCost`](Runtime-API-12-Movement-Commands#api-uo-moveturncost) | `Function` | Команды движения |
| [`UO.MoveXY`](Runtime-API-12-Movement-Commands#api-uo-movexy) | `Function` | Команды движения |
| [`UO.MoveXYZ`](Runtime-API-12-Movement-Commands#api-uo-movexyz) | `Function` | Команды движения |
| [`UO.Moving`](Runtime-API-08-Named-Parameters#api-uo-moving) | `Function` | Именованные параметры |
| [`UO.Msg`](Runtime-API-24-Persistent-State#api-uo-msg) | `Command` | Постоянное состояние |
| [`UO.Name`](Runtime-API-08-Named-Parameters#api-uo-name) | `Function` | Именованные параметры |
| [`UO.newMoveXY`](Runtime-API-25-Pathfinding#api-uo-newmovexy) | `Function` | Поиск маршрута |
| [`UO.Notoriety`](Runtime-API-31-Notoriety-and-Relations#api-uo-notoriety) | `Function` | Репутация и отношения |
| [`UO.NumGumpButton`](Runtime-API-04-Gumps-and-Menus#api-uo-numgumpbutton) | `Function` | Гампы и меню |
| [`UO.NumGumpCheckBox`](Runtime-API-04-Gumps-and-Menus#api-uo-numgumpcheckbox) | `Function` | Гампы и меню |
| [`UO.NumGumpRadiobutton`](Runtime-API-04-Gumps-and-Menus#api-uo-numgumpradiobutton) | `Function` | Гампы и меню |
| [`UO.NumGumpTextEntry`](Runtime-API-23-Client-Messages#api-uo-numgumptextentry) | `Function` | Сообщения клиента |
| [`UO.ObjAtLayer`](Runtime-API-20-Equipment-Operations#api-uo-objatlayer) | `Function` | Операции экипировки |
| [`UO.ObjAtLayerEx`](Runtime-API-20-Equipment-Operations#api-uo-objatlayerex) | `Function` | Операции экипировки |
| [`UO.Online`](Runtime-API-08-Named-Parameters#api-uo-online) | `Function` | Именованные параметры |
| [`UO.OpenContainer`](Runtime-API-13-Containers#api-uo-opencontainer) | `Command` | Контейнеры |
| [`UO.OpenDoor`](Runtime-API-24-Persistent-State#api-uo-opendoor) | `Command` | Постоянное состояние |
| [`UO.OpenIDE`](Runtime-API-39-Time-and-Waiting#api-uo-openide) | `Command` | Время и ожидание |
| [`UO.Paralysed`](Runtime-API-24-Persistent-State#api-uo-paralysed) | `Function` | Постоянное состояние |
| [`UO.Paralyzed`](Runtime-API-24-Persistent-State#api-uo-paralyzed) | `Function` | Постоянное состояние |
| [`UO.PartyAcceptInvite`](Runtime-API-24-Persistent-State#api-uo-partyacceptinvite) | `Function` | Постоянное состояние |
| [`UO.PartyCanLootMe`](Runtime-API-24-Persistent-State#api-uo-partycanlootme) | `Function` | Постоянное состояние |
| [`UO.PartyDeclineInvite`](Runtime-API-24-Persistent-State#api-uo-partydeclineinvite) | `Function` | Постоянное состояние |
| [`UO.PartyLeave`](Runtime-API-24-Persistent-State#api-uo-partyleave) | `Function` | Постоянное состояние |
| [`UO.PartyMembersList`](Runtime-API-33-Lists-and-Globals#api-uo-partymemberslist) | `Function` | Списки и глобальные значения |
| [`UO.PartyPrivateMessageTo`](Runtime-API-40-Journal-Reading#api-uo-partyprivatemessageto) | `Function` | Чтение журнала |
| [`UO.PartySay`](Runtime-API-17-World-Speech#api-uo-partysay) | `Function` | Речь в игровом мире |
| [`UO.PauseResumeScript`](Runtime-API-39-Time-and-Waiting#api-uo-pauseresumescript) | `Function` | Время и ожидание |
| [`UO.PetsCurrent`](Runtime-API-08-Named-Parameters#api-uo-petscurrent) | `Function` | Именованные параметры |
| [`UO.PetsMax`](Runtime-API-08-Named-Parameters#api-uo-petsmax) | `Function` | Именованные параметры |
| [`UO.PhysicalResist`](Runtime-API-21-Resistances#api-uo-physicalresist) | `Function` | Сопротивления |
| [`UO.Picking`](Runtime-API-24-Persistent-State#api-uo-picking) | `Function` | Постоянное состояние |
| [`UO.PlayWav`](Runtime-API-24-Persistent-State#api-uo-playwav) | `Function` | Постоянное состояние |
| [`UO.PMove`](Runtime-API-12-Movement-Commands#api-uo-pmove) | `Command` | Команды движения |
| [`UO.Poison`](Runtime-API-28-State-Flags#api-uo-poison) | `Command` | Флаги состояния |
| [`UO.Poisoned`](Runtime-API-28-State-Flags#api-uo-poisoned) | `Function` | Флаги состояния |
| [`UO.PoisonResist`](Runtime-API-21-Resistances#api-uo-poisonresist) | `Function` | Сопротивления |
| [`UO.PredictedDirection`](Runtime-API-12-Movement-Commands#api-uo-predicteddirection) | `Function` | Команды движения |
| [`UO.PredictedX`](Runtime-API-24-Persistent-State#api-uo-predictedx) | `Function` | Постоянное состояние |
| [`UO.PredictedY`](Runtime-API-24-Persistent-State#api-uo-predictedy) | `Function` | Постоянное состояние |
| [`UO.PredictedZ`](Runtime-API-24-Persistent-State#api-uo-predictedz) | `Function` | Постоянное состояние |
| [`UO.Press`](Runtime-API-24-Persistent-State#api-uo-press) | `Command` | Постоянное состояние |
| [`UO.Print`](Runtime-API-40-Journal-Reading#api-uo-print) | `Command` | Чтение журнала |
| [`UO.PrivateGetTile`](Runtime-API-34-Tiles-and-Statics#api-uo-privategettile) | `Function` | Тайлы и статика |
| [`UO.ProfileName`](Runtime-API-36-Files#api-uo-profilename) | `Function` | Файлы |
| [`UO.ProfileShardName`](Runtime-API-36-Files#api-uo-profileshardname) | `Function` | Файлы |
| [`UO.ProxyIP`](Runtime-API-24-Persistent-State#api-uo-proxyip) | `Function` | Постоянное состояние |
| [`UO.ProxyPort`](Runtime-API-24-Persistent-State#api-uo-proxyport) | `Function` | Постоянное состояние |
| [`UO.QuestRequest`](Runtime-API-24-Persistent-State#api-uo-questrequest) | `Function` | Постоянное состояние |
| [`UO.Race`](Runtime-API-07-Identification#api-uo-race) | `Function` | Идентификация |
| [`UO.Random`](Runtime-API-24-Persistent-State#api-uo-random) | `Function` | Постоянное состояние |
| [`UO.RClick`](Runtime-API-09-Client-Control#api-uo-rclick) | `Command` | Управление клиентом |
| [`UO.RDblClick`](Runtime-API-09-Client-Control#api-uo-rdblclick) | `Command` | Управление клиентом |
| [`UO.ReadStaticsXY`](Runtime-API-34-Tiles-and-Statics#api-uo-readstaticsxy) | `Function` | Тайлы и статика |
| [`UO.Recall`](Runtime-API-39-Time-and-Waiting#api-uo-recall) | `Command` | Время и ожидание |
| [`UO.ReceiveObjectName`](Runtime-API-29-Items#api-uo-receiveobjectname) | `Command` | Предметы |
| [`UO.RemoveEarrings`](Runtime-API-12-Movement-Commands#api-uo-removeearrings) | `Command` | Команды движения |
| [`UO.RemoveFigure`](Runtime-API-12-Movement-Commands#api-uo-removefigure) | `Function` | Команды движения |
| [`UO.RemoveFromParty`](Runtime-API-12-Movement-Commands#api-uo-removefromparty) | `Function` | Команды движения |
| [`UO.RemoveHat`](Runtime-API-12-Movement-Commands#api-uo-removehat) | `Command` | Команды движения |
| [`UO.RemoveNeckless`](Runtime-API-12-Movement-Commands#api-uo-removeneckless) | `Command` | Команды движения |
| [`UO.RemoveRing`](Runtime-API-12-Movement-Commands#api-uo-removering) | `Command` | Команды движения |
| [`UO.RemoveUserStatic`](Runtime-API-12-Movement-Commands#api-uo-removeuserstatic) | `Function` | Команды движения |
| [`UO.Rename`](Runtime-API-24-Persistent-State#api-uo-rename) | `Command` | Постоянное состояние |
| [`UO.RenameMobile`](Runtime-API-24-Persistent-State#api-uo-renamemobile) | `Function` | Постоянное состояние |
| [`UO.ReqProfile`](Runtime-API-36-Files#api-uo-reqprofile) | `Command` | Файлы |
| [`UO.RequestContextMenu`](Runtime-API-23-Client-Messages#api-uo-requestcontextmenu) | `Function` | Сообщения клиента |
| [`UO.RequestStats`](Runtime-API-24-Persistent-State#api-uo-requeststats) | `Function` | Постоянное состояние |
| [`UO.ReqVirtuesGump`](Runtime-API-04-Gumps-and-Menus#api-uo-reqvirtuesgump) | `Function` | Гампы и меню |
| [`UO.Resend`](Runtime-API-24-Persistent-State#api-uo-resend) | `Command` | Постоянное состояние |
| [`UO.ResetProfile`](Runtime-API-36-Files#api-uo-resetprofile) | `Command` | Файлы |
| [`UO.ResistCold`](Runtime-API-21-Resistances#api-uo-resistcold) | `Function` | Сопротивления |
| [`UO.ResistEnergy`](Runtime-API-21-Resistances#api-uo-resistenergy) | `Function` | Сопротивления |
| [`UO.ResistFire`](Runtime-API-21-Resistances#api-uo-resistfire) | `Function` | Сопротивления |
| [`UO.ResistPhysical`](Runtime-API-21-Resistances#api-uo-resistphysical) | `Function` | Сопротивления |
| [`UO.ResistPoison`](Runtime-API-21-Resistances#api-uo-resistpoison) | `Function` | Сопротивления |
| [`UO.Salute`](Runtime-API-24-Persistent-State#api-uo-salute) | `Function` | Постоянное состояние |
| [`UO.SaveConfig`](Runtime-API-36-Files#api-uo-saveconfig) | `Command` | Файлы |
| [`UO.SaveHotkeys`](Runtime-API-36-Files#api-uo-savehotkeys) | `Command` | Файлы |
| [`UO.Say`](Runtime-API-17-World-Speech#api-uo-say) | `Command` | Речь в игровом мире |
| [`UO.SayU`](Runtime-API-40-Journal-Reading#api-uo-sayu) | `Command` | Чтение журнала |
| [`UO.ScanInt`](Runtime-API-24-Persistent-State#api-uo-scanint) | `Function` | Постоянное состояние |
| [`UO.SelectGump`](Runtime-API-04-Gumps-and-Menus#api-uo-selectgump) | `Command` | Гампы и меню |
| [`UO.SelectIgnoreList`](Runtime-API-37-Search-Filters#api-uo-selectignorelist) | `Command` | Фильтры поиска |
| [`UO.Self`](Runtime-API-08-Named-Parameters#api-uo-self) | `Function` | Именованные параметры |
| [`UO.Sell`](Runtime-API-41-Layers-and-Equipment#api-uo-sell) | `Command` | Слои и экипировка |
| [`UO.SendGumpSelect`](Runtime-API-04-Gumps-and-Menus#api-uo-sendgumpselect) | `Command` | Гампы и меню |
| [`UO.SendShopReply`](Runtime-API-35-Trade-and-Vendors#api-uo-sendshopreply) | `Command` | Торговля и продавцы |
| [`UO.ServerPrint`](Runtime-API-40-Journal-Reading#api-uo-serverprint) | `Command` | Чтение журнала |
| [`UO.Set`](Runtime-API-24-Persistent-State#api-uo-set) | `Command` | Постоянное состояние |
| [`UO.SetARExtParams`](Runtime-API-24-Persistent-State#api-uo-setarextparams) | `Function` | Постоянное состояние |
| [`UO.SetArm`](Runtime-API-24-Persistent-State#api-uo-setarm) | `Command` | Постоянное состояние |
| [`UO.SetARStatus`](Runtime-API-38-Character-Stats#api-uo-setarstatus) | `Function` | Характеристики персонажа |
| [`UO.SetAutoBuyDelay`](Runtime-API-24-Persistent-State#api-uo-setautobuydelay) | `Function` | Постоянное состояние |
| [`UO.SetAutoSellDelay`](Runtime-API-24-Persistent-State#api-uo-setautoselldelay) | `Function` | Постоянное состояние |
| [`UO.SetBadLocation`](Runtime-API-24-Persistent-State#api-uo-setbadlocation) | `Function` | Постоянное состояние |
| [`UO.SetBadObject`](Runtime-API-29-Items#api-uo-setbadobject) | `Function` | Предметы |
| [`UO.SetCatchBag`](Runtime-API-24-Persistent-State#api-uo-setcatchbag) | `Command` | Постоянное состояние |
| [`UO.SetContextMenuHook`](Runtime-API-23-Client-Messages#api-uo-setcontextmenuhook) | `Function` | Сообщения клиента |
| [`UO.SetDefault`](Runtime-API-24-Persistent-State#api-uo-setdefault) | `Command` | Постоянное состояние |
| [`UO.SetDress`](Runtime-API-20-Equipment-Operations#api-uo-setdress) | `Command` | Операции экипировки |
| [`UO.SetDressSpeed`](Runtime-API-20-Equipment-Operations#api-uo-setdressspeed) | `Command` | Операции экипировки |
| [`UO.SetEasyUO`](Runtime-API-24-Persistent-State#api-uo-seteasyuo) | `Command` | Постоянное состояние |
| [`UO.SetEvent`](Runtime-API-24-Persistent-State#api-uo-setevent) | `Command` | Постоянное состояние |
| [`UO.SetEventProc`](Runtime-API-24-Persistent-State#api-uo-seteventproc) | `Function` | Постоянное состояние |
| [`UO.SetGlobal`](Runtime-API-33-Lists-and-Globals#api-uo-setglobal) | `Function` | Списки и глобальные значения |
| [`UO.SetGump`](Runtime-API-04-Gumps-and-Menus#api-uo-setgump) | `Command` | Гампы и меню |
| [`UO.SetJournalLine`](Runtime-API-40-Journal-Reading#api-uo-setjournalline) | `Function` | Чтение журнала |
| [`UO.SetMulPath`](Runtime-API-25-Pathfinding#api-uo-setmulpath) | `Command` | Поиск маршрута |
| [`UO.SetPauseScriptOnDisconnectStatus`](Runtime-API-38-Character-Stats#api-uo-setpausescriptondisconnectstatus) | `Function` | Характеристики персонажа |
| [`UO.SetRec`](Runtime-API-24-Persistent-State#api-uo-setrec) | `Command` | Постоянное состояние |
| [`UO.SetReceivingContainer`](Runtime-API-13-Containers#api-uo-setreceivingcontainer) | `Command` | Контейнеры |
| [`UO.SetRunMountTimer`](Runtime-API-39-Time-and-Waiting#api-uo-setrunmounttimer) | `Function` | Время и ожидание |
| [`UO.SetRunUnmountTimer`](Runtime-API-39-Time-and-Waiting#api-uo-setrununmounttimer) | `Function` | Время и ожидание |
| [`UO.SetScriptName`](Runtime-API-39-Time-and-Waiting#api-uo-setscriptname) | `Function` | Время и ожидание |
| [`UO.SetSeason`](Runtime-API-24-Persistent-State#api-uo-setseason) | `Command` | Постоянное состояние |
| [`UO.SetShowZ`](Runtime-API-24-Persistent-State#api-uo-setshowz) | `Command` | Постоянное состояние |
| [`UO.SetSilentMode`](Runtime-API-24-Persistent-State#api-uo-setsilentmode) | `Function` | Постоянное состояние |
| [`UO.SetSkillLockState`](Runtime-API-18-Skills#api-uo-setskilllockstate) | `Function` | Навыки |
| [`UO.SetStatLockState`](Runtime-API-24-Persistent-State#api-uo-setstatlockstate) | `Function` | Постоянное состояние |
| [`UO.SetStatState`](Runtime-API-24-Persistent-State#api-uo-setstatstate) | `Function` | Постоянное состояние |
| [`UO.SetWalkMountTimer`](Runtime-API-19-Movement-Settings#api-uo-setwalkmounttimer) | `Function` | Настройки движения |
| [`UO.SetWalkUnmountTimer`](Runtime-API-19-Movement-Settings#api-uo-setwalkunmounttimer) | `Function` | Настройки движения |
| [`UO.SetWarMode`](Runtime-API-01-Combat-and-Abilities#api-uo-setwarmode) | `Function` | Бой и способности |
| [`UO.Sex`](Runtime-API-07-Identification#api-uo-sex) | `Function` | Идентификация |
| [`UO.ShardName`](Runtime-API-24-Persistent-State#api-uo-shardname) | `Function` | Постоянное состояние |
| [`UO.ShardPath`](Runtime-API-25-Pathfinding#api-uo-shardpath) | `Function` | Поиск маршрута |
| [`UO.Shop`](Runtime-API-35-Trade-and-Vendors#api-uo-shop) | `Command` | Торговля и продавцы |
| [`UO.ShowJournal`](Runtime-API-40-Journal-Reading#api-uo-showjournal) | `Command` | Чтение журнала |
| [`UO.ShutdownWindows`](Runtime-API-24-Persistent-State#api-uo-shutdownwindows) | `Command` | Постоянное состояние |
| [`UO.SkillLockState`](Runtime-API-18-Skills#api-uo-skilllockstate) | `Function` | Навыки |
| [`UO.SkillVal`](Runtime-API-18-Skills#api-uo-skillval) | `Function` | Навыки |
| [`UO.Snap`](Runtime-API-24-Persistent-State#api-uo-snap) | `Command` | Постоянное состояние |
| [`UO.Snoop`](Runtime-API-24-Persistent-State#api-uo-snoop) | `Command` | Постоянное состояние |
| [`UO.Sound`](Runtime-API-24-Persistent-State#api-uo-sound) | `Command` | Постоянное состояние |
| [`UO.Specmove`](Runtime-API-12-Movement-Commands#api-uo-specmove) | `Command` | Команды движения |
| [`UO.Stam`](Runtime-API-38-Character-Stats#api-uo-stam) | `Function` | Характеристики персонажа |
| [`UO.Stamina`](Runtime-API-38-Character-Stats#api-uo-stamina) | `Function` | Характеристики персонажа |
| [`UO.StartScript`](Runtime-API-39-Time-and-Waiting#api-uo-startscript) | `Function` | Время и ожидание |
| [`UO.StealthCnt`](Runtime-API-24-Persistent-State#api-uo-stealthcnt) | `Function` | Постоянное состояние |
| [`UO.StealthInfo`](Runtime-API-24-Persistent-State#api-uo-stealthinfo) | `Function` | Постоянное состояние |
| [`UO.StealthPath`](Runtime-API-25-Pathfinding#api-uo-stealthpath) | `Function` | Поиск маршрута |
| [`UO.StealthProfilePath`](Runtime-API-25-Pathfinding#api-uo-stealthprofilepath) | `Function` | Поиск маршрута |
| [`UO.Step`](Runtime-API-12-Movement-Commands#api-uo-step) | `Function` | Команды движения |
| [`UO.StepQ`](Runtime-API-12-Movement-Commands#api-uo-stepq) | `Function` | Команды движения |
| [`UO.StopAllScripts`](Runtime-API-39-Time-and-Waiting#api-uo-stopallscripts) | `Function` | Время и ожидание |
| [`UO.StopBoat`](Runtime-API-12-Movement-Commands#api-uo-stopboat) | `Function` | Команды движения |
| [`UO.StopScript`](Runtime-API-39-Time-and-Waiting#api-uo-stopscript) | `Function` | Время и ожидание |
| [`UO.Str`](Runtime-API-24-Persistent-State#api-uo-str) | `Function` | Постоянное состояние |
| [`UO.Strength`](Runtime-API-38-Character-Stats#api-uo-strength) | `Function` | Характеристики персонажа |
| [`UO.SubExists`](Runtime-API-39-Time-and-Waiting#api-uo-subexists) | `Function` | Время и ожидание |
| [`UO.Target`](Runtime-API-30-Targeting#api-uo-target) | `Command` | Прицел и цели |
| [`UO.TargetByResource`](Runtime-API-30-Targeting#api-uo-targetbyresource) | `Function` | Прицел и цели |
| [`UO.TargetID`](Runtime-API-30-Targeting#api-uo-targetid) | `Function` | Прицел и цели |
| [`UO.Targeting`](Runtime-API-30-Targeting#api-uo-targeting) | `Function` | Прицел и цели |
| [`UO.TargetPresent`](Runtime-API-30-Targeting#api-uo-targetpresent) | `Function` | Прицел и цели |
| [`UO.TargetToObject`](Runtime-API-30-Targeting#api-uo-targettoobject) | `Function` | Прицел и цели |
| [`UO.TargetToTile`](Runtime-API-30-Targeting#api-uo-targettotile) | `Function` | Прицел и цели |
| [`UO.TargetToXYZ`](Runtime-API-30-Targeting#api-uo-targettoxyz) | `Function` | Прицел и цели |
| [`UO.Terminate`](Runtime-API-39-Time-and-Waiting#api-uo-terminate) | `Command` | Время и ожидание |
| [`UO.TextClear`](Runtime-API-23-Client-Messages#api-uo-textclear) | `Command` | Сообщения клиента |
| [`UO.TextClose`](Runtime-API-23-Client-Messages#api-uo-textclose) | `Command` | Сообщения клиента |
| [`UO.TextOpen`](Runtime-API-23-Client-Messages#api-uo-textopen) | `Command` | Сообщения клиента |
| [`UO.TextPrint`](Runtime-API-40-Journal-Reading#api-uo-textprint) | `Command` | Чтение журнала |
| [`UO.TicksAnim`](Runtime-API-24-Persistent-State#api-uo-ticksanim) | `Function` | Постоянное состояние |
| [`UO.TicksDead`](Runtime-API-28-State-Flags#api-uo-ticksdead) | `Function` | Флаги состояния |
| [`UO.TicksSkill`](Runtime-API-18-Skills#api-uo-ticksskill) | `Function` | Навыки |
| [`UO.TicksSpell`](Runtime-API-11-Casting-Commands#api-uo-ticksspell) | `Function` | Команды каста |
| [`UO.TicksTarget`](Runtime-API-30-Targeting#api-uo-tickstarget) | `Function` | Прицел и цели |
| [`UO.TicksUse`](Runtime-API-24-Persistent-State#api-uo-ticksuse) | `Function` | Постоянное состояние |
| [`UO.Time`](Runtime-API-39-Time-and-Waiting#api-uo-time) | `Function` | Время и ожидание |
| [`UO.Timer`](Runtime-API-39-Time-and-Waiting#api-uo-timer) | `Function` | Время и ожидание |
| [`UO.ToggleFly`](Runtime-API-24-Persistent-State#api-uo-togglefly) | `Function` | Постоянное состояние |
| [`UO.Track`](Runtime-API-25-Pathfinding#api-uo-track) | `Command` | Поиск маршрута |
| [`UO.TradeCheck`](Runtime-API-35-Trade-and-Vendors#api-uo-tradecheck) | `Function` | Торговля и продавцы |
| [`UO.TradeContainer`](Runtime-API-35-Trade-and-Vendors#api-uo-tradecontainer) | `Function` | Торговля и продавцы |
| [`UO.TradeCount`](Runtime-API-35-Trade-and-Vendors#api-uo-tradecount) | `Function` | Торговля и продавцы |
| [`UO.TradeName`](Runtime-API-35-Trade-and-Vendors#api-uo-tradename) | `Function` | Торговля и продавцы |
| [`UO.TradeOpponent`](Runtime-API-35-Trade-and-Vendors#api-uo-tradeopponent) | `Function` | Торговля и продавцы |
| [`UO.Undress`](Runtime-API-20-Equipment-Operations#api-uo-undress) | `Function` | Операции экипировки |
| [`UO.Unequip`](Runtime-API-20-Equipment-Operations#api-uo-unequip) | `Function` | Операции экипировки |
| [`UO.UnequipItems`](Runtime-API-20-Equipment-Operations#api-uo-unequipitems) | `Function` | Операции экипировки |
| [`UO.UnsetArm`](Runtime-API-24-Persistent-State#api-uo-unsetarm) | `Command` | Постоянное состояние |
| [`UO.UnsetCatchBag`](Runtime-API-24-Persistent-State#api-uo-unsetcatchbag) | `Command` | Постоянное состояние |
| [`UO.UnsetDress`](Runtime-API-20-Equipment-Operations#api-uo-unsetdress) | `Command` | Операции экипировки |
| [`UO.UnsetReceivingContainer`](Runtime-API-13-Containers#api-uo-unsetreceivingcontainer) | `Command` | Контейнеры |
| [`UO.UOAMessage`](Runtime-API-40-Journal-Reading#api-uo-uoamessage) | `Command` | Чтение журнала |
| [`UO.UOSay`](Runtime-API-17-World-Speech#api-uo-uosay) | `Function` | Речь в игровом мире |
| [`UO.UOSayColor`](Runtime-API-40-Journal-Reading#api-uo-uosaycolor) | `Function` | Чтение журнала |
| [`UO.UpdateFigure`](Runtime-API-39-Time-and-Waiting#api-uo-updatefigure) | `Function` | Время и ожидание |
| [`UO.UpdateObject`](Runtime-API-10-Script-Control#api-uo-updateobject) | `Command` | Управление скриптом |
| [`UO.UseAbility`](Runtime-API-06-Weapon-Abilities#api-uo-useability) | `Function` | Способности оружия |
| [`UO.UseFromGround`](Runtime-API-24-Persistent-State#api-uo-usefromground) | `Function` | Постоянное состояние |
| [`UO.UseItemOnMobile`](Runtime-API-02-Item-Use#api-uo-useitemonmobile) | `Function` | Использование предметов |
| [`UO.UseObject`](Runtime-API-02-Item-Use#api-uo-useobject) | `Function` | Использование предметов |
| [`UO.UseOtherPaperdollScroll`](Runtime-API-24-Persistent-State#api-uo-useotherpaperdollscroll) | `Function` | Постоянное состояние |
| [`UO.UsePrimaryAbility`](Runtime-API-06-Weapon-Abilities#api-uo-useprimaryability) | `Function` | Способности оружия |
| [`UO.UseProxy`](Runtime-API-24-Persistent-State#api-uo-useproxy) | `Function` | Постоянное состояние |
| [`UO.UseRec`](Runtime-API-24-Persistent-State#api-uo-userec) | `Command` | Постоянное состояние |
| [`UO.UserObject`](Runtime-API-05-Stored-Objects#api-uo-userobject) | `Command` | Сохранённые объекты |
| [`UO.UserStaticExists`](Runtime-API-34-Tiles-and-Statics#api-uo-userstaticexists) | `Function` | Тайлы и статика |
| [`UO.UseSecondaryAbility`](Runtime-API-06-Weapon-Abilities#api-uo-usesecondaryability) | `Function` | Способности оружия |
| [`UO.UseSelfPaperdollScroll`](Runtime-API-24-Persistent-State#api-uo-useselfpaperdollscroll) | `Function` | Постоянное состояние |
| [`UO.UseSkill`](Runtime-API-18-Skills#api-uo-useskill) | `Function` | Навыки |
| [`UO.UseType`](Runtime-API-02-Item-Use#api-uo-usetype) | `Function` | Использование предметов |
| [`UO.UseVirtue`](Runtime-API-24-Persistent-State#api-uo-usevirtue) | `Function` | Постоянное состояние |
| [`UO.UseWorldObject`](Runtime-API-32-World-and-Client#api-uo-useworldobject) | `Command` | Мир и клиент |
| [`UO.VendorMenu`](Runtime-API-35-Trade-and-Vendors#api-uo-vendormenu) | `Command` | Торговля и продавцы |
| [`UO.Version`](Runtime-API-24-Persistent-State#api-uo-version) | `Command` | Постоянное состояние |
| [`UO.Wait`](Runtime-API-39-Time-and-Waiting#api-uo-wait) | `Function` | Время и ожидание |
| [`UO.WaitForClientTargetResponse`](Runtime-API-30-Targeting#api-uo-waitforclienttargetresponse) | `Function` | Прицел и цели |
| [`UO.WaitForTarget`](Runtime-API-30-Targeting#api-uo-waitfortarget) | `Function` | Прицел и цели |
| [`UO.WaitGump`](Runtime-API-04-Gumps-and-Menus#api-uo-waitgump) | `Function` | Гампы и меню |
| [`UO.WaitGumpCheck`](Runtime-API-04-Gumps-and-Menus#api-uo-waitgumpcheck) | `Command` | Гампы и меню |
| [`UO.WaitGumpEntry`](Runtime-API-04-Gumps-and-Menus#api-uo-waitgumpentry) | `Command` | Гампы и меню |
| [`UO.Waiting`](Runtime-API-39-Time-and-Waiting#api-uo-waiting) | `Function` | Время и ожидание |
| [`UO.WaitingForJournalText`](Runtime-API-40-Journal-Reading#api-uo-waitingforjournaltext) | `Command` | Чтение журнала |
| [`UO.WaitingForMenu`](Runtime-API-04-Gumps-and-Menus#api-uo-waitingformenu) | `Command` | Гампы и меню |
| [`UO.WaitingMenu`](Runtime-API-04-Gumps-and-Menus#api-uo-waitingmenu) | `Function` | Гампы и меню |
| [`UO.WaitJournalLine`](Runtime-API-40-Journal-Reading#api-uo-waitjournalline) | `Function` | Чтение журнала |
| [`UO.WaitJournalLineSystem`](Runtime-API-40-Journal-Reading#api-uo-waitjournallinesystem) | `Function` | Чтение журнала |
| [`UO.WaitMenu`](Runtime-API-04-Gumps-and-Menus#api-uo-waitmenu) | `Command` | Гампы и меню |
| [`UO.WaitTargetGround`](Runtime-API-30-Targeting#api-uo-waittargetground) | `Command` | Прицел и цели |
| [`UO.WaitTargetLast`](Runtime-API-30-Targeting#api-uo-waittargetlast) | `Command` | Прицел и цели |
| [`UO.WaitTargetObject`](Runtime-API-30-Targeting#api-uo-waittargetobject) | `Command` | Прицел и цели |
| [`UO.WaitTargetObjectType`](Runtime-API-30-Targeting#api-uo-waittargetobjecttype) | `Command` | Прицел и цели |
| [`UO.WaitTargetSelf`](Runtime-API-30-Targeting#api-uo-waittargetself) | `Command` | Прицел и цели |
| [`UO.WaitTargetTile`](Runtime-API-30-Targeting#api-uo-waittargettile) | `Command` | Прицел и цели |
| [`UO.WaitTargetType`](Runtime-API-30-Targeting#api-uo-waittargettype) | `Command` | Прицел и цели |
| [`UO.WaitTargetXYZ`](Runtime-API-14-Coordinates#api-uo-waittargetxyz) | `Function` | Координаты |
| [`UO.WaitTextEntry`](Runtime-API-23-Client-Messages#api-uo-waittextentry) | `Function` | Сообщения клиента |
| [`UO.WarMode`](Runtime-API-01-Combat-and-Abilities#api-uo-warmode) | `Command` | Бой и способности |
| [`UO.WarTargetID`](Runtime-API-01-Combat-and-Abilities#api-uo-wartargetid) | `Function` | Бой и способности |
| [`UO.WearItem`](Runtime-API-20-Equipment-Operations#api-uo-wearitem) | `Function` | Операции экипировки |
| [`UO.Weight`](Runtime-API-38-Character-Stats#api-uo-weight) | `Function` | Характеристики персонажа |
| [`UO.WorldNum`](Runtime-API-08-Named-Parameters#api-uo-worldnum) | `Function` | Именованные параметры |
| [`UO.X`](Runtime-API-08-Named-Parameters#api-uo-x) | `Function` | Именованные параметры |
| [`UO.Y`](Runtime-API-08-Named-Parameters#api-uo-y) | `Function` | Именованные параметры |
| [`UO.Z`](Runtime-API-08-Named-Parameters#api-uo-z) | `Function` | Именованные параметры |
| [`val`](Runtime-API-24-Persistent-State#api-val) | `Function` | Постоянное состояние |
| [`Waist`](Runtime-API-41-Layers-and-Equipment#api-waist) | `Constant` | Слои и экипировка |
| [`wait`](Runtime-API-39-Time-and-Waiting#api-wait) | `Command` | Время и ожидание |
| [`Weight`](Runtime-API-38-Character-Stats#api-weight) | `Function` | Характеристики персонажа |
| [`west`](Runtime-API-08-Named-Parameters#api-west) | `Property` | Именованные параметры |
| [`WorldNum`](Runtime-API-08-Named-Parameters#api-worldnum) | `Function` | Именованные параметры |
| [`X`](Runtime-API-08-Named-Parameters#api-x) | `Function` | Именованные параметры |
| [`Y`](Runtime-API-08-Named-Parameters#api-y) | `Function` | Именованные параметры |
| [`Z`](Runtime-API-08-Named-Parameters#api-z) | `Function` | Именованные параметры |

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Yoko Runtime и IDE](Yoko-Injection-Runtime)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Полный Runtime API](Runtime-API-Manual)
- [Сборка и тестирование](Build-from-Source)
- [Устранение неполадок](Troubleshooting)
- [Языки](Languages)

**Age of Power:**
- [Обзор](Age-of-Power)
- [Команды сервера](Age-of-Power-Console-Commands)
- [Квесты](Age-of-Power-Quests)
- [Крафт](Age-of-Power-Crafting)
- [Ресурсы](Age-of-Power-Resources)
- [Каталог предметов](Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
