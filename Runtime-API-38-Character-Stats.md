[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# Runtime API - Характеристики персонажа

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-armor"></a>
### [UO.Armor](API-UO-Armor)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](API-UO-CharPrint)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](API-UO-ClientMarkChar)

[Client UI](UO-Topic-client-ui)

Оновлює клієнтську збережену мету: actionIndex=1 — LastTarget, 2 — LastAttack, 3 — обидві. Інші значення повідомляють про помилку. Саме оновлення мітки не атакує та не відповідає на серверний target.

<a id="api-uo-dex"></a>
### [UO.Dex](API-UO-Dex)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](API-UO-Dexterity)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](API-UO-GetArmor)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](API-UO-GetARStatus)

[Персонаж](UO-Topic-character)

Повертає статус автопереключення для поточного персонажа: true — увімкнено, false — вимкнено.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](API-UO-GetCharsListForShard)

[Клієнт і підключення](UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](API-UO-GetDexterity)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](API-UO-GetHP)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](API-UO-GetIntelligence)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](API-UO-GetLife)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](API-UO-GetLuck)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getmana"></a>
### [UO.GetMana](API-UO-GetMana)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](API-UO-GetMaxHP)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](API-UO-GetMaxLife)

[Персонаж](UO-Topic-character)

Читає зареєстроване значення поточного стану персонажа/клієнта чи runtime. Тип вказаний у сигнатурі; для запису використовуйте відповідний Set-метод, якщо він зареєстрований.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](API-UO-GetMaxMana)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](API-UO-GetMaxStam)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](API-UO-GetMaxStamina)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](API-UO-GetMaxWeight)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](API-UO-GetPauseScriptOnDisconnectStatus)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](API-UO-GetStam)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](API-UO-GetStamina)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](API-UO-GetStatus)

[Персонаж](UO-Topic-character)

Надсилає запит про стан істоти.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](API-UO-GetStrength)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](API-UO-GetWeight)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](API-UO-HP)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](API-UO-Intelligence)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](API-UO-IsNpc)

[Персонажі та істоти](UO-Topic-mobiles)

Повертає true , якщо зазначений об'єкт є мобайлом (NPC або персонаж гравця), інакше false .

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](API-UO-LastStatusX)

[Персонаж](UO-Topic-character)

Повертає ігрову координату X об'єкта, збереженого як LastStatus. Це не координата вікна статусу на екрані.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](API-UO-LastStatusY)

[Персонаж](UO-Topic-character)

Повертає ігрову координату Y об'єкта LastStatus; не становище вікна статусу.

<a id="api-uo-life"></a>
### [UO.Life](API-UO-Life)

[Персонаж](UO-Topic-character)

Фактично це виклик GetHP з параметром Self.

<a id="api-uo-luck"></a>
### [UO.Luck](API-UO-Luck)

[Персонаж](UO-Topic-character)

Повертає поточне значення Удачі (Luck) персонажа (з розширеної інформації про статус).

<a id="api-uo-mana"></a>
### [UO.Mana](API-UO-Mana)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](API-UO-MaxHP)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](API-UO-MaxLife)

[Персонаж](UO-Topic-character)

мобайлів, use GetMaxHP .

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](API-UO-MaxMana)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](API-UO-MaxStam)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](API-UO-MaxStamina)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](API-UO-MaxWeight)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](API-UO-SetARStatus)

[Персонаж](UO-Topic-character)

Вмикає або вимикає автоматичне перепідключення для поточного персонажа.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](API-UO-SetPauseScriptOnDisconnectStatus)

[Сценарії та середовище виконання](UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](API-UO-Stam)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](API-UO-Stamina)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](API-UO-Strength)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](API-UO-Weight)

[Персонаж](UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
