[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Runtime API — Persistent state

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-adddir"></a>
### [UO.AddDir](EN-UO-Topic-movement#uo-adddir)

[Movement](EN-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-addfigure"></a>
### [UO.AddFigure](EN-UO-Topic-client-ui#uo-addfigure)

[Client UI](EN-UO-Topic-client-ui)

Adds a local figure to the ClassicUO world map and returns its ID. The figure is stored on the client side, the game server is not notified.


<a id="api-uo-addgate"></a>
### [UO.AddGate](EN-UO-Topic-magic#uo-addgate)

[Magic](EN-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-alarm"></a>
### [UO.Alarm](EN-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Prints the word Alarm to the local ClassicUO syslog. Use as a note about the occurrence of a condition in the script.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](EN-UO-Topic-movement#uo-alwaysrun)

[Movement](EN-UO-Topic-movement)

Reads or changes the constant running setting of the current ClassicUO profile.


<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](EN-UO-Topic-diagnostics-introspection#uo-apinameexists)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Checks the registration of the name of the native function being called.


<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Checks whether a runtime value or named object is registered.


<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Tests the registration of a name with the given number of arguments.


<a id="api-uo-arm"></a>
### [UO.Arm](EN-UO-Topic-character#uo-arm)

[Character](EN-UO-Topic-character)

Restores a previously saved named set of weapons and shields.


<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](EN-UO-Topic-shops-vendors#uo-autobuy)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Creates, updates or deletes an automatic purchase rule in the main Default list of the current BadNewbie profile. The command configures future processing of the NPC-seller's offer; does not say buy/sell, does not open a store and does not confirm the transaction. Full procedure: [store listings](EN-Shop-Lists).


<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](EN-UO-Topic-shops-vendors#uo-autobuyex)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Creates, updates or deletes an automatic purchase rule in the main Default list of the current BadNewbie profile. The command configures future processing of the NPC-seller's offer; does not say buy/sell, does not open a store and does not confirm the transaction. Full procedure: [store listings](EN-Shop-Lists).


<a id="api-uo-autosell"></a>
### [UO.AutoSell](EN-UO-Topic-shops-vendors#uo-autosell)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Creates, updates or deletes an automatic sale rule in the main Default list of the current BadNewbie profile. The command configures future processing of the NPC-seller's offer; does not say buy/sell, does not open a store and does not confirm the transaction. Full procedure: [store listings](EN-Shop-Lists).


<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](EN-UO-Topic-combat#uo-bandageself)

[Combat](EN-UO-Topic-combat)

Places the character as UO.Wait-target and uses a bandage of type `0x0E21` selected from the backpack. The operation is sent by the client and executed asynchronously by the server.


<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](EN-UO-Topic-books#uo-booksetheader)

[Books](EN-UO-Topic-books)

Specifies the title and author of the open editable book.


<a id="api-uo-bow"></a>
### [UO.Bow](EN-UO-Topic-speech-chat#uo-bow)

[Speech & Chat](EN-UO-Topic-speech-chat)

Sends the bow character's action via GameActions.EmoteAction.


<a id="api-uo-buy"></a>
### [UO.Buy](EN-UO-Topic-shops-vendors#uo-buy)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Creates, updates or deletes an automatic purchase rule in the main Default list of the current BadNewbie profile. The command configures future processing of the NPC-seller's offer; does not say buy/sell, does not open a store and does not confirm the transaction. Full procedure: [store listings](EN-Shop-Lists).


<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](EN-UO-Topic-mobiles#uo-canchangename)

[Characters and creatures](EN-UO-Topic-mobiles)

Checks the client's known sign of the ability to rename mobile.


<a id="api-uo-checklag"></a>
### [UO.CheckLag](EN-UO-Topic-client-connection#uo-checklag)

[Client & Connection](EN-UO-Topic-client-connection)

Checks whether a fresh response from the game server has been received within the allotted time. Convenient before continuing the script after a network delay.


<a id="api-uo-checklos"></a>
### [UO.CheckLOS](EN-UO-Topic-world-geometry#uo-checklos)

[World & Geometry](EN-UO-Topic-world-geometry)

Checks the local passability of a line between two map points via CheckPortableLineOfSight.


<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](EN-UO-Topic-client-ui#uo-circletrans)

[Client UI](EN-UO-Topic-client-ui)

Reads or changes the active profile's transparency circle setting.


<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](EN-UO-Topic-client-ui#uo-clearfigures)

[Client UI](EN-UO-Topic-client-ui)

Deletes all custom map shapes and their runtime entries.


<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](EN-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](EN-UO-Topic-client-ui)

Clears the lines of the client text window.


<a id="api-uo-closeuo"></a>
### [UO.CloseUO](EN-UO-Topic-client-connection#uo-closeuo)

[Client & Connection](EN-UO-Topic-client-connection)

Requests the current client application to exit via Client.Game.Exit.


<a id="api-uo-concolor"></a>
### [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

[Client UI](EN-UO-Topic-client-ui)

Sets UO hue for subsequent system messages of this script runtime.


<a id="api-uo-connect"></a>
### [UO.Connect](EN-UO-Topic-client-connection#uo-connect)

[Client & Connection](EN-UO-Topic-client-connection)

Requests connection or reconnection of the current client session.


<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](EN-UO-Topic-menus-context-menus#uo-consoleentryreply)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.


<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](EN-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[Menus & Context Menus](EN-UO-Topic-menus-context-menus)

Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.


<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](EN-UO-Topic-world-geometry#uo-convertintegertoflags)

[World & Geometry](EN-UO-Topic-world-geometry)

Parses a numeric mask of tile flags into an array of enumeration names TileFlag.


<a id="api-uo-disarm"></a>
### [UO.Disarm](EN-UO-Topic-character#uo-disarm)

[Character](EN-UO-Topic-character)

Removes weapons and shields from hands: layers 1 and 2. Does not affect clothing.


<a id="api-uo-disconnect"></a>
### [UO.Disconnect](EN-UO-Topic-client-connection#uo-disconnect)

[Client & Connection](EN-UO-Topic-client-connection)

Disconnects the current or installed client transport and prepares scripts for reconnection.


<a id="api-uo-dismount"></a>
### [UO.Dismount](EN-UO-Topic-character#uo-dismount)

[Character](EN-UO-Topic-character)

Get off the horse, and put a “saddle” in your backpack - an object associated with the horse, see.

<a id="api-uo-dist"></a>
### [UO.Dist](EN-UO-Topic-world-geometry#uo-dist)

[World & Geometry](EN-UO-Topic-world-geometry)

Calculates the distance in cells between two world points: the greatest of the absolute differences between X and Y.


<a id="api-uo-drag"></a>
### [UO.Drag](EN-UO-Topic-items#uo-drag)

[Items](EN-UO-Topic-items)

Raises a specific item to the cursor; a separate four-argument form drags the mouse in a Windows window.


<a id="api-uo-dump"></a>
### [UO.Dump](EN-UO-Topic-diagnostics-introspection#uo-dump)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Prints a diagnostic snapshot of an object known to the client.


<a id="api-uo-dye"></a>
### [UO.Dye](EN-UO-Topic-items#uo-dye)

[Items](EN-UO-Topic-items)

Uses the transferred coloring item; the second argument presets the object UO.Wait-target.


<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](EN-UO-Topic-speech-chat#uo-emoteaction)

[Speech & Chat](EN-UO-Topic-speech-chat)

Sends the character action/animation string name to GameActions.EmoteAction.


<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](EN-UO-Topic-conversion-compatibility#uo-euo2id)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Decodes the EasyUO literal notation in radix 26 with A=0.


<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](EN-UO-Topic-conversion-compatibility#uo-euo2inj)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Decodes the EasyUO literal notation in radix 26 with A=0.


<a id="api-uo-exists"></a>
### [UO.Exists](EN-UO-Topic-items#uo-exists)

[Items](EN-UO-Topic-items)

Checks the presence of a non-deleted object in the client's local world.


<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](EN-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Returns four fields of the current client connection configuration.


<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](EN-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](EN-UO-Topic-client-ui)

Adds one line to a text window and displays it.


<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](EN-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](EN-UO-Topic-client-ui)

