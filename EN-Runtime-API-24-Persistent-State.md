[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Runtime API — Persistent state

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-adddir"></a>
### [UO.AddDir](EN-UO-Topic-movement#uo-adddir)

[Movement](EN-UO-Topic-movement)

Adds the passed values ​​to the compatibility list of the same name for the current runtime. Elements are serialized via |; This is a change to the local list, not an independent game action.

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](EN-UO-Topic-client-ui#uo-addfigure)

[Client UI](EN-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](EN-UO-Topic-magic#uo-addgate)

[Magic](EN-UO-Topic-magic)

The command is used to add a gate charge to the standard Object runbook.

<a id="api-uo-alarm"></a>
### [UO.Alarm](EN-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Prints the word Alarm to the local ClassicUO syslog. Use as a note about the occurrence of a condition in the script.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](EN-UO-Topic-movement#uo-alwaysrun)

[Movement](EN-UO-Topic-movement)

Changes the state of the checkbox in the Always Run client options (if the client supports this option).

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](EN-UO-Topic-diagnostics-introspection#uo-apinameexists)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Returns 1 if the specified command name is registered at runtime, 0 otherwise. To check the number of arguments use ApiSignatureExists, for values ​​without a call use ApiParameterExists.

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Checks a registered runtime value or named object. Returns 1 or 0. An empty name gives 0; options with UO are checked. and without a prefix.

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Returns 1 if there is a registration of the specified name with the given number of arguments. This is a name and arity check, not a confirmation of value types or game object availability.

<a id="api-uo-arm"></a>
### [UO.Arm](EN-UO-Topic-character#uo-arm)

[Character](EN-UO-Topic-character)

Removes all weapons, then equips himself with the my_name set, previously memorized by the command SetArm.

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](EN-UO-Topic-shops-vendors#uo-autobuy)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Installs an automatic hook for purchasing from vendors.

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](EN-UO-Topic-shops-vendors#uo-autobuyex)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Expanded version of AutoBuy with additional filtering by price and item name.

<a id="api-uo-autosell"></a>
### [UO.AutoSell](EN-UO-Topic-shops-vendors#uo-autosell)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Sets up an automatic hook for selling to vendors.

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](EN-UO-Topic-combat#uo-bandageself)

[Combat](EN-UO-Topic-combat)

Attempts to use bandages on the current character.

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](EN-UO-Topic-books#uo-booksetheader)

[Books](EN-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](EN-UO-Topic-speech-chat#uo-bow)

[Speech & Chat](EN-UO-Topic-speech-chat)

Performs the “bow” gesture - the character bows.

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](EN-UO-Topic-conversion-compatibility#uo-boxhack)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Outdated command to fix another native client. In ClassicUO it only prints a message that such a patch is not required. Does not alter movement, speech or containers.

<a id="api-uo-buy"></a>
### [UO.Buy](EN-UO-Topic-shops-vendors#uo-buy)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

To the vendor's name name appends the purchase keyword from the injection.ini file (usually buy) and pronounces this phrase, after which he buys things according to the list in the purchase menu, which the vendor will show.

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](EN-UO-Topic-mobiles#uo-canchangename)

[Characters and creatures](EN-UO-Topic-mobiles)

Returns a pointer to the ability to change the name of the specified character.

<a id="api-uo-checklag"></a>
### [UO.CheckLag](EN-UO-Topic-client-connection#uo-checklag)

[Client & Connection](EN-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](EN-UO-Topic-world-geometry#uo-checklos)

[World & Geometry](EN-UO-Topic-world-geometry)

A positive result requires reaching the end point. Exceeding the traversal limit and invalid coordinates are not considered a success.

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](EN-UO-Topic-client-ui#uo-circletrans)

[Client UI](EN-UO-Topic-client-ui)

Changes the state of the checkbox in the Transparency Circle client options.

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](EN-UO-Topic-client-ui#uo-clearfigures)

[Client UI](EN-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](EN-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](EN-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](EN-UO-Topic-client-connection#uo-closeuo)

[Client & Connection](EN-UO-Topic-client-connection)

Close the Ultima Online client window.

<a id="api-uo-concolor"></a>
### [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

[Client UI](EN-UO-Topic-client-ui)

Changes the color of the text that Injection writes in the console.

<a id="api-uo-connect"></a>
### [UO.Connect](EN-UO-Topic-client-connection#uo-connect)

[Client & Connection](EN-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](EN-UO-Topic-menus-context-menus#uo-consoleentryreply)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](EN-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](EN-UO-Topic-world-geometry#uo-convertintegertoflags)

[World & Geometry](EN-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](EN-UO-Topic-character#uo-disarm)

[Character](EN-UO-Topic-character)

Removes items from both hands (right and left) into the character's backpack.

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](EN-UO-Topic-client-connection#uo-disconnect)

[Client & Connection](EN-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](EN-UO-Topic-character#uo-dismount)

[Character](EN-UO-Topic-character)

Get off the horse, and put a “saddle” in your backpack - an object associated with the horse, see.

<a id="api-uo-dist"></a>
### [UO.Dist](EN-UO-Topic-world-geometry#uo-dist)

[World & Geometry](EN-UO-Topic-world-geometry)

Returns the distance in tiles between two points (X1, Y1) and (X2, Y2).

<a id="api-uo-drag"></a>
### [UO.Drag](EN-UO-Topic-items#uo-drag)

[Items](EN-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](EN-UO-Topic-diagnostics-introspection#uo-dump)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Writes all things known in the world to a log file, indicating the main parameters.

<a id="api-uo-dye"></a>
### [UO.Dye](EN-UO-Topic-items#uo-dye)

[Items](EN-UO-Topic-items)

Old command maintained for compatibility.

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](EN-UO-Topic-speech-chat#uo-emoteaction)

[Speech & Chat](EN-UO-Topic-speech-chat)

Passes the string name of the animation/action to GameActions.EmoteAction. This is a character action, not printing regular text into a journal.

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](EN-UO-Topic-conversion-compatibility#uo-euo2id)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Decodes the letter entry EasyUO into a numeric identifier. Both commands use DecodeEasyUoId; the result is an int, not a hex string.

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](EN-UO-Topic-conversion-compatibility#uo-euo2inj)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Converts the literal notation serial EasyUO (base 26, A=0) into a hex string Injection. Letters are case insensitive; non-letter characters are skipped. The inverse function is Inj2EUO.

<a id="api-uo-exists"></a>
### [UO.Exists](EN-UO-Topic-items#uo-exists)

[Items](EN-UO-Topic-items)

Checks whether serial is present in the loaded client world: 1 - the object was found, 0 - not. The string overload first resolves the object name. Absence from the client world does not prove deletion on the server.

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](EN-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Returns extended information about a character as a TExtendedInfo entry.

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](EN-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](EN-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](EN-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](EN-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](EN-UO-Topic-speech-chat#uo-filterspeech)

[Speech & Chat](EN-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](EN-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Enables/disables permission to change weather.

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](EN-UO-Topic-speech-chat#uo-fixtalk)

[Speech & Chat](EN-UO-Topic-speech-chat)

Outdated command to fix another native client. In ClassicUO it only prints a message that such a patch is not required. Does not alter movement, speech or containers.

<a id="api-uo-flying"></a>
### [UO.Flying](EN-UO-Topic-character#uo-flying)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](EN-UO-Topic-client-ui#uo-fontcolor)

[Client UI](EN-UO-Topic-client-ui)

Sets your character's speech color.

<a id="api-uo-forget"></a>
### [UO.Forget](EN-UO-Topic-items#uo-forget)

[Items](EN-UO-Topic-items)

Removes an object from Injection memory.

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](EN-UO-Topic-journal#uo-foundedparamid)

[Journal](EN-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](EN-UO-Topic-character#uo-frozen)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](EN-UO-Topic-scripts-runtime#uo-funrunning)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Returns 1 if the procedure was found by manager C# and is currently running, otherwise 0. Argument is the name of the procedure.

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](EN-UO-Topic-client-connection#uo-gameserveripstring)

[Client & Connection](EN-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](EN-UO-Topic-items#uo-getaltname)

[Items](EN-UO-Topic-items)

Returns the "alternative name" of the object with ObjID.

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](EN-UO-Topic-shops-vendors#uo-getautobuydelay)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Returns the delay (in milliseconds) applied after each auto-buy operation via AutoBuy or AutoBuyEx .

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](EN-UO-Topic-shops-vendors#uo-getautoselldelay)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Returns the delay (in milliseconds) applied after each auto-sell operation through AutoSell .

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](EN-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[Buffs & Effects](EN-UO-Topic-buffs-effects)

Returns a list of the character's active buffs and debuffs.

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](EN-UO-Topic-localization#uo-getcliloc)

[Localization](EN-UO-Topic-localization)

Returns the text of the tooltip of an object with ObjID as a ready-made string.

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](EN-UO-Topic-localization#uo-getclilocbyid)

[Localization](EN-UO-Topic-localization)

Returns a localized cliloc string at the specified ClilocID .

<a id="api-uo-getcolor"></a>
### [UO.GetColor](EN-UO-Topic-items#uo-getcolor)

[Items](EN-UO-Topic-items)

Returns the color (hue) of an object with ObjID .

<a id="api-uo-getcontent"></a>
### [UO.GetContent](EN-UO-Topic-containers#uo-getcontent)

[Containers](EN-UO-Topic-containers)

Returns the contents of the container with ID as an array of TContentItemData entries.

<a id="api-uo-getdex"></a>
### [UO.GetDex](EN-UO-Topic-character#uo-getdex)

[Character](EN-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](EN-UO-Topic-movement#uo-getdir)

[Movement](EN-UO-Topic-movement)

Returns an object parameter (player character by default) - direction, from 0 to 7

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](EN-UO-Topic-profiles-configuration#uo-geteasyuo)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Returns the value of the EasyUO global variable by its index num .

<a id="api-uo-getflags"></a>
### [UO.GetFlags](EN-UO-Topic-items#uo-getflags)

[Items](EN-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](EN-UO-Topic-character-Part-2#uo-getflying)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](EN-UO-Topic-character-Part-2#uo-getfrozen)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](EN-UO-Topic-items#uo-getgraphic)

[Items](EN-UO-Topic-items)

Returns an object parameter (player character by default) - object type

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](EN-UO-Topic-diagnostics-introspection#uo-getinfo)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

In the current implementation, it takes the exact string "character" and returns the name of its character. For any other value, returns the string "UNKNOWN". This is not an Info window command or a general-purpose arbitrary property request.

<a id="api-uo-getint"></a>
### [UO.GetInt](EN-UO-Topic-character-Part-2#uo-getint)

[Character](EN-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](EN-UO-Topic-items#uo-getlocked)

[Items](EN-UO-Topic-items)

Reads the loaded character's paralysis flag: 1 - IsParalyzed is set, otherwise 0. Doesn't check chest or door locks.

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](EN-UO-Topic-world-geometry#uo-getmapcell)

[World & Geometry](EN-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](EN-UO-Topic-mobiles#uo-getmobile)

[Characters and creatures](EN-UO-Topic-mobiles)

Returns detailed data about the mobile from ID as a TMobileData record.

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](EN-UO-Topic-mobiles#uo-getmobiles)

[Characters and creatures](EN-UO-Topic-mobiles)

Enumerates loaded World.Mobiles only; ordinary Item objects are excluded. Optional filters and nearest ordering are applied by the shared Search Core.

<a id="api-uo-getname"></a>
### [UO.GetName](EN-UO-Topic-items#uo-getname)

[Items](EN-UO-Topic-items)

Returns the name of the object with ObjID .

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](EN-UO-Topic-character-Part-2#uo-getparalisa)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](EN-UO-Topic-character-Part-2#uo-getparalysed)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](EN-UO-Topic-character-Part-2#uo-getparalyzed)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-getparent"></a>
### [UO.GetParent](EN-UO-Topic-containers#uo-getparent)

[Containers](EN-UO-Topic-containers)

Returns ID of the parent container of the object with ObjID .

<a id="api-uo-getprice"></a>
### [UO.GetPrice](EN-UO-Topic-shops-vendors#uo-getprice)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Returns the price of an object with ObjID .

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](EN-UO-Topic-items#uo-getquantity)

[Items](EN-UO-Topic-items)

Returns the stack size (count) of the object with ObjID .

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](EN-UO-Topic-quests-virtues#uo-getquestarrow)

[Quests & Virtues](EN-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](EN-UO-Topic-character-Part-2#uo-getresist)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](EN-UO-Topic-movement#uo-getrun)

[Movement](EN-UO-Topic-movement)

Returns a parameter of the object (by default - the player character) - whether it is running.

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](EN-UO-Topic-character-Part-3#uo-getstatlockstate)

[Character](EN-UO-Topic-character)

Returns the lock status of the specified characteristic.

<a id="api-uo-getstr"></a>
### [UO.GetStr](EN-UO-Topic-character-Part-3#uo-getstr)

[Character](EN-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](EN-UO-Topic-world-geometry#uo-getsurfacez)

[World & Geometry](EN-UO-Topic-world-geometry)

Returns the average surface height (Z) of landscape tiles at a specified map point.

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](EN-UO-Topic-character-Part-3#uo-gettitle)

[Character](EN-UO-Topic-character)

Returns the title (suffix) of an object or mobile with the specified ObjID.

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](EN-UO-Topic-items#uo-gettooltip)

[Items](EN-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](EN-UO-Topic-items#uo-gettooltiprec)

[Items](EN-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](EN-UO-Topic-localization#uo-getusercodepage)

[Localization](EN-UO-Topic-localization)

Returns the CodePage Encoding.Default encoding of the current .NET runtime. This is not a client language switch or a Windows ANSI encoding promise; modern .NET usually returns UTF-8 (65001).

<a id="api-uo-getword"></a>
### [UO.GetWord](EN-UO-Topic-files-json-data#uo-getword)

[Files / JSON / Data](EN-UO-Topic-files-json-data)

Splits a string into words and returns the word with index FROM ZERO. Without delimiter, whitespace characters are used, empty parts are removed. An unreachable index returns an empty string.

<a id="api-uo-ground"></a>
### [UO.Ground](EN-UO-Topic-containers#uo-ground)

[Containers](EN-UO-Topic-containers)

Returns a special value indicating the ground as a target or destination in item handling and search methods.

<a id="api-uo-help"></a>
### [UO.Help](EN-UO-Topic-diagnostics-introspection#uo-help)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Prints a hint about using UO.* and the path to Manual in C# settings. This is a quick tip, not a help download from the Internet.

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](EN-UO-Topic-client-ui#uo-helprequest)

[Client UI](EN-UO-Topic-client-ui)

Sends a request to the server to display a help window (similar to pressing the “Help” button in the game client).

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](EN-UO-Topic-conversion-compatibility#uo-hex2int)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](EN-UO-Topic-http#uo-http_body)

[HTTP](EN-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](EN-UO-Topic-http#uo-http_get)

[HTTP](EN-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](EN-UO-Topic-http#uo-http_header)

[HTTP](EN-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](EN-UO-Topic-http#uo-http_post)

[HTTP](EN-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-info"></a>
### [UO.Info](EN-UO-Topic-diagnostics-introspection#uo-info)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Without an argument, enables local targeting to select a loaded item or character. After selection, the C# Object Information window opens and displays the information in the log. The Info(serial) form immediately displays text about the specified object in the log and does not open the inspector. If interactive selection is not available, the form without an argument uses lasttarget. For land and static tiles use InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](EN-UO-Topic-diagnostics-introspection#uo-infocolor)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Logs the object's color in hexadecimal 0xHHHH. Without an argument, lasttarget is used; there is no return value.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](EN-UO-Topic-conversion-compatibility#uo-inj2euo)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Converts 32-bit serial to literal notation with base 26 (A=0). Serial=0 gives "A". The inverse function is EUO2Inj.

<a id="api-uo-inparty"></a>
### [UO.InParty](EN-UO-Topic-party#uo-inparty)

[Party](EN-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](EN-UO-Topic-character-Part-3#uo-int)

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](EN-UO-Topic-conversion-compatibility#uo-int2hex)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](EN-UO-Topic-party#uo-invitetoparty)

[Party](EN-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](EN-UO-Topic-character-Part-3#uo-isfemale)

[Character](EN-UO-Topic-character)

true if the selected character or creature has the female gender flag set; otherwise false.

<a id="api-uo-isflying"></a>
### [UO.IsFlying](EN-UO-Topic-character-Part-3#uo-isflying)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](EN-UO-Topic-character-Part-3#uo-isfrozen)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](EN-UO-Topic-multis-houses#uo-ishouse)

[Multis & Houses](EN-UO-Topic-multis-houses)

Returns true if the specified object is a multi-object (house, ship, or other multi-tile structure), false otherwise.

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](EN-UO-Topic-items#uo-ismovable)

[Items](EN-UO-Topic-items)

Returns true if the specified object is movable, otherwise false .

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](EN-UO-Topic-character-Part-3#uo-isparalysed)

[Character](EN-UO-Topic-character)

Reads the registered value of the current character/client state or runtime. The type is specified in the signature; to write, use the appropriate Set method if it is registered.

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](EN-UO-Topic-character-Part-3#uo-isparalyzed)

[Character](EN-UO-Topic-character)

true, if the selected character or creature is paralyzed (frozen); otherwise false.

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](EN-UO-Topic-movement#uo-isrunning)

[Movement](EN-UO-Topic-movement)

true if the selected character or creature is currently running; otherwise false.

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](EN-UO-Topic-character-Part-3#uo-isyellowhits)

[Character](EN-UO-Topic-character)

Returns true if the specified mobile has a yellow health bar (indicating invulnerability or special status), otherwise false .

<a id="api-uo-keypress"></a>
### [UO.KeyPress](EN-UO-Topic-mouse-keyboard#uo-keypress)

[Mouse & Keyboard](EN-UO-Topic-mouse-keyboard)

Emulates a keystroke using Windows virtual-key code. The optional count and delay specify the number of repetitions and delay after each press: by default 1 and 105 ms. Press is an alias of KeyPress. The input is received by the active OS window; The command itself does not activate the client.

<a id="api-uo-launch"></a>
### [UO.Launch](EN-UO-Topic-scripts-runtime#uo-launch)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Runs the external program filename with parameters parameters

<a id="api-uo-light"></a>
### [UO.Light](EN-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Changes the lighting in the game.

<a id="api-uo-lineid"></a>
### [UO.LineID](EN-UO-Topic-journal#uo-lineid)

[Journal](EN-UO-Topic-journal)

Returns the serial number (ID) of the speaker from the last log entry found.

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](EN-UO-Topic-journal#uo-lineindex)

[Journal](EN-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](EN-UO-Topic-journal#uo-linename)

[Journal](EN-UO-Topic-journal)

Returns the speaker name from the last log entry found.

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](EN-UO-Topic-world-geometry-Part-2#uo-losoptions)

[World & Geometry](EN-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](EN-UO-Topic-search-Part-2#uo-mfgi)

[Search](EN-UO-Topic-search)

Displays the current list of found serial via | in the format 0xXXXXXXXX. Doesn't start a new search.

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](EN-UO-Topic-mobiles#uo-mobilecanberenamed)

[Characters and creatures](EN-UO-Topic-mobiles)

Returns true if the specified mobile can be renamed (for example, pet or follower), otherwise false .

<a id="api-uo-morph"></a>
### [UO.Morph](EN-UO-Topic-client-ui#uo-morph)

[Client UI](EN-UO-Topic-client-ui)

Changes your character's body to the specified type.

<a id="api-uo-msg"></a>
### [UO.Msg](EN-UO-Topic-speech-chat#uo-msg)

[Speech & Chat](EN-UO-Topic-speech-chat)

Outputs text to the server.

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](EN-UO-Topic-movement-Part-2#uo-opendoor)

[Movement](EN-UO-Topic-movement)

Sends a request to the server to open the door for the character.

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](EN-UO-Topic-character-Part-4#uo-paralyzed)

[Character](EN-UO-Topic-character)

Returns true if own character is currently paralyzed (frozen), false otherwise.

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](EN-UO-Topic-party#uo-partyacceptinvite)

[Party](EN-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](EN-UO-Topic-party#uo-partycanlootme)

[Party](EN-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](EN-UO-Topic-party#uo-partydeclineinvite)

[Party](EN-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](EN-UO-Topic-party#uo-partyleave)

[Party](EN-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](EN-UO-Topic-items-Part-2#uo-picking)

[Items](EN-UO-Topic-items)

Returns 1 if the client's cursor is holding a picked item, 0 otherwise. This is the state of the transfer operation, not the state of the target.

<a id="api-uo-playwav"></a>
### [UO.PlayWav](EN-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Plays the WAV file asynchronously.

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](EN-UO-Topic-movement-Part-2#uo-predictedx)

[Movement](EN-UO-Topic-movement)

Returns the predicted X coordinate of a character based on the current motion path.

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](EN-UO-Topic-movement-Part-2#uo-predictedy)

[Movement](EN-UO-Topic-movement)

Returns the predicted Y coordinate of a character based on the current motion path.

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](EN-UO-Topic-movement-Part-2#uo-predictedz)

[Movement](EN-UO-Topic-movement)

Returns the predicted Z coordinate (height) of a character based on the current motion path.

<a id="api-uo-press"></a>
### [UO.Press](EN-UO-Topic-mouse-keyboard#uo-press)

[Mouse & Keyboard](EN-UO-Topic-mouse-keyboard)

Emulates a keystroke using Windows virtual-key code. The optional count and delay specify the number of repetitions and delay after each press: by default 1 and 105 ms. Press is an alias of KeyPress. The input is received by the active OS window; The command itself does not activate the client.

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](EN-UO-Topic-proxy#uo-proxyip)

[Proxy](EN-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](EN-UO-Topic-proxy#uo-proxyport)

[Proxy](EN-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](EN-UO-Topic-quests-virtues#uo-questrequest)

[Quests & Virtues](EN-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](EN-UO-Topic-files-json-data#uo-random)

[Files / JSON / Data](EN-UO-Topic-files-json-data)

Returns a random integer in the range 0..maxnumber

<a id="api-uo-rename"></a>
### [UO.Rename](EN-UO-Topic-mobiles#uo-rename)

[Characters and creatures](EN-UO-Topic-mobiles)

Sends a request to rename the mobile character to newName. The server decides whether renaming is allowed. The command does not return anything.

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](EN-UO-Topic-mobiles#uo-renamemobile)

[Characters and creatures](EN-UO-Topic-mobiles)

Sends a request to the server to rename the specified mobile.

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](EN-UO-Topic-character-Part-4#uo-requeststats)

[Character](EN-UO-Topic-character)

Sends a status request packet to the server for the specified mobile.

<a id="api-uo-resend"></a>
### [UO.Resend](EN-UO-Topic-client-connection#uo-resend)

[Client & Connection](EN-UO-Topic-client-connection)

Updates at least the exact coordinates of the character, and on many shards also the surrounding objects.

<a id="api-uo-salute"></a>
### [UO.Salute](EN-UO-Topic-speech-chat#uo-salute)

[Speech & Chat](EN-UO-Topic-speech-chat)

Performs a fireworks animation (emotion) for the character.

<a id="api-uo-scanint"></a>
### [UO.ScanInt](EN-UO-Topic-conversion-compatibility#uo-scanint)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](EN-UO-Topic-profiles-configuration#uo-set)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

In this implementation, only three named settings are changed: finddistance (search distance), grabdelay (transfer delay in ms), equipfordress (equipment mode when Dress). Names are compared in a case-insensitive manner. Numeric and string overloads use the same path; string supports 0x/0X, invalid number becomes 0. An unknown name does not change settings and does not cause an error. This is not a universal setter of all 310 runtime values.

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](EN-UO-Topic-character-Part-4#uo-setarextparams)

[Character](EN-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](EN-UO-Topic-character-Part-4#uo-setarm)

[Character](EN-UO-Topic-character)

Remembers the weapon equipped on the character under the name of the set Name.

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](EN-UO-Topic-shops-vendors#uo-setautobuydelay)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Sets the delay (in milliseconds) between automatic purchases triggered by AutoBuy / AutoBuyEx .

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](EN-UO-Topic-shops-vendors#uo-setautoselldelay)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Sets the delay (in milliseconds) between automatic sales triggered by AutoSell .

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](EN-UO-Topic-search-Part-2#uo-setbadlocation)

[Search](EN-UO-Topic-search)

Marks a map tile as impassable for the pathfinding system.

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](EN-UO-Topic-containers#uo-setcatchbag)

[Containers](EN-UO-Topic-containers)

Designates a container as a “catch bag” - all items received by the character (loot, exchange, etc.) are automatically moved to this container.

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](EN-UO-Topic-profiles-configuration#uo-setdefault)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

The command is used to set the default rune in the standard runbook.

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](EN-UO-Topic-profiles-configuration#uo-seteasyuo)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Writes the value to the EasyUO general registry (Windows only).

<a id="api-uo-setevent"></a>
### [UO.SetEvent](EN-UO-Topic-scripts-runtime#uo-setevent)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](EN-UO-Topic-scripts-runtime#uo-seteventproc)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](EN-UO-Topic-record-playback#uo-setrec)

[Record / Playback](EN-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](EN-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Sets the season according to season_num: 0 - default (current) 1 - spring 2 - summer 3 - fall 4 - winter 5 - desolation (drought)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](EN-UO-Topic-client-ui#uo-setshowz)

[Client UI](EN-UO-Topic-client-ui)

Saves the local flag showZ (0/1). This flag is not connected to rendering: the command itself does not include height display. It should not be described as an active switch UI.

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](EN-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](EN-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](EN-UO-Topic-character-Part-4#uo-setstatlockstate)

[Character](EN-UO-Topic-character)

Sends a request to the server to change the lock state of a character's characteristics.

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](EN-UO-Topic-character-Part-4#uo-setstatstate)

[Character](EN-UO-Topic-character)

Alias ​​for SetStatLockState .

<a id="api-uo-shardname"></a>
### [UO.ShardName](EN-UO-Topic-client-connection#uo-shardname)

[Client & Connection](EN-UO-Topic-client-connection)

Returns the name of the shard to which the character is currently connected (or was last connected).

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](EN-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

A registered compatible name that is explicitly prohibited from being executed in ClassicUO: throws NativeSubrutineException. Windows won't shut down. Do not use as a working system shutdown command.

<a id="api-uo-snap"></a>
### [UO.Snap](EN-UO-Topic-client-ui#uo-snap)

[Client UI](EN-UO-Topic-client-ui)

Saves a snapshot of the client via TakeScreenshot. Without arguments, the standard name, quality=100 and includeUi=1 are selected. quality is limited to 1–100; includeUi determines whether the interface is enabled. Returns the result of a client save operation.

<a id="api-uo-snoop"></a>
### [UO.Snoop](EN-UO-Topic-skills#uo-snoop)

[Skills](EN-UO-Topic-skills)

Opens an empty container, similar to Object, or shown by the crosshair if parameters are not specified.

<a id="api-uo-sound"></a>
### [UO.Sound](EN-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Plays game sound according to sndnumber.

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](EN-UO-Topic-skills#uo-stealthcnt)

[Skills](EN-UO-Topic-skills)

Returns the number of steps the character took in Stealth mode.

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](EN-UO-Topic-diagnostics-introspection#uo-clientinfo)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](EN-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Returns the stored Timer label in tenths of a second. In this implementation, it is updated, in particular, when the Move() check is successful. This is not a separate animation frame counter.

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](EN-UO-Topic-items-Part-2#uo-ticksuse)

[Items](EN-UO-Topic-items)

Returns the stored label UO.Timer for applying the object. The unit is a tenth of a second.

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](EN-UO-Topic-character-Part-4#uo-togglefly)

[Character](EN-UO-Topic-character)

Switches the flight mode for the Gargoyle character.

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](EN-UO-Topic-character-Part-5#uo-unsetarm)

[Character](EN-UO-Topic-character)

Removes the stored Name weapon set from memory.

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](EN-UO-Topic-containers#uo-unsetcatchbag)

[Containers](EN-UO-Topic-containers)

Resets the current "catch bag".

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](EN-UO-Topic-items-Part-2#uo-usefromground)

[Items](EN-UO-Topic-items)

Looks for an object of the specified type and color on the ground, then double-clicks it.

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](EN-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[Character](EN-UO-Topic-character)

Opens the character status scroll (Character Status, from the paperdoll window) for the specified mobile.

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](EN-UO-Topic-proxy#uo-useproxy)

[Proxy](EN-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](EN-UO-Topic-record-playback#uo-userec)

[Record / Playback](EN-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](EN-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[Character](EN-UO-Topic-character)

Opens the Character Status scroller (from the paperdoll window) for the current character.

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](EN-UO-Topic-quests-virtues#uo-usevirtue)

[Quests & Virtues](EN-UO-Topic-quests-virtues)

Activates the specified virtue.

<a id="api-uo-version"></a>
### [UO.Version](EN-UO-Topic-diagnostics-introspection#uo-version)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
