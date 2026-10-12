[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Runtime API - Характеристики персонажа

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-armor"></a>
### [UO.Armor](UO-Topic-character#uo-armor)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](UO-Topic-client-ui#uo-charprint)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](UO-Topic-client-ui#uo-clientmarkchar)

[Client UI](UO-Topic-client-ui)

Оновлює клієнтську збережену мету: actionIndex=1 — LastTarget, 2 — LastAttack, 3 — обидві. Інші значення повідомляють про помилку. Саме оновлення мітки не атакує та не відповідає на серверний target.

<a id="api-uo-dex"></a>
### [UO.Dex](UO-Topic-character#uo-dex)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](UO-Topic-character#uo-dexterity)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](UO-Topic-character#uo-getarmor)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](UO-Topic-character#uo-getarstatus)

[Персонаж](UO-Topic-character)

Повертає статус автопереключення для поточного персонажа: true — увімкнено, false — вимкнено.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](UO-Topic-client-connection#uo-getcharslistforshard)

[Клієнт і підключення](UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](UO-Topic-character#uo-getdexterity)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](UO-Topic-character-Part-2#uo-gethp)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](UO-Topic-character-Part-2#uo-getintelligence)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](UO-Topic-character-Part-2#uo-getlife)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](UO-Topic-character-Part-2#uo-getluck)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getmana"></a>
### [UO.GetMana](UO-Topic-character-Part-2#uo-getmana)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](UO-Topic-character-Part-2#uo-getmaxhp)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](UO-Topic-character-Part-2#uo-getmaxlife)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](UO-Topic-character-Part-2#uo-getmaxmana)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](UO-Topic-character-Part-2#uo-getmaxstam)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](UO-Topic-character-Part-2#uo-getmaxstamina)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](UO-Topic-character-Part-2#uo-getmaxweight)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](UO-Topic-character-Part-3#uo-getstam)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](UO-Topic-character-Part-3#uo-getstamina)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](UO-Topic-character-Part-3#uo-getstatus)

[Персонаж](UO-Topic-character)

Надсилає запит про стан істоти.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](UO-Topic-character-Part-3#uo-getstrength)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](UO-Topic-character-Part-3#uo-getweight)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](UO-Topic-character-Part-3#uo-hp)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](UO-Topic-character-Part-3#uo-intelligence)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](UO-Topic-mobiles#uo-isnpc)

[Персонажі та істоти](UO-Topic-mobiles)

Повертає true , якщо зазначений об'єкт є мобайлом (NPC або персонаж гравця), інакше false .

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](UO-Topic-character-Part-3#uo-laststatusx)

[Персонаж](UO-Topic-character)

Повертає ігрову координату X об'єкта, збереженого як LastStatus. Це не координата вікна статусу на екрані.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](UO-Topic-character-Part-3#uo-laststatusy)

[Персонаж](UO-Topic-character)

Повертає ігрову координату Y об'єкта LastStatus; не становище вікна статусу.

<a id="api-uo-life"></a>
### [UO.Life](UO-Topic-character-Part-3#uo-life)

[Персонаж](UO-Topic-character)

Фактично це виклик GetHP з параметром Self.

<a id="api-uo-luck"></a>
### [UO.Luck](UO-Topic-character-Part-3#uo-luck)

[Персонаж](UO-Topic-character)

Повертає поточне значення Удачі (Luck) персонажа (з розширеної інформації про статус).

<a id="api-uo-mana"></a>
### [UO.Mana](UO-Topic-character-Part-3#uo-mana)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](UO-Topic-character-Part-3#uo-maxhp)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](UO-Topic-character-Part-3#uo-maxlife)

[Персонаж](UO-Topic-character)

мобайлів, use GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](UO-Topic-character-Part-3#uo-maxmana)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](UO-Topic-character-Part-3#uo-maxstam)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](UO-Topic-character-Part-4#uo-maxstamina)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](UO-Topic-character-Part-4#uo-maxweight)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](UO-Topic-character-Part-4#uo-setarstatus)

[Персонаж](UO-Topic-character)

Вмикає або вимикає автоматичне перепідключення для поточного персонажа.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](UO-Topic-character-Part-4#uo-stam)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](UO-Topic-character-Part-4#uo-stamina)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](UO-Topic-character-Part-4#uo-strength)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](UO-Topic-character-Part-5#uo-weight)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
