[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Runtime API — Характеристики персонажа

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-armor"></a>
### [UO.Armor](RU-UO-Topic-character#uo-armor)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](RU-UO-Topic-client-ui#uo-charprint)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](RU-UO-Topic-client-ui#uo-clientmarkchar)

[Client UI](RU-UO-Topic-client-ui)

Обновляет клиентскую сохранённую цель: actionIndex=1 — LastTarget, 2 — LastAttack, 3 — обе. Другие значения сообщают об ошибке. Само обновление метки не атакует и не отвечает на серверный target.

<a id="api-uo-dex"></a>
### [UO.Dex](RU-UO-Topic-character#uo-dex)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](RU-UO-Topic-character#uo-dexterity)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](RU-UO-Topic-character#uo-getarmor)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](RU-UO-Topic-character#uo-getarstatus)

[Персонаж](RU-UO-Topic-character)

Возвращает статус автопереподключения для текущего персонажа: true — включено, false — выключено.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](RU-UO-Topic-client-connection#uo-getcharslistforshard)

[Клиент и подключение](RU-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](RU-UO-Topic-character#uo-getdexterity)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](RU-UO-Topic-character-Part-2#uo-gethp)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](RU-UO-Topic-character-Part-2#uo-getintelligence)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](RU-UO-Topic-character-Part-2#uo-getlife)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](RU-UO-Topic-character-Part-2#uo-getluck)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getmana"></a>
### [UO.GetMana](RU-UO-Topic-character-Part-2#uo-getmana)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](RU-UO-Topic-character-Part-2#uo-getmaxhp)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](RU-UO-Topic-character-Part-2#uo-getmaxlife)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](RU-UO-Topic-character-Part-2#uo-getmaxmana)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](RU-UO-Topic-character-Part-2#uo-getmaxstam)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](RU-UO-Topic-character-Part-2#uo-getmaxstamina)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](RU-UO-Topic-character-Part-2#uo-getmaxweight)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](RU-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](RU-UO-Topic-character-Part-3#uo-getstam)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](RU-UO-Topic-character-Part-3#uo-getstamina)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](RU-UO-Topic-character-Part-3#uo-getstatus)

[Персонаж](RU-UO-Topic-character)

p>Посылает запрос о состоянии существа.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](RU-UO-Topic-character-Part-3#uo-getstrength)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](RU-UO-Topic-character-Part-3#uo-getweight)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](RU-UO-Topic-character-Part-3#uo-hp)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](RU-UO-Topic-character-Part-3#uo-intelligence)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](RU-UO-Topic-mobiles#uo-isnpc)

[Персонажи и существа](RU-UO-Topic-mobiles)

Возвращает true , если указанный объект является мобайлом (NPC или персонаж игрока), иначе false .

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](RU-UO-Topic-character-Part-3#uo-laststatusx)

[Персонаж](RU-UO-Topic-character)

Возвращает игровую координату X объекта, сохранённого как LastStatus. Это не координата окна статуса на экране.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](RU-UO-Topic-character-Part-3#uo-laststatusy)

[Персонаж](RU-UO-Topic-character)

Возвращает игровую координату Y объекта LastStatus; не положение окна статуса.

<a id="api-uo-life"></a>
### [UO.Life](RU-UO-Topic-character-Part-3#uo-life)

[Персонаж](RU-UO-Topic-character)

Фактически это вызов GetHP с параметром Self .

<a id="api-uo-luck"></a>
### [UO.Luck](RU-UO-Topic-character-Part-3#uo-luck)

[Персонаж](RU-UO-Topic-character)

Возвращает текущее значение Удачи (Luck) персонажа (из расширенной информации о статусе).

<a id="api-uo-mana"></a>
### [UO.Mana](RU-UO-Topic-character-Part-3#uo-mana)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](RU-UO-Topic-character-Part-3#uo-maxhp)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](RU-UO-Topic-character-Part-3#uo-maxlife)

[Персонаж](RU-UO-Topic-character)

мобайлов, use GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](RU-UO-Topic-character-Part-3#uo-maxmana)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](RU-UO-Topic-character-Part-3#uo-maxstam)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](RU-UO-Topic-character-Part-4#uo-maxstamina)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](RU-UO-Topic-character-Part-4#uo-maxweight)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](RU-UO-Topic-character-Part-4#uo-setarstatus)

[Персонаж](RU-UO-Topic-character)

Включает или отключает автоматическое переподключение для текущего персонажа.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](RU-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus)

[Сценарии и среда выполнения](RU-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](RU-UO-Topic-character-Part-4#uo-stam)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](RU-UO-Topic-character-Part-4#uo-stamina)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](RU-UO-Topic-character-Part-4#uo-strength)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](RU-UO-Topic-character-Part-5#uo-weight)

[Персонаж](RU-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