Clears the text window, adds one line and shows it.


<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](EN-UO-Topic-speech-chat#uo-filterspeech)

[Speech & Chat](EN-UO-Topic-speech-chat)

Enables or disables the client speech filter.


<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](EN-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Enables or disables the client weather filter.


<a id="api-uo-flying"></a>
### [UO.Flying](EN-UO-Topic-character#uo-flying)

[Character](EN-UO-Topic-character)

Checks if the character is currently flying. This is usually needed for Gargoyle: for example, before starting a route or before requesting to enable a flight. Answers the question “is my character flying now?” without argument. The command only reads the state: it does not enable flight, land or move the character.


<a id="api-uo-fontcolor"></a>
### [UO.FontColor](EN-UO-Topic-client-ui#uo-fontcolor)

[Client UI](EN-UO-Topic-client-ui)

Sets the hue of subsequent local UO.UOAMessage of this script. Does not change the character's speech color, normal UO.Print, InfoFindList, or IDE theme.


<a id="api-uo-forget"></a>
### [UO.Forget](EN-UO-Topic-items#uo-forget)

[Items](EN-UO-Topic-items)

Without a message, removes the stored name from runtime Objects.


<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](EN-UO-Topic-journal#uo-foundedparamid)

[Journal](EN-UO-Topic-journal)

Returns the number of the matched search pattern alternative.


<a id="api-uo-frozen"></a>
### [UO.Frozen](EN-UO-Topic-character#uo-frozen)

[Character](EN-UO-Topic-character)

Checks the character's paralysis flag known to the client.


<a id="api-uo-funrunning"></a>
### [UO.FunRunning](EN-UO-Topic-scripts-runtime#uo-funrunning)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Checks whether the registered C#-callback with the specified name is executed. Result 1 enables manual pause; a completed or canceled task gives 0.


<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](EN-UO-Topic-client-connection#uo-gameserveripstring)

[Client & Connection](EN-UO-Topic-client-connection)

Reads the configured server address from the client's global settings.


<a id="api-uo-getaltname"></a>
### [UO.GetAltName](EN-UO-Topic-items#uo-getaltname)

[Items](EN-UO-Topic-items)

Reads the character's title known to the client: for example, profession or signature after the name.


<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](EN-UO-Topic-shops-vendors#uo-getautobuydelay)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Reads the current automatic purchase delay from the customer profile.


<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](EN-UO-Topic-shops-vendors#uo-getautoselldelay)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Reads the current automatic sale delay from the customer profile.


<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](EN-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[Buffs & Effects](EN-UO-Topic-buffs-effects)

Returns a snapshot of the current character's buff icons.


<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](EN-UO-Topic-localization#uo-getcliloc)

[Localization](EN-UO-Topic-localization)

Reads the finished object properties text from OPL. GetTooltip and GetCliloc are synonyms.


<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](EN-UO-Topic-localization#uo-getclilocbyid)

[Localization](EN-UO-Topic-localization)

Translates the cliloc template from game files and substitutes the passed parameters.


<a id="api-uo-getcolor"></a>
### [UO.GetColor](EN-UO-Topic-items#uo-getcolor)

[Items](EN-UO-Topic-items)

Reads the hue of an object and formats it as a hexadecimal string.


<a id="api-uo-getcontent"></a>
### [UO.GetContent](EN-UO-Topic-containers#uo-getcontent)

[Containers](EN-UO-Topic-containers)

Reads the direct contents of a container or loaded items on the ground.


<a id="api-uo-getdex"></a>
### [UO.GetDex](EN-UO-Topic-character#uo-getdex)

[Character](EN-UO-Topic-character)

Reads the character's current Dexterity, DEX.


<a id="api-uo-getdir"></a>
### [UO.GetDir](EN-UO-Topic-movement#uo-getdir)

[Movement](EN-UO-Topic-movement)

Reads the character direction from the client model.


<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](EN-UO-Topic-profiles-configuration#uo-geteasyuo)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Reads a string from the user's Windows registry EasyUO.


<a id="api-uo-getflags"></a>
### [UO.GetFlags](EN-UO-Topic-items#uo-getflags)

[Items](EN-UO-Topic-items)

Reads the Entity.Flags bitmask from a local known object.


<a id="api-uo-getflying"></a>
### [UO.GetFlying](EN-UO-Topic-character-Part-2#uo-getflying)

[Character](EN-UO-Topic-character)

Checks if the character is currently flying. This is usually needed for Gargoyle: for example, before starting a route or before requesting to enable a flight. Answers the question “is my character flying now?” without argument. The command only reads the state: it does not enable flight, land or move the character.


<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](EN-UO-Topic-character-Part-2#uo-getfrozen)

[Character](EN-UO-Topic-character)

Checks the character's paralysis flag known to the client.


<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](EN-UO-Topic-items#uo-getgraphic)

[Items](EN-UO-Topic-items)

Reads the graphic of an item or body of a character and returns it in hexadecimal text.


<a id="api-uo-getinfo"></a>
### [UO.GetInfo](EN-UO-Topic-diagnostics-introspection#uo-getinfo)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Returns the character name only for the exact character selector.


<a id="api-uo-getint"></a>
### [UO.GetInt](EN-UO-Topic-character-Part-2#uo-getint)

[Character](EN-UO-Topic-character)

Reads the character's current Intelligence (INT).


<a id="api-uo-getlocked"></a>
### [UO.GetLocked](EN-UO-Topic-items#uo-getlocked)

[Items](EN-UO-Topic-items)

Checks mobile paralysis.


<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](EN-UO-Topic-world-geometry#uo-getmapcell)

[World & Geometry](EN-UO-Topic-world-geometry)

Reads graphic, height and land flags in one map cell.


<a id="api-uo-getmobile"></a>
### [UO.GetMobile](EN-UO-Topic-mobiles#uo-getmobile)

[Characters and creatures](EN-UO-Topic-mobiles)

Collects a compact record of properties one by one ID.


<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](EN-UO-Topic-mobiles#uo-getmobiles)

[Characters and creatures](EN-UO-Topic-mobiles)

Gets an array ID of matching loaded characters/NPC. It is needed when the script needs to check several targets, select its own, calculate the environment, or add its own condition before an action.


<a id="api-uo-getname"></a>
### [UO.GetName](EN-UO-Topic-items#uo-getname)

[Items](EN-UO-Topic-items)

Reads the name of an item or character known to the client.


<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](EN-UO-Topic-character-Part-2#uo-getparalisa)

[Character](EN-UO-Topic-character)

Checks the character's paralysis flag known to the client.


<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](EN-UO-Topic-character-Part-2#uo-getparalysed)

[Character](EN-UO-Topic-character)

Checks the character's paralysis flag known to the client.


<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](EN-UO-Topic-character-Part-2#uo-getparalyzed)

[Character](EN-UO-Topic-character)

Checks the character's paralysis flag known to the client.


<a id="api-uo-getparent"></a>
### [UO.GetParent](EN-UO-Topic-containers#uo-getparent)

[Containers](EN-UO-Topic-containers)

Reads the item's immediate parent.


<a id="api-uo-getprice"></a>
### [UO.GetPrice](EN-UO-Topic-shops-vendors#uo-getprice)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Reads the Item.Price known to the client for a serial item.


<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](EN-UO-Topic-items#uo-getquantity)

[Items](EN-UO-Topic-items)

Reads the number of units in one item stack.


<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](EN-UO-Topic-quests-virtues#uo-getquestarrow)

[Quests & Virtues](EN-UO-Topic-quests-virtues)

Reads the position of the server task arrow. Allows the script to know where the arrow received from the server is pointing; She doesn't read the Track command.


<a id="api-uo-getresist"></a>
### [UO.GetResist](EN-UO-Topic-character-Part-2#uo-getresist)

[Character](EN-UO-Topic-character)

Reads one of your character's resistances using a numeric or string selector.


<a id="api-uo-getrun"></a>
### [UO.GetRun](EN-UO-Topic-movement#uo-getrun)

[Movement](EN-UO-Topic-movement)

Checks the running flag in the last known direction mobile.


<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](EN-UO-Topic-character-Part-3#uo-getstatlockstate)

[Character](EN-UO-Topic-character)

Reads the local characteristic change mode.


<a id="api-uo-getstr"></a>
### [UO.GetStr](EN-UO-Topic-character-Part-3#uo-getstr)

[Character](EN-UO-Topic-character)

Reads the current power (Strength, Str) of the character.


<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](EN-UO-Topic-world-geometry#uo-getsurfacez)

[World & Geometry](EN-UO-Topic-world-geometry)

Reads the average height of the ground surface in a cell.


<a id="api-uo-gettitle"></a>
### [UO.GetTitle](EN-UO-Topic-character-Part-3#uo-gettitle)

[Character](EN-UO-Topic-character)

Reads the character's title known to the client: for example, profession or signature after the name.


<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](EN-UO-Topic-items#uo-gettooltip)

[Items](EN-UO-Topic-items)

Reads the finished object properties text from OPL. GetTooltip and GetCliloc are synonyms.


<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](EN-UO-Topic-items#uo-gettooltiprec)

[Items](EN-UO-Topic-items)

Reads structured properties: cliloc ID and parameters of each entry OPL.


<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](EN-UO-Topic-localization#uo-getusercodepage)

[Localization](EN-UO-Topic-localization)

Returns Encoding.Default.CodePage without reading profile settings.


<a id="api-uo-getword"></a>
### [UO.GetWord](EN-UO-Topic-files-json-data#uo-getword)

[Files / JSON / Data](EN-UO-Topic-files-json-data)

Gets a single word or field from text. Useful for parsing coordinates, a list of priorities, or saved script settings.


<a id="api-uo-ground"></a>
### [UO.Ground](EN-UO-Topic-containers#uo-ground)

[Containers](EN-UO-Topic-containers)

Returns a special land designator for the search container parameter or transfer destination.


<a id="api-uo-help"></a>
### [UO.Help](EN-UO-Topic-diagnostics-introspection#uo-help)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](EN-UO-Topic-client-ui#uo-helprequest)

[Client UI](EN-UO-Topic-client-ui)

Requests the server help menu.


<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](EN-UO-Topic-conversion-compatibility#uo-hex2int)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Converts a numeric value or numeric text to an int.


<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](EN-UO-Topic-http#uo-http_body)

[HTTP](EN-UO-Topic-http)

Reads the text of the last HTTP-response of this script. For example, after HTTP_Get you can parse JSON with settings or compare the response of your service with the expected string. The reading itself does not go to the network.


<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](EN-UO-Topic-http#uo-http_get)

[HTTP](EN-UO-Topic-http)

Loads data on HTTP/HTTPS. Suitable for reading settings from your service or receiving a file; does not manage the game connection or run downloaded code.


<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](EN-UO-Topic-http#uo-http_header)

[HTTP](EN-UO-Topic-http)

Reads the headers of the last HTTP response of this script: for example, Content-Type, to find out the declared data format. This is not the response body, request headers, or numeric code HTTP.


<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](EN-UO-Topic-http#uo-http_post)

[HTTP](EN-UO-Topic-http)

Sends a text to its HTTP service using the POST method and returns the response text. For example, a script can report a route stop. This is not a ready-made Telegram/Discord command: their protocol, authorization and request format require separate support.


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

Encodes the 32-bit number serial with the letters A..Z for EasyUO.


<a id="api-uo-inparty"></a>
### [UO.InParty](EN-UO-Topic-party#uo-inparty)

[Party](EN-UO-Topic-party)

Checks the presence of a current group based on the client's Party status.


<a id="api-uo-int"></a>
### [UO.Int](EN-UO-Topic-character-Part-3#uo-int)

[Character](EN-UO-Topic-character)

Reads the character's current Intelligence (INT).


<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](EN-UO-Topic-conversion-compatibility#uo-int2hex)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Formats an int as a hexadecimal serial string.


<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](EN-UO-Topic-party#uo-invitetoparty)

[Party](EN-UO-Topic-party)

Requests an invitation for a character to join the group.


<a id="api-uo-isfemale"></a>
### [UO.IsFemale](EN-UO-Topic-character-Part-3#uo-isfemale)

[Character](EN-UO-Topic-character)

Checks the sign of female gender mobile.


<a id="api-uo-isflying"></a>
### [UO.IsFlying](EN-UO-Topic-character-Part-3#uo-isflying)

[Character](EN-UO-Topic-character)

Checks if the character is currently flying. This is usually needed for Gargoyle: for example, before starting a route or before requesting to enable a flight. Answers the question “is my character flying now?” without argument. The command only reads the state: it does not enable flight, land or move the character.


<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](EN-UO-Topic-character-Part-3#uo-isfrozen)

[Character](EN-UO-Topic-character)

Checks the character's paralysis flag known to the client.


<a id="api-uo-ishouse"></a>
### [UO.IsHouse](EN-UO-Topic-multis-houses#uo-ishouse)

[Multis & Houses](EN-UO-Topic-multis-houses)

Checks the multi flag for a loaded object: a house, a ship, or another multi-tile structure.


<a id="api-uo-ismovable"></a>
### [UO.IsMovable](EN-UO-Topic-items#uo-ismovable)

[Items](EN-UO-Topic-items)

Checks local signs of portability of a known item using the Classic UO selection rules.


<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](EN-UO-Topic-character-Part-3#uo-isparalysed)

[Character](EN-UO-Topic-character)

Checks the character's paralysis flag known to the client.


<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](EN-UO-Topic-character-Part-3#uo-isparalyzed)

[Character](EN-UO-Topic-character)

Checks the character's paralysis flag known to the client.


<a id="api-uo-isrunning"></a>
### [UO.IsRunning](EN-UO-Topic-movement#uo-isrunning)

[Movement](EN-UO-Topic-movement)

Checks the running flag in the last known direction mobile.


<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](EN-UO-Topic-character-Part-3#uo-isyellowhits)

[Character](EN-UO-Topic-character)

Checks the yellow health bar flag mobile.


<a id="api-uo-keypress"></a>
### [UO.KeyPress](EN-UO-Topic-mouse-keyboard#uo-keypress)

[Mouse & Keyboard](EN-UO-Topic-mouse-keyboard)

Synthesizes one or more virtual-key presses.


<a id="api-uo-launch"></a>
### [UO.Launch](EN-UO-Topic-scripts-runtime#uo-launch)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-light"></a>
### [UO.Light](EN-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Locally sets the overall illumination of the client.


<a id="api-uo-lineid"></a>
### [UO.LineID](EN-UO-Topic-journal#uo-lineid)

[Journal](EN-UO-Topic-journal)

Returns the numeric serial of the author of the selected log entry.


<a id="api-uo-lineindex"></a>
### [UO.LineIndex](EN-UO-Topic-journal#uo-lineindex)

[Journal](EN-UO-Topic-journal)

Returns the current index of the selected entry, if it is still stored in the log.


<a id="api-uo-linename"></a>
### [UO.LineName](EN-UO-Topic-journal#uo-linename)

[Journal](EN-UO-Topic-journal)

Returns the author name of the selected journal entry.


<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](EN-UO-Topic-world-geometry-Part-2#uo-losoptions)

[World & Geometry](EN-UO-Topic-world-geometry)

Reads or saves the local parameter mask LOS runtime.


<a id="api-uo-mfgi"></a>
### [UO.MFGI](EN-UO-Topic-search-Part-2#uo-mfgi)

[Search](EN-UO-Topic-search)

Prints the current list of search results.


<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](EN-UO-Topic-mobiles#uo-mobilecanberenamed)

[Characters and creatures](EN-UO-Topic-mobiles)

Checks the client's known sign of the ability to rename mobile.


<a id="api-uo-morph"></a>
### [UO.Morph](EN-UO-Topic-client-ui#uo-morph)

[Client UI](EN-UO-Topic-client-ui)

Locally changes the current character's graphic.


<a id="api-uo-msg"></a>
### [UO.Msg](EN-UO-Topic-speech-chat#uo-msg)

[Speech & Chat](EN-UO-Topic-speech-chat)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](EN-UO-Topic-movement-Part-2#uo-opendoor)

[Movement](EN-UO-Topic-movement)

Requests the door to be opened for the character.


<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](EN-UO-Topic-character-Part-4#uo-paralyzed)

[Character](EN-UO-Topic-character)

Checks the character's paralysis flag known to the client.


<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](EN-UO-Topic-party#uo-partyacceptinvite)

[Party](EN-UO-Topic-party)

Accepts the saved invitation to the group.


<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](EN-UO-Topic-party#uo-partycanlootme)

[Party](EN-UO-Topic-party)

Changes whether party members are allowed to remove items from a corpse.


<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](EN-UO-Topic-party#uo-partydeclineinvite)

[Party](EN-UO-Topic-party)

Declines a saved group invitation.


<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](EN-UO-Topic-party#uo-partyleave)

[Party](EN-UO-Topic-party)

Requests the current character to leave the group.


<a id="api-uo-picking"></a>
### [UO.Picking](EN-UO-Topic-items-Part-2#uo-picking)

[Items](EN-UO-Topic-items)

Checks whether the client's cursor is occupied by a picked up item.


<a id="api-uo-playwav"></a>
### [UO.PlayWav](EN-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Plays a local audio file.


<a id="api-uo-predictedx"></a>
### [UO.PredictedX](EN-UO-Topic-movement-Part-2#uo-predictedx)

[Movement](EN-UO-Topic-movement)

Reads the predicted X coordinate after the character's already queued steps.


<a id="api-uo-predictedy"></a>
### [UO.PredictedY](EN-UO-Topic-movement-Part-2#uo-predictedy)

[Movement](EN-UO-Topic-movement)

Reads the predicted Y coordinate after the character's already queued steps.


<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](EN-UO-Topic-movement-Part-2#uo-predictedz)

[Movement](EN-UO-Topic-movement)

Reads the predicted Z height after the character's already queued steps.


<a id="api-uo-press"></a>
### [UO.Press](EN-UO-Topic-mouse-keyboard#uo-press)

[Mouse & Keyboard](EN-UO-Topic-mouse-keyboard)

Synthesizes one or more virtual-key presses.


<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](EN-UO-Topic-proxy#uo-proxyip)

[Proxy](EN-UO-Topic-proxy)

Reads the current profile's proxy address to verify the selected route before connecting.


<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](EN-UO-Topic-proxy#uo-proxyport)

[Proxy](EN-UO-Topic-proxy)

Reads the proxy port of the current profile to check the address/port pair.


<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](EN-UO-Topic-quests-virtues#uo-questrequest)

[Quests & Virtues](EN-UO-Topic-quests-virtues)

Requests the server task menu.


<a id="api-uo-random"></a>
### [UO.Random](EN-UO-Topic-files-json-data#uo-random)

[Files / JSON / Data](EN-UO-Topic-files-json-data)

Returns a random integer. The new form UO.Random(min, max) selects the number FROM min TO max inclusive. The previous form UO.Random(max) is retained: it selects from 0 to max−1. The result can be stored in a variable and used as a delay, coordinate, index or condition.


<a id="api-uo-rename"></a>
### [UO.Rename](EN-UO-Topic-mobiles#uo-rename)

[Characters and creatures](EN-UO-Topic-mobiles)

Requests a character/pet name change.


<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](EN-UO-Topic-mobiles#uo-renamemobile)

[Characters and creatures](EN-UO-Topic-mobiles)

Requests a character/pet name change.


<a id="api-uo-requeststats"></a>
### [UO.RequestStats](EN-UO-Topic-character-Part-4#uo-requeststats)

[Character](EN-UO-Topic-character)

Requests the character's status via serial.


<a id="api-uo-resend"></a>
### [UO.Resend](EN-UO-Topic-client-connection#uo-resend)

[Client & Connection](EN-UO-Topic-client-connection)

Sends a request to resync the world.


<a id="api-uo-salute"></a>
### [UO.Salute](EN-UO-Topic-speech-chat#uo-salute)

[Speech & Chat](EN-UO-Topic-speech-chat)

Requests a greeting animation.


<a id="api-uo-scanint"></a>
### [UO.ScanInt](EN-UO-Topic-conversion-compatibility#uo-scanint)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Finds the first signed double/hex number in the string, starting at position.


<a id="api-uo-set"></a>
### [UO.Set](EN-UO-Topic-profiles-configuration#uo-set)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Changes one of three legacy settings.


<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](EN-UO-Topic-character-Part-4#uo-setarextparams)

[Character](EN-UO-Topic-character)

Specifies a server from the list of shards and a character for subsequent login. Useful when the script needs to be reconnected by a certain character of the same account.


<a id="api-uo-setarm"></a>
### [UO.SetArm](EN-UO-Topic-character-Part-4#uo-setarm)

[Character](EN-UO-Topic-character)

Remembers the current weapon and shield in a named set.


<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](EN-UO-Topic-shops-vendors#uo-setautobuydelay)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Sets the automatic purchase delay and saves the current profile.


<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](EN-UO-Topic-shops-vendors#uo-setautoselldelay)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Sets the automatic sale delay and saves the current profile.


<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](EN-UO-Topic-search-Part-2#uo-setbadlocation)

[Search](EN-UO-Topic-search)

Adds X/Y to the list of prohibited cells for the following routes MoveXY, MoveXYZ and requests GetPathArray/GetPathArray3D.


<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](EN-UO-Topic-containers#uo-setcatchbag)

[Containers](EN-UO-Topic-containers)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-setdefault"></a>
### [UO.SetDefault](EN-UO-Topic-profiles-configuration#uo-setdefault)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Saves the named alias serial in the runtime state.


<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](EN-UO-Topic-profiles-configuration#uo-seteasyuo)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Writes a string value to the Windows registry EasyUO.


<a id="api-uo-setevent"></a>
### [UO.SetEvent](EN-UO-Topic-scripts-runtime#uo-setevent)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Enables or disables monitoring of changes in the character's state and allows you to select a one-time or repeating reaction. For example, you can cancel the remaining target once after death or receive warnings about low stamina. The handler is specified separately from the condition; the main script should continue to execute UO.Wait.


<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](EN-UO-Topic-scripts-runtime#uo-seteventproc)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Designates a procedure that the client will run when an observed state changes: for example, when health is lost, mana changes, or a new mobile appears. Allows you to separate the reaction from the main cycle. Registration itself does not run anything: The main script must remain active; C#-control points, WaitAsync and UO.Wait handle events.


<a id="api-uo-setrec"></a>
### [UO.SetRec](EN-UO-Topic-record-playback#uo-setrec)

[Record / Playback](EN-UO-Topic-record-playback)

Prepares the recording of the next legacy command UO.


<a id="api-uo-setseason"></a>
### [UO.SetSeason](EN-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Locally changes the displayed season.


<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](EN-UO-Topic-client-ui#uo-setshowz)

[Client UI](EN-UO-Topic-client-ui)

Changes the local flag showZ runtime.


<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](EN-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](EN-UO-Topic-client-ui)

