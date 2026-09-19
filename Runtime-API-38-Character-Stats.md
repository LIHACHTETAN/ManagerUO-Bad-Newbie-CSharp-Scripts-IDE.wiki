# Runtime API — Характеристики персонажа

**Символов: 46**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-armor"></a>
### [UO.Armor](API-UO-Armor)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](API-UO-CharPrint)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](API-UO-ClientMarkChar)

[Client UI](UO-Topic-client-ui)

Обновляет клиентскую сохранённую цель: actionIndex=1 — LastTarget, 2 — LastAttack, 3 — обе. Другие значения сообщают об ошибке. Само обновление метки не атакует и не отвечает на серверный target.

<a id="api-uo-dex"></a>
### [UO.Dex](API-UO-Dex)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](API-UO-Dexterity)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](API-UO-GetArmor)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](API-UO-GetARStatus)

[Character](UO-Topic-character)

Возвращает статус автопереподключения для текущего персонажа: True — включено, False — выключено.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](API-UO-GetCharsListForShard)

[Client & Connection](UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](API-UO-GetDexterity)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](API-UO-GetHP)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](API-UO-GetIntelligence)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](API-UO-GetLife)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](API-UO-GetLuck)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getmana"></a>
### [UO.GetMana](API-UO-GetMana)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](API-UO-GetMaxHP)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](API-UO-GetMaxLife)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](API-UO-GetMaxMana)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](API-UO-GetMaxStam)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](API-UO-GetMaxStamina)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](API-UO-GetMaxWeight)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](API-UO-GetPauseScriptOnDisconnectStatus)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](API-UO-GetStam)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](API-UO-GetStamina)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](API-UO-GetStatus)

[Character](UO-Topic-character)

p>Посылает запрос о состоянии существа.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](API-UO-GetStrength)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](API-UO-GetWeight)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](API-UO-HP)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](API-UO-Intelligence)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](API-UO-IsNpc)

[Mobiles](UO-Topic-mobiles)

Возвращает True , если указанный объект является мобайлом (NPC или персонаж игрока), иначе False .

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](API-UO-LastStatusX)

[Character](UO-Topic-character)

Возвращает игровую координату X объекта, сохранённого как LastStatus. Это не координата окна статуса на экране.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](API-UO-LastStatusY)

[Character](UO-Topic-character)

Возвращает игровую координату Y объекта LastStatus; не положение окна статуса.

<a id="api-uo-life"></a>
### [UO.Life](API-UO-Life)

[Character](UO-Topic-character)

Фактически это вызов GetHP с параметром Self .

<a id="api-uo-luck"></a>
### [UO.Luck](API-UO-Luck)

[Character](UO-Topic-character)

Возвращает текущее значение Удачи (Luck) персонажа (из расширенной информации о статусе).

<a id="api-uo-mana"></a>
### [UO.Mana](API-UO-Mana)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](API-UO-MaxHP)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](API-UO-MaxLife)

[Character](UO-Topic-character)

мобайлов, use GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](API-UO-MaxMana)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](API-UO-MaxStam)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](API-UO-MaxStamina)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](API-UO-MaxWeight)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](API-UO-SetARStatus)

[Character](UO-Topic-character)

Включает или отключает автоматическое переподключение для текущего персонажа.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](API-UO-SetPauseScriptOnDisconnectStatus)

[Scripts & Runtime](UO-Topic-scripts-runtime)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](API-UO-Stam)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](API-UO-Stamina)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](API-UO-Strength)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](API-UO-Weight)

[Character](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
