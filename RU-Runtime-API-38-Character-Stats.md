[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Runtime API — Характеристики персонажа

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-armor"></a>
### [UO.Armor](RU-API-UO-Armor)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](RU-API-UO-CharPrint)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](RU-API-UO-ClientMarkChar)

[Client UI](RU-UO-Topic-client-ui)

Обновляет клиентскую сохранённую цель: actionIndex=1 — LastTarget, 2 — LastAttack, 3 — обе. Другие значения сообщают об ошибке. Само обновление метки не атакует и не отвечает на серверный target.

<a id="api-uo-dex"></a>
### [UO.Dex](RU-API-UO-Dex)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](RU-API-UO-Dexterity)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](RU-API-UO-GetArmor)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](RU-API-UO-GetARStatus)

[Персонаж](RU-UO-Topic-character)

Возвращает статус автопереподключения для текущего персонажа: true — включено, false — выключено.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](RU-API-UO-GetCharsListForShard)

[Клиент и подключение](RU-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](RU-API-UO-GetDexterity)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](RU-API-UO-GetHP)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](RU-API-UO-GetIntelligence)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](RU-API-UO-GetLife)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](RU-API-UO-GetLuck)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getmana"></a>
### [UO.GetMana](RU-API-UO-GetMana)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](RU-API-UO-GetMaxHP)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](RU-API-UO-GetMaxLife)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](RU-API-UO-GetMaxMana)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](RU-API-UO-GetMaxStam)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](RU-API-UO-GetMaxStamina)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](RU-API-UO-GetMaxWeight)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](RU-API-UO-GetPauseScriptOnDisconnectStatus)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](RU-API-UO-GetStam)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](RU-API-UO-GetStamina)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](RU-API-UO-GetStatus)

[Персонаж](RU-UO-Topic-character)

p>Посылает запрос о состоянии существа.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](RU-API-UO-GetStrength)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](RU-API-UO-GetWeight)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](RU-API-UO-HP)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](RU-API-UO-Intelligence)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](RU-API-UO-IsNpc)

[Персонажи и существа](RU-UO-Topic-mobiles)

Возвращает true , если указанный объект является мобайлом (NPC или персонаж игрока), иначе false .

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](RU-API-UO-LastStatusX)

[Персонаж](RU-UO-Topic-character)

Возвращает игровую координату X объекта, сохранённого как LastStatus. Это не координата окна статуса на экране.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](RU-API-UO-LastStatusY)

[Персонаж](RU-UO-Topic-character)

Возвращает игровую координату Y объекта LastStatus; не положение окна статуса.

<a id="api-uo-life"></a>
### [UO.Life](RU-API-UO-Life)

[Персонаж](RU-UO-Topic-character)

Фактически это вызов GetHP с параметром Self .

<a id="api-uo-luck"></a>
### [UO.Luck](RU-API-UO-Luck)

[Персонаж](RU-UO-Topic-character)

Возвращает текущее значение Удачи (Luck) персонажа (из расширенной информации о статусе).

<a id="api-uo-mana"></a>
### [UO.Mana](RU-API-UO-Mana)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](RU-API-UO-MaxHP)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](RU-API-UO-MaxLife)

[Персонаж](RU-UO-Topic-character)

мобайлов, use GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](RU-API-UO-MaxMana)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](RU-API-UO-MaxStam)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](RU-API-UO-MaxStamina)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](RU-API-UO-MaxWeight)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](RU-API-UO-SetARStatus)

[Персонаж](RU-UO-Topic-character)

Включает или отключает автоматическое переподключение для текущего персонажа.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](RU-API-UO-SetPauseScriptOnDisconnectStatus)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](RU-API-UO-Stam)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](RU-API-UO-Stamina)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](RU-API-UO-Strength)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](RU-API-UO-Weight)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