Changes the local flag SilentMode runtime.


<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](EN-UO-Topic-character-Part-4#uo-setstatlockstate)

[Character](EN-UO-Topic-character)

Requests a change to the characteristic mode.


<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](EN-UO-Topic-character-Part-4#uo-setstatstate)

[Character](EN-UO-Topic-character)

Requests a change to the characteristic mode.


<a id="api-uo-shardname"></a>
### [UO.ShardName](EN-UO-Topic-client-connection#uo-shardname)

[Client & Connection](EN-UO-Topic-client-connection)

Reads the shard name.


<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](EN-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[Conversion & Compatibility](EN-UO-Topic-conversion-compatibility)

Always rejects an attempt to shutdown Windows from a script.


<a id="api-uo-snap"></a>
### [UO.Snap](EN-UO-Topic-client-ui#uo-snap)

[Client UI](EN-UO-Topic-client-ui)

Saves a snapshot of the client's graphics window.


<a id="api-uo-snoop"></a>
### [UO.Snoop](EN-UO-Topic-skills#uo-snoop)

[Skills](EN-UO-Topic-skills)

Uses a container/object, typically requesting that it be opened.


<a id="api-uo-sound"></a>
### [UO.Sound](EN-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Plays sound on ID from client resources.


<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](EN-UO-Topic-skills#uo-stealthcnt)

[Skills](EN-UO-Topic-skills)

Reads the character's local stealth offset counter.


<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](EN-UO-Topic-diagnostics-introspection#uo-clientinfo)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Reads brief information about the running client.


<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Character](EN-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](EN-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](EN-UO-Topic-sound-visual-environment)

