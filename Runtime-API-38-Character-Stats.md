# Runtime API — Характеристики персонажа

**Версия 51.0.1 · Символов: 85**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-armor"></a>
### [Armor](API-Armor)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-dex"></a>
### [Dex](API-Dex)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-dexterity"></a>
### [Dexterity](API-Dexterity)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getarmor"></a>
### [GetArmor](API-GetArmor)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getarstatus"></a>
### [GetARStatus](API-GetARStatus)

Возвращает статус автопереподключения для текущего персонажа: True — включено, False — выключено.

<a id="api-getcharslistforshard"></a>
### [GetCharsListForShard](API-GetCharsListForShard)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-getdexterity"></a>
### [GetDexterity](API-GetDexterity)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-gethp"></a>
### [GetHP](API-GetHP)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getintelligence"></a>
### [GetIntelligence](API-GetIntelligence)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getlife"></a>
### [GetLife](API-GetLife)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-getluck"></a>
### [GetLuck](API-GetLuck)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-getmana"></a>
### [GetMana](API-GetMana)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getmaxhp"></a>
### [GetMaxHP](API-GetMaxHP)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getmaxlife"></a>
### [GetMaxLife](API-GetMaxLife)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-getmaxmana"></a>
### [GetMaxMana](API-GetMaxMana)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getmaxstam"></a>
### [GetMaxStam](API-GetMaxStam)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getmaxstamina"></a>
### [GetMaxStamina](API-GetMaxStamina)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getmaxweight"></a>
### [GetMaxWeight](API-GetMaxWeight)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getpausescriptondisconnectstatus"></a>
### [GetPauseScriptOnDisconnectStatus](API-GetPauseScriptOnDisconnectStatus)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-getstam"></a>
### [GetStam](API-GetStam)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getstamina"></a>
### [GetStamina](API-GetStamina)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getstatus"></a>
### [GetStatus](API-GetStatus)

p>Посылает запрос о состоянии существа.

<a id="api-getstrength"></a>
### [GetStrength](API-GetStrength)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getweight"></a>
### [GetWeight](API-GetWeight)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-hp"></a>
### [HP](API-HP)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-intelligence"></a>
### [Intelligence](API-Intelligence)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-life"></a>
### [Life](API-Life)

Фактически это вызов GetHP с параметром Self .

<a id="api-luck"></a>
### [Luck](API-Luck)

Возвращает текущее значение Удачи (Luck) персонажа (из расширенной информации о статусе).

<a id="api-mana"></a>
### [Mana](API-Mana)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-maxhp"></a>
### [MaxHP](API-MaxHP)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-maxlife"></a>
### [MaxLife](API-MaxLife)

мобайлов, use GetMaxHP .

<a id="api-maxmana"></a>
### [MaxMana](API-MaxMana)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-maxstam"></a>
### [MaxStam](API-MaxStam)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-maxstamina"></a>
### [MaxStamina](API-MaxStamina)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-maxweight"></a>
### [MaxWeight](API-MaxWeight)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-stam"></a>
### [Stam](API-Stam)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-stamina"></a>
### [Stamina](API-Stamina)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-strength"></a>
### [Strength](API-Strength)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-armor"></a>
### [UO.Armor](API-UO-Armor)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](API-UO-CharPrint)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](API-UO-ClientMarkChar)

Обновляет клиентскую сохранённую цель: actionIndex=1 — LastTarget, 2 — LastAttack, 3 — обе. Другие значения сообщают об ошибке. Само обновление метки не атакует и не отвечает на серверный target.

<a id="api-uo-dex"></a>
### [UO.Dex](API-UO-Dex)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](API-UO-Dexterity)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](API-UO-GetArmor)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](API-UO-GetARStatus)

Возвращает статус автопереподключения для текущего персонажа: True — включено, False — выключено.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](API-UO-GetCharsListForShard)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](API-UO-GetDexterity)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](API-UO-GetHP)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](API-UO-GetIntelligence)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](API-UO-GetLife)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](API-UO-GetLuck)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getmana"></a>
### [UO.GetMana](API-UO-GetMana)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](API-UO-GetMaxHP)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](API-UO-GetMaxLife)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](API-UO-GetMaxMana)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](API-UO-GetMaxStam)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](API-UO-GetMaxStamina)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](API-UO-GetMaxWeight)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](API-UO-GetPauseScriptOnDisconnectStatus)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](API-UO-GetStam)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](API-UO-GetStamina)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](API-UO-GetStatus)

p>Посылает запрос о состоянии существа.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](API-UO-GetStrength)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](API-UO-GetWeight)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](API-UO-HP)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](API-UO-Intelligence)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](API-UO-IsNpc)

Возвращает True , если указанный объект является мобайлом (NPC или персонаж игрока), иначе False .

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](API-UO-LastStatusX)

Возвращает игровую координату X объекта, сохранённого как LastStatus. Это не координата окна статуса на экране.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](API-UO-LastStatusY)

Возвращает игровую координату Y объекта LastStatus; не положение окна статуса.

<a id="api-uo-life"></a>
### [UO.Life](API-UO-Life)

Фактически это вызов GetHP с параметром Self .

<a id="api-uo-luck"></a>
### [UO.Luck](API-UO-Luck)

Возвращает текущее значение Удачи (Luck) персонажа (из расширенной информации о статусе).

<a id="api-uo-mana"></a>
### [UO.Mana](API-UO-Mana)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](API-UO-MaxHP)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](API-UO-MaxLife)

мобайлов, use GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](API-UO-MaxMana)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](API-UO-MaxStam)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](API-UO-MaxStamina)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](API-UO-MaxWeight)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](API-UO-SetARStatus)

Включает или отключает автоматическое переподключение для текущего персонажа.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](API-UO-SetPauseScriptOnDisconnectStatus)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](API-UO-Stam)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](API-UO-Stamina)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](API-UO-Strength)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](API-UO-Weight)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-weight"></a>
### [Weight](API-Weight)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