Reads the saved mark TicksAnim.


<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](EN-UO-Topic-items-Part-2#uo-ticksuse)

[Items](EN-UO-Topic-items)

Reads the saved mark TicksUse.


<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](EN-UO-Topic-character-Part-4#uo-togglefly)

[Character](EN-UO-Topic-character)

Requests switching the flight of your own Gargoyle: from ground to flight, from flight to ground. This is an action, and UO.Flying() only checks the status. The command will be useful before a route that requires a certain mode.


<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](EN-UO-Topic-character-Part-5#uo-unsetarm)

[Character](EN-UO-Topic-character)

Removes an entry for a named weapon set without disarming the character.


<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](EN-UO-Topic-containers#uo-unsetcatchbag)

[Containers](EN-UO-Topic-containers)

Clears the receiving container for Grab.


<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](EN-UO-Topic-items-Part-2#uo-usefromground)

[Items](EN-UO-Topic-items)

Searches for an object of the given graphic on the ground/in the world and immediately calls its application. Typically used for nearby objects, such as opening a backpack. An important feature of this runtime: the search is based on FindType and can also find mobile with the same body; This is not strictly an item-only selection. For items with an explicit radius and closest selection, use UseType(..., ground, ...).


<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](EN-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[Character](EN-UO-Topic-character)

Uses the specified serial via bridge.UseObject, usually opening the character's paperdoll.


<a id="api-uo-useproxy"></a>
### [UO.UseProxy](EN-UO-Topic-proxy#uo-useproxy)

[Proxy](EN-UO-Topic-proxy)

Checks whether this session is configured to connect through a proxy.


<a id="api-uo-userec"></a>
### [UO.UseRec](EN-UO-Topic-record-playback#uo-userec)

[Record / Playback](EN-UO-Topic-record-playback)

Repeats the saved legacy command UO.


<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](EN-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[Character](EN-UO-Topic-character)

Uses the current character, usually opening a paperdoll.


<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](EN-UO-Topic-quests-virtues#uo-usevirtue)

[Quests & Virtues](EN-UO-Topic-quests-virtues)

Requests the application of virtue.


<a id="api-uo-version"></a>
### [UO.Version](EN-UO-Topic-diagnostics-introspection#uo-version)

[Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection)

Prints the name and runtime version of the product.
<!-- EXECUTION-OWNERSHIP -->

## Execution state and gameplay settings

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

The graphical C# IDE checkbox controls the editor, not engine execution. Explicit session-module permission in Manager is a separate control.

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)
