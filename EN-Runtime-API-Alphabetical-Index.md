[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# Game API UO: alphabetical index

[Game client events](EN-CSharp-Events#uo-client-events)



[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

All registered C#-names are presented on separate cards. The case of the name in C# is significant; the signature and acceptable values ​​are given in the card.

[When to use UO commands](EN-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](#uo-letter-a) · [B](#uo-letter-b) · [C](#uo-letter-c) · [D](#uo-letter-d) · [E](#uo-letter-e) · [F](#uo-letter-f) · [G](#uo-letter-g) · [H](#uo-letter-h) · [I](#uo-letter-i) · [J](#uo-letter-j) · [K](#uo-letter-k) · [L](#uo-letter-l) · [M](#uo-letter-m) · [N](#uo-letter-n) · [O](#uo-letter-o) · [P](#uo-letter-p) · [Q](#uo-letter-q) · [R](#uo-letter-r) · [S](#uo-letter-s) · [T](#uo-letter-t) · [U](#uo-letter-u) · [V](#uo-letter-v) · [W](#uo-letter-w) · [X](#uo-letter-x) · [Y](#uo-letter-y) · [Z](#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](EN-UO-Topic-client-ui#uo-activatehandle) — Requests Windows/SDL to bring the current client window to the front.
- [UO.AddChatUserIgnore](EN-UO-Topic-speech-chat#uo-addchatuserignore) — Adds the sender's name to the local log message filtering list. The filter operates on this client and does not send a request to the server.
- [UO.AddDir](EN-UO-Topic-movement#uo-adddir) — The value is added to the list `AddDir` of the current runtime state.
- [UO.AddFigure](EN-UO-Topic-client-ui#uo-addfigure) — Adds a local figure to the ClassicUO world map and returns its ID. The figure is stored on the client side, the game server is not notified.
- [UO.AddFindList](EN-UO-Topic-search#uo-addfindlist) — Adds the type/hue rule to the named set for UO.FindList.
- [UO.AddGate](EN-UO-Topic-magic#uo-addgate) — The value is added to the list `AddGate` of the current runtime state. In ClassicUO, this compatibility-list does not trigger a game action and does not have a documented public getter to read.
- [UO.AddGumpIgnoreByID](EN-UO-Topic-gumps#uo-addgumpignorebyid) — Adds the numeric ID gump to the local exception list used by `UO.GetGumpInfo`.
- [UO.AddGumpIgnoreBySerial](EN-UO-Topic-gumps#uo-addgumpignorebyserial) — Adds serial gump to the local exception list used by `UO.GetGumpInfo`.
- [UO.AddIgnoreList](EN-UO-Topic-search#uo-addignorelist) — Prepares a named set of things that should be skipped when searching: for example, do not select gold or do not select things of a certain color.
- [UO.AddJournalIgnore](EN-UO-Topic-journal#uo-addjournalignore) — Adds a local text filter for ClassicUO game log entries.
- [UO.AddObject](EN-UO-Topic-items#uo-addobject) — Stores a named serial object for later use by scripts. The two-argument form specifies the object immediately; one-argument triggers the selection of an object by the cursor.
- [UO.AddRecall](EN-UO-Topic-magic#uo-addrecall) — The value is added to the list `AddRecall` of the current runtime state.
- [UO.AddStep](EN-UO-Topic-movement#uo-addstep) — Each call adds a string representation of the argument to the list `AddStep` of the current runtime state.
- [UO.AddToJournal](EN-UO-Topic-journal#uo-addtojournal) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.AddToSystemJournal](EN-UO-Topic-journal#uo-addtosystemjournal) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.AddToSystemJournalEx](EN-UO-Topic-journal#uo-addtosystemjournalex) — Outputs a local line to the game window and log with an approximate display of the specified design. Useful for distinguishable script diagnostic messages.
- [UO.AddType](EN-UO-Topic-items#uo-addtype) — Stores a friendly name for the item or body graphic type mobile.
- [UO.AddUserStatic](EN-UO-Topic-world-geometry#uo-adduserstatic) — Adds a custom static entry to the local script state.
- [UO.Alarm](EN-UO-Topic-sound-visual-environment#uo-alarm) — Prints the word Alarm to the local ClassicUO syslog. Use as a note about the occurrence of a condition in the script.
- [UO.Alive](EN-UO-Topic-character#uo-alive) — Checks for the presence of an object without a sign of death.
- [UO.AllPrice](EN-UO-Topic-shops-vendors#uo-allprice) — Enables automatic price entry after placing an item in your vendor's inventory.
- [UO.AlwaysRun](EN-UO-Topic-movement#uo-alwaysrun) — always-running policy of this execution.
- [UO.ApiNameExists](EN-UO-Topic-diagnostics-introspection#uo-apinameexists) — Checks the registration of the name of the native function being called.
- [UO.ApiParameterExists](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists) — Checks whether a runtime value or named object is registered.
- [UO.ApiSignatureExists](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists) — Tests the registration of a name with the given number of arguments.
- [UO.Arm](EN-UO-Topic-character#uo-arm) — Restores a previously saved named set of weapons and shields.
- [UO.Armor](EN-UO-Topic-character#uo-armor) — Reads the current character's resistance field: physical armor/resistance.
- [UO.Attack](EN-UO-Topic-combat#uo-attack) — Directs an attack request to a specific serial. Suitable when the target has already been selected by the user or found by another team; There is no independent search by clothing/distance here.
- [UO.AttackNearest](EN-UO-Topic-combat#uo-attacknearest) — Selects one suitable combat target and passes it to the attack handler. Filters limit acceptable characters; custom classMask sets equipment and class priority, nearest — choice within a class.
- [UO.AutoBuy](EN-UO-Topic-shops-vendors#uo-autobuy) — Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.
- [UO.AutoBuyDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — Read without arguments; change with one argument — automatic-buy delay.
- [UO.AutoBuyEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — Read without arguments; change with one argument — automatic buying.
- [UO.AutoBuyEx](EN-UO-Topic-shops-vendors#uo-autobuyex) — Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.
- [UO.AutoBuyLists](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — Read without arguments; change with one argument — buy-rule lists.
- [UO.AutoBuyRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — Read without arguments; change with one argument — buy rules.
- [UO.AutoCloseDoorDelayMs](EN-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — Read without arguments; change with one argument — door-close delay.
- [UO.AutoCloseDoors](EN-UO-Topic-gameplay-settings#uo-autoclosedoors) — Read without arguments; change with one argument — closing doors behind the player.
- [UO.AutoloadFile](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — Read without arguments; change with one argument — startup-file selection.
- [UO.AutoLootBagSerial](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — Read without arguments; change with one argument — loot destination bag.
- [UO.AutoLootDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — Read without arguments; change with one argument — loot delay.
- [UO.AutoLootEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — Read without arguments; change with one argument — automatic looting.
- [UO.AutoLootFromGround](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — Read without arguments; change with one argument — looting from the ground.
- [UO.AutoLootLists](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — Read without arguments; change with one argument — loot-rule lists.
- [UO.AutoLootRange](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — Read without arguments; change with one argument — loot radius.
- [UO.AutoLootRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — Read without arguments; change with one argument — loot rules.
- [UO.AutoMenu](EN-UO-Topic-menus-context-menus#uo-automenu) — On update, the client looks for an open menu containing `prompt` in its title and an item containing `choice`, ignoring case.
- [UO.AutoNavigateAroundObstacles](EN-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — Read without arguments; change with one argument — obstacle avoidance for Step commands.
- [UO.AutoSell](EN-UO-Topic-shops-vendors#uo-autosell) — Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.
- [UO.AutoSellDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — Read without arguments; change with one argument — automatic-sell delay.
- [UO.AutoSellEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — Read without arguments; change with one argument — automatic selling.
- [UO.AutoSellLists](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — Read without arguments; change with one argument — sell-rule lists.
- [UO.AutoSellRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — Read without arguments; change with one argument — sell rules.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](EN-UO-Topic-containers#uo-backpack) — Returns the ID of the current character's equipped backpack.
- [UO.BandageSelf](EN-UO-Topic-combat#uo-bandageself) — Places the character as UO.Wait-target and uses a bandage of type `0x0E21` selected from the backpack. The operation is sent by the client and executed asynchronously by the server.
- [UO.BookClearText](EN-UO-Topic-books#uo-bookcleartext) — Removes text from all pages of an open editable book, preserving the title and author.
- [UO.BookGetPageText](EN-UO-Topic-books#uo-bookgetpagetext) — Reads the text of one page of the last opened book.
- [UO.BookSetHeader](EN-UO-Topic-books#uo-booksetheader) — Specifies the title and author of the open editable book.
- [UO.BookSetPageText](EN-UO-Topic-books#uo-booksetpagetext) — Replaces the text of one page of an open editable book.
- [UO.BookSetText](EN-UO-Topic-books#uo-booksettext) — Writes text from the first page of an open editable book.
- [UO.Bow](EN-UO-Topic-speech-chat#uo-bow) — Sends the bow character's action via GameActions.EmoteAction.
- [UO.Buy](EN-UO-Topic-shops-vendors#uo-buy) — Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](EN-UO-Topic-movement#uo-calcdir) — Calculates the direction from one world point to another. The character does not move.
- [UO.CallSub](EN-UO-Topic-scripts-runtime#uo-callsub) — Launches the C# delegate previously registered in the current execution via RegisterRoutine(name, handler).
- [UO.CancelAllMenuHooks](EN-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) — Removes all registered automatic hooks from old client server menus.
- [UO.CancelGump](EN-UO-Topic-gumps#uo-cancelgump) — Closes the selected server gump via a compatible resolver CloseSimpleGump.
- [UO.CancelMenu](EN-UO-Topic-menus-context-menus#uo-cancelmenu) — Removes all registered automatic hooks from old client server menus.
- [UO.CancelMove](EN-UO-Topic-movement#uo-cancelmove) — Disables allowing further movement by the script via MoveOff.
- [UO.CancelTarget](EN-UO-Topic-targeting#uo-canceltarget) — Cancels the active cursor and clears prepared crosshair responses.
- [UO.CancelTrade](EN-UO-Topic-trade#uo-canceltrade) — Cancels the selected exchange and closes its window.
- [UO.CancelWaitTarget](EN-UO-Topic-targeting#uo-cancelwaittarget) — Clears prepared crosshair responses.
- [UO.CanChangeName](EN-UO-Topic-mobiles#uo-canchangename) — Checks the client's known sign of the ability to rename mobile.
- [UO.Cast](EN-UO-Topic-magic#uo-cast) — Requests the use of a spell by name. Exactly one parameter: spellName, for example UO.Cast("Heal").
- [UO.CastAbility](EN-UO-Topic-magic#uo-castability) — Toggles the currently selected ability of the current weapon via UseAbility: Calling an already selected ability again deselects it.
- [UO.CastToObject](EN-UO-Topic-magic#uo-casttoobject) — Places a waiting object target and sends a spell by name or numeric ID.
- [UO.ChangeJournalLength](EN-UO-Topic-journal#uo-changejournallength) — Changes the client log history limit that is retained.
- [UO.ChangeProfile](EN-UO-Topic-profiles-configuration#uo-changeprofile) — Changes the selected profile for the next self-client connection when the session is disconnected.
- [UO.CharacterTitle](EN-UO-Topic-character#uo-charactertitle) — Reads the character's title.
- [UO.CharName](EN-UO-Topic-character#uo-charname) — Reads the character's name.
- [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) — Creates an inscription visible only to you above the loaded object: for example, a mark of the selected target or a warning above your character.
- [UO.CharTitle](EN-UO-Topic-character#uo-chartitle) — Reads the character's title.
- [UO.CheckLag](EN-UO-Topic-client-connection#uo-checklag) — Checks whether a fresh response from the game server has been received within the allotted time. Convenient before continuing the script after a network delay.
- [UO.CheckLOS](EN-UO-Topic-world-geometry#uo-checklos) — Checks the local passability of a line between two map points via CheckPortableLineOfSight.
- [UO.CircleTrans](EN-UO-Topic-client-ui#uo-circletrans) — Reads or changes the active profile's transparency circle setting.
- [UO.ClearBadLocationList](EN-UO-Topic-search#uo-clearbadlocationlist) — Deletes all pairs saved by SetBadLocation.
- [UO.ClearBadObjectList](EN-UO-Topic-search#uo-clearbadobjectlist) — Removes all type/hue/radius rules added by SetBadObject in the current runtime.
- [UO.ClearChatUserIgnore](EN-UO-Topic-speech-chat#uo-clearchatuserignore) — Removes all case-insensitive sender name filters JournalManager.
- [UO.ClearClassMask](EN-UO-Topic-combat#uo-clearclassmask) — Removes one custom equipment rule or all rules of the current script runtime. Useful before reconfiguring sets or disabling temporary priority.
- [UO.ClearContextMenu](EN-UO-Topic-menus-context-menus#uo-clearcontextmenu) — Removes the current local context menu model.
- [UO.ClearFigures](EN-UO-Topic-client-ui#uo-clearfigures) — Deletes all custom map shapes and their runtime entries.
- [UO.ClearFindList](EN-UO-Topic-search#uo-clearfindlist) — Removes the definitions of one named search set or all sets AddFindList of the current runtime. Used before re-configuring filters to prevent rules from piling up.
- [UO.ClearGumpsIgnore](EN-UO-Topic-gumps#uo-cleargumpsignore) — Clears both sets of ignored gump ID and gump serial runtime.
- [UO.ClearIgnoreList](EN-UO-Topic-search#uo-clearignorelist) — Resets search exceptions. With a name - only one set of type/hue. Without arguments - all named sets and all serial added via Ignore. It is useful to start a new sort with clean rules.
- [UO.ClearInfoWindow](EN-UO-Topic-client-ui#uo-clearinfowindow) — Clears the lines of the client text window.
- [UO.ClearJournal](EN-UO-Topic-journal#uo-clearjournal) — Removes lines from the shared local log.
- [UO.ClearJournalIgnore](EN-UO-Topic-journal#uo-clearjournalignore) — Removes all text filters JournalManager.
- [UO.ClearShopList](EN-UO-Topic-shops-vendors#uo-clearshoplist) — Clears this owner’s buy/sell rules and disables both automations. List definitions and loot rules remain. The command does not cancel a request already sent to the server.
- [UO.ClearSystemJournal](EN-UO-Topic-journal#uo-clearsystemjournal) — Removes lines with author name System.
- [UO.ClearUserStatics](EN-UO-Topic-world-geometry#uo-clearuserstatics) — Removes all user static runtime entries and local static manager objects.
- [UO.Click](EN-UO-Topic-mouse-keyboard#uo-click) — Sends a single click on an object via GameActions.SingleClick.
- [UO.ClickOnObject](EN-UO-Topic-items#uo-clickonobject) — Sends a single click on an object via GameActions.SingleClick.
- [UO.ClientHide](EN-UO-Topic-client-ui#uo-clienthide) — Hides by serial a loaded item or other character only in the ClassicUO display, including containers, paperdoll and equipped items.
- [UO.ClientInfo](EN-UO-Topic-diagnostics-introspection#uo-clientinfo) — Reads brief information about the running client.
- [UO.ClientMarkChar](EN-UO-Topic-client-ui#uo-clientmarkchar) — Updates client labels LastTarget and/or LastAttack.
- [UO.ClientPath](EN-UO-Topic-profiles-configuration#uo-clientpath) — Returns the client installation/executable directory.
- [UO.ClientPrint](EN-UO-Topic-client-ui#uo-clientprint) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.ClientPrintEx](EN-UO-Topic-client-ui#uo-clientprintex) — Creates an inscription visible only to you above the loaded object: for example, a mark of the selected target or a warning above your character.
- [UO.ClientProfilePath](EN-UO-Topic-profiles-configuration#uo-clientprofilepath) — Returns the current client profile directory.
- [UO.ClientRequestObjectTarget](EN-UO-Topic-targeting#uo-clientrequestobjecttarget) — Opens a local crosshair for manually selecting an item or character.
- [UO.ClientRequestTileTarget](EN-UO-Topic-targeting#uo-clientrequesttiletarget) — Opens a local crosshair for manually selecting a point/tile or object.
- [UO.ClientTargetResponse](EN-UO-Topic-targeting#uo-clienttargetresponse) — Copies the result of the last local ClientRequest* to an array.
- [UO.ClientTargetResponsePresent](EN-UO-Topic-targeting#uo-clienttargetresponsepresent) — Checks whether a response was received to the last local select request.
- [UO.CloseClientGump](EN-UO-Topic-gumps#uo-closeclientgump) — Removes local server gumps whose ServerSerial matches the passed ID.
- [UO.CloseClientUIWindow](EN-UO-Topic-client-ui#uo-closeclientuiwindow) — Closes the local client window of the specified type for a specific object.
- [UO.CloseHandle](EN-UO-Topic-client-ui#uo-closehandle) — Requests the current client application to exit via Client.Game.Exit.
- [UO.CloseMenu](EN-UO-Topic-menus-context-menus#uo-closemenu) — Cancels all active old server menus via CancelForBadNewbie.
- [UO.CloseSimpleGump](EN-UO-Topic-client-ui#uo-closesimplegump) — Locally closes a server gump that is allowed to be closed by a strict index.
- [UO.CloseUO](EN-UO-Topic-client-connection#uo-closeuo) — Requests the current client application to exit via Client.Game.Exit.
- [UO.ColdResist](EN-UO-Topic-character#uo-coldresist) — Reads the current character's resistance field: cold.
- [UO.ColorPrint](EN-UO-Topic-client-ui#uo-colorprint) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.CommandPrefix](EN-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — Read without arguments; change with one argument — chat-command prefix.
- [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor) — Sets UO hue for subsequent system messages of this script runtime.
- [UO.ConfirmTrade](EN-UO-Topic-trade#uo-confirmtrade) — Sets the custom consent flag on the selected exchange.
- [UO.Connect](EN-UO-Topic-client-connection#uo-connect) — Requests connection or reconnection of the current client session.
- [UO.Connected](EN-UO-Topic-client-connection#uo-connected) — Checks if the current session is in the game world and if its game connection is open. Use before a character action or while waiting for entry.
- [UO.ConnectedTime](EN-UO-Topic-client-connection#uo-connectedtime) — Returns the calendar stamp of the character's last successful entry into the world. Helps you understand if the connection has changed while waiting or pausing before continuing the same task.
- [UO.ConsoleEntryReply](EN-UO-Topic-menus-context-menus#uo-consoleentryreply) — Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.
- [UO.ConsoleEntryUnicodeReply](EN-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) — Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.
- [UO.ConsolePrint](EN-UO-Topic-client-ui#uo-consoleprint) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.ContainerOf](EN-UO-Topic-containers#uo-containerof) — Reads the item's immediate parent.
- [UO.ContainerOff](EN-UO-Topic-containers#uo-containeroff) — Resets the designated receiving runtime container.
- [UO.ConvertIntegerToFlags](EN-UO-Topic-world-geometry#uo-convertintegertoflags) — Parses a numeric mask of tile flags into an array of enumeration names TileFlag.
- [UO.Count](EN-UO-Topic-search#uo-count) — Performs a search and summarizes the units of found items.
- [UO.CountEx](EN-UO-Topic-search#uo-countex) — Returns item units directly inside the container, without traversing nested bags.
- [UO.CountGround](EN-UO-Topic-search#uo-countground) — Performs a search and summarizes the units of found items.

<a name="uo-letter-d"></a>

## D

- [UO.Date](EN-UO-Topic-scripts-runtime#uo-date) — Reads the local calendar date of the computer with the number YYMMDD. Useful for naming a daily series of activities or detecting date changes.
- [UO.Dead](EN-UO-Topic-character#uo-dead) — Checks character death.
- [UO.DeleteFindList](EN-UO-Topic-search#uo-deletefindlist) — Removes all definitions that match the specified list, list/type, or list/type/color prefix. Allows you to remove one type of item or a specific hue, while maintaining the rest of the set rules.
- [UO.DeleteIgnoreList](EN-UO-Topic-search#uo-deleteignorelist) — Removes the entire named filter or selected rules within it. Use when a certain type or hue needs to be allowed back into the search, while keeping other exceptions.
- [UO.DeleteJournal](EN-UO-Topic-journal#uo-deletejournal) — Removes lines from the shared local log.
- [UO.DeleteObject](EN-UO-Topic-items#uo-deleteobject) — Removes the stored object name from the runtime table.
- [UO.Dex](EN-UO-Topic-character#uo-dex) — Reads the character's current Dexterity, DEX.
- [UO.Dexterity](EN-UO-Topic-character#uo-dexterity) — Reads the character's current Dexterity, DEX.
- [UO.Dir](EN-UO-Topic-movement#uo-dir) — Reads the character direction from the client model.
- [UO.Direction](EN-UO-Topic-movement#uo-direction) — Reads the character direction from the client model.
- [UO.Disarm](EN-UO-Topic-character#uo-disarm) — Removes weapons and shields from hands: layers 1 and 2. Does not affect clothing.
- [UO.Disconnect](EN-UO-Topic-client-connection#uo-disconnect) — Disconnects the current or installed client transport and prepares scripts for reconnection.
- [UO.DisconnectedTime](EN-UO-Topic-client-connection#uo-disconnectedtime) — Returns the calendar stamp of the last time the game connection was lost.
- [UO.Dismount](EN-UO-Topic-character#uo-dismount) — Mount and Dismount send a protocol use-object request without a manual double-click or the war-mode attack policy.
- [UO.Dist](EN-UO-Topic-world-geometry#uo-dist) — Calculates the distance in cells between two world points: the greatest of the absolute differences between X and Y.
- [UO.Drag](EN-UO-Topic-items#uo-drag) — Raises a specific item to the cursor; a separate four-argument form drags the mouse in a Windows window.
- [UO.DragItem](EN-UO-Topic-items#uo-dragitem) — Picks up a specific item and remembers it for DropItem this runtime.
- [UO.Dress](EN-UO-Topic-character#uo-dress) — Restores a previously saved named clothing set.
- [UO.DressSavedSet](EN-UO-Topic-character#uo-dresssavedset) — Restores a set of clothes saved by calling UO.SetDress() without a name.
- [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed) — Reads or sets the pause between dressing/undressing operations in the current runtime. Helps to avoid sending a series of actions too quickly for server rules.
- [UO.Drop](EN-UO-Topic-items#uo-drop) — Performs a complete transfer of the specified item, by default to the ground under the character.
- [UO.DropCheckCoord](EN-UO-Topic-items#uo-dropcheckcoord) — Reads or changes the coordinate range check when dropping items on the ground.
- [UO.DropDelay](EN-UO-Topic-items#uo-dropdelay) — Reads or changes the GrabDelay runtime delay used by item transfers.
- [UO.DropHere](EN-UO-Topic-items#uo-drophere) — Transfers the entire specified item/stack to the ground at the character's current point.
- [UO.DropItem](EN-UO-Topic-items#uo-dropitem) — Resets an item previously successfully picked up by Drag/DragItem in the same runtime.
- [UO.Dump](EN-UO-Topic-diagnostics-introspection#uo-dump) — Prints a diagnostic snapshot of an object known to the client.
- [UO.Dye](EN-UO-Topic-items#uo-dye) — Uses the transferred coloring item; the second argument presets the object UO.Wait-target.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](EN-UO-Topic-items#uo-easyobject) — Stores the object name without an interactive target query.
- [UO.EmoteAction](EN-UO-Topic-speech-chat#uo-emoteaction) — Sends the character action/animation string name to GameActions.EmoteAction.
- [UO.EmptyContainer](EN-UO-Topic-items#uo-emptycontainer) — Transfers all direct contents of a chest, bag, or corpse to the specified container.
- [UO.EnergyResist](EN-UO-Topic-character#uo-energyresist) — Reads the current character's resistance field: energy.
- [UO.Equip](EN-UO-Topic-character#uo-equip) — Equips the selected item to the specified layer of your character.
- [UO.EquipDressSet](EN-UO-Topic-character#uo-equipdressset) — Alternate name DressSavedSet: Restores the same unnamed set of clothes.
- [UO.EquipItems](EN-UO-Topic-character#uo-equipitems) — Equip one item or an array of items. The layer of each item is determined by its wearable data, so the item can be put on from a backpack.
- [UO.EquipLastWeapon](EN-UO-Topic-character#uo-equiplastweapon) — Requests re-equipment of the last saved right and left hand items.
- [UO.EquipT](EN-UO-Topic-character#uo-equipt) — Finds a backpack item by graphic and requests equipment on the specified layer.
- [UO.Equipt](EN-UO-Topic-character#uo-equipt-integer) — Requests equipment by numeric layer and item graphic. Returns whether the client accepted the request.
- [UO.EUO2ID](EN-UO-Topic-conversion-compatibility#uo-euo2id) — Decodes the EasyUO literal notation in radix 26 with A=0.
- [UO.EUO2Inj](EN-UO-Topic-conversion-compatibility#uo-euo2inj) — Decodes the EasyUO literal notation in radix 26 with A=0.
- [UO.EUO2Type](EN-UO-Topic-conversion-compatibility#uo-euo2type) — Decodes the EasyUO literal notation in radix 26 with A=0.
- [UO.Exec](EN-UO-Topic-scripts-runtime#uo-exec) — Executes a text game command or runs a registered C# delegate or a loaded C# file.
- [UO.Exists](EN-UO-Topic-items#uo-exists) — Checks the presence of a non-deleted object in the client's local world.
- [UO.ExtChangeProfile](EN-UO-Topic-profiles-configuration#uo-extchangeprofile) — Changes the selected profile for the next self-client connection when the session is disconnected.
- [UO.ExtendedInfo](EN-UO-Topic-diagnostics-introspection#uo-extendedinfo) — Returns four fields of the current client connection configuration.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](EN-UO-Topic-client-ui#uo-fillinfowindow) — Adds one line to a text window and displays it.
- [UO.FillNewWindow](EN-UO-Topic-client-ui#uo-fillnewwindow) — Replaces the contents of the client text window with the supplied text and shows the window.
- [UO.FilterSpeech](EN-UO-Topic-speech-chat#uo-filterspeech) — Enables or disables the client speech filter.
- [UO.FilterWeather](EN-UO-Topic-sound-visual-environment#uo-filterweather) — Enables or disables the client weather filter.
- [UO.FindAnyType](EN-UO-Topic-search#uo-findanytype) — Finds the nearest loaded mobile with one of the given body graphic.
- [UO.FindAtCoord](EN-UO-Topic-search#uo-findatcoord) — Searches for loaded world objects on one exact X/Y tile of the current map.
- [UO.FindByNotoriety](EN-UO-Topic-search#uo-findbynotoriety) — Finds the closest other character/NPC with one of the specified notoriety statuses.
- [UO.FindCount](EN-UO-Topic-search#uo-findcount) — Reads the number of ones in the specified stack if ID is passed. The form without arguments retains a separate meaning: the number of objects of the last search.
- [UO.FindDistance](EN-UO-Topic-search#uo-finddistance) — Reads or modifies the default horizontal search radius.
- [UO.FindFullQuantity](EN-UO-Topic-search#uo-findfullquantity) — Reads the total number of units in the last search snapshot.
- [UO.FindItem](EN-UO-Topic-search#uo-finditem) — Reads serial of the first result of the last regular search.
- [UO.FindList](EN-UO-Topic-search#uo-findlist) — Searches for downloaded items or mobiles across multiple type/hue. Returns the first serial as a string and stores the entire ordered result for FindItem, FindCount and GetFoundItems.
- [UO.FindMan](EN-UO-Topic-search-Part-2#uo-findman) — Finds one serial by notoriety, distance, height, body and hue. Used to pre-select a target without automatic attack.
- [UO.FindMobile](EN-UO-Topic-search-Part-2#uo-findmobile) — Finds one closest loaded character/creature using joint string filters. The player himself is excluded.
- [UO.FindNotoriety](EN-UO-Topic-search-Part-2#uo-findnotoriety) — Searches for another mobile based on one body/type and allowed notoriety.
- [UO.FindQuantity](EN-UO-Topic-search-Part-2#uo-findquantity) — Reads the current quantity in the first search result.
- [UO.FindType](EN-UO-Topic-search-Part-2#uo-findtype) — Searches among items and characters already downloaded by the client.
- [UO.FindTypeEx](EN-UO-Topic-search-Part-2#uo-findtypeex) — Searches for one graphic and color in a container or on the ground and returns one found ID.
- [UO.FindTypesArrayEx](EN-UO-Topic-search-Part-2#uo-findtypesarrayex) — In one traversal it searches for different graphics, colors and containers and returns the one found ID. The full list is read via GetFoundItems.
- [UO.FindVertical](EN-UO-Topic-search-Part-2#uo-findvertical) — Reads or modifies the allowed height difference in the default search.
- [UO.FireResist](EN-UO-Topic-character#uo-fireresist) — Reads the current character's resistance field: fire.
- [UO.Flying](EN-UO-Topic-character#uo-flying) — Checks if the character is currently flying.
- [UO.Follow](EN-UO-Topic-movement#uo-follow) — Enables background tracking of the loaded character/NPC or movement to point X, Y, Z.
- [UO.FollowAccuracyZ](EN-API-UO-FollowAccuracyZ) — Reads or sets the maximum Z height difference for `Follow` by character or mobile ID.
- [UO.Followers](EN-UO-Topic-mobiles#uo-followers) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.FollowersMax](EN-UO-Topic-mobiles#uo-followersmax) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.FollowState](EN-API-UO-FollowState) — Returns the state of the Follow route owned by the current script run.
- [UO.FontColor](EN-UO-Topic-client-ui#uo-fontcolor) — Sets the hue of subsequent local UO.UOAMessage of this script. Does not change the character's speech color, normal UO.Print, InfoFindList, or IDE theme.
- [UO.Forget](EN-UO-Topic-items#uo-forget) — Without a message, removes the stored name from runtime Objects.
- [UO.FoundedParamId](EN-UO-Topic-journal#uo-foundedparamid) — Returns the number of the matched search pattern alternative.
- [UO.Frozen](EN-UO-Topic-character#uo-frozen) — Checks the character's paralysis flag known to the client.
- [UO.FunRunning](EN-UO-Topic-scripts-runtime#uo-funrunning) — Checks whether the registered C#-callback with the specified name is executed. Result 1 enables manual pause; a completed or canceled task gives 0.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](EN-UO-Topic-client-connection#uo-gameserveripstring) — Reads the configured server address from the client's global settings.
- [UO.GetAbilityID](EN-UO-Topic-combat#uo-getabilityid) — Resolves a weapon ability name or number string in the ID client directory.
- [UO.GetAbilityName](EN-UO-Topic-combat#uo-getabilityname) — Returns the name of a weapon's ability from its ID directory.
- [UO.GetActiveAbility](EN-UO-Topic-combat#uo-getactiveability) — Reads the name of your character's activated combat ability.
- [UO.GetAlive](EN-UO-Topic-character#uo-getalive) — Checks for the presence of an object without a sign of death.
- [UO.GetAltName](EN-UO-Topic-items#uo-getaltname) — Reads the character's title known to the client: for example, profession or signature after the name.
- [UO.GetArmor](EN-UO-Topic-character#uo-getarmor) — Reads the current character's resistance field: physical armor/resistance.
- [UO.GetArrayLength](EN-UO-Topic-files-json-data#uo-getarraylength) — Counts immediate array cells for limited iteration and safe index reading.
- [UO.GetARStatus](EN-UO-Topic-character#uo-getarstatus) — Reads the flag for automatic reconnection of the current manager session or global client.
- [UO.GetAutoBuyDelay](EN-UO-Topic-shops-vendors#uo-getautobuydelay) — automatic-buy delay.
- [UO.GetAutoSellDelay](EN-UO-Topic-shops-vendors#uo-getautoselldelay) — automatic-sell delay.
- [UO.GetBuffBarInfo](EN-UO-Topic-buffs-effects#uo-getbuffbarinfo) — Returns a snapshot of the current character's buff icons.
- [UO.GetCharsListForShard](EN-UO-Topic-client-connection#uo-getcharslistforshard) — Returns the character names of the current shard known to the client.
- [UO.GetCliloc](EN-UO-Topic-localization#uo-getcliloc) — Reads the finished object properties text from OPL. GetTooltip and GetCliloc are synonyms.
- [UO.GetClilocByID](EN-UO-Topic-localization#uo-getclilocbyid) — Translates the cliloc template from game files and substitutes the passed parameters.
- [UO.GetColdResist](EN-UO-Topic-character#uo-getcoldresist) — Reads the current character's resistance field: cold.
- [UO.GetColor](EN-UO-Topic-items#uo-getcolor) — Reads the hue of an object and formats it as a hexadecimal string.
- [UO.GetContent](EN-UO-Topic-containers#uo-getcontent) — Reads the direct contents of a container or loaded items on the ground.
- [UO.GetContextMenu](EN-UO-Topic-menus-context-menus#uo-getcontextmenu) — Reads the item strings of the current context menu model.
- [UO.GetDead](EN-UO-Topic-character#uo-getdead) — Checks character death.
- [UO.GetDex](EN-UO-Topic-character#uo-getdex) — Reads the character's current Dexterity, DEX.
- [UO.GetDexterity](EN-UO-Topic-character#uo-getdexterity) — Reads the character's current Dexterity, DEX.
- [UO.GetDir](EN-UO-Topic-movement#uo-getdir) — Reads the character direction from the client model.
- [UO.GetDirection](EN-UO-Topic-movement#uo-getdirection) — Reads the character direction from the client model.
- [UO.GetDistance](EN-UO-Topic-world-geometry#uo-getdistance) — Measures the distance in cells based on the maximum X/Y differences. This is geometric estimation without pathfinding.
- [UO.GetEasyUO](EN-UO-Topic-profiles-configuration#uo-geteasyuo) — Reads a string from the user's Windows registry EasyUO.
- [UO.GetEnergyResist](EN-UO-Topic-character#uo-getenergyresist) — Reads the current character's resistance field: energy.
- [UO.GetEquipment](EN-UO-Topic-character-Part-2#uo-getequipment) — Reads the list of equipment on non-zero object layers.
- [UO.GetFindedList](EN-UO-Topic-search-Part-2#uo-getfindedlist) — Creates a copy of the list ID of the last normal search.
- [UO.GetFireResist](EN-UO-Topic-character-Part-2#uo-getfireresist) — Reads the current character's resistance field: fire.
- [UO.GetFlags](EN-UO-Topic-items#uo-getflags) — Reads the Entity.Flags bitmask from a local known object.
- [UO.GetFlying](EN-UO-Topic-character-Part-2#uo-getflying) — Checks if the character is currently flying.
- [UO.GetFollowers](EN-UO-Topic-mobiles#uo-getfollowers) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.GetFollowersMax](EN-UO-Topic-mobiles#uo-getfollowersmax) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.GetFoundedText](EN-UO-Topic-journal#uo-getfoundedtext) — Returns the text of the selected log entry.
- [UO.GetFoundedTextColor](EN-UO-Topic-journal#uo-getfoundedtextcolor) — Returns the color of the selected log entry.
- [UO.GetFoundedTextID](EN-UO-Topic-journal#uo-getfoundedtextid) — Returns the number of the matched search pattern alternative.
- [UO.GetFoundedTextIndex](EN-UO-Topic-journal#uo-getfoundedtextindex) — Returns the current index of the selected entry, if it is still stored in the log.
- [UO.GetFoundedTextSerial](EN-UO-Topic-journal#uo-getfoundedtextserial) — Returns serial of the author of the selected log entry.
- [UO.GetFoundedTextTimer](EN-UO-Topic-journal#uo-getfoundedtexttimer) — Returns the millisecond timestamp of the selected log entry.
- [UO.GetFoundItems](EN-UO-Topic-search-Part-2#uo-getfounditems) — Creates a copy of the list ID of the last normal search.
- [UO.GetFrozen](EN-UO-Topic-character-Part-2#uo-getfrozen) — Checks the character's paralysis flag known to the client.
- [UO.GetGlobal](EN-UO-Topic-profiles-configuration#uo-getglobal) — Reads a text value by key from storage shared by scripts and profiles.
- [UO.GetGlobalShared](EN-API-UO-GetGlobalShared) — Reads a text value by key from storage shared by scripts and profiles.
- [UO.GetGold](EN-UO-Topic-character-Part-2#uo-getgold) — Reads the amount of gold from the current character's status.
- [UO.GetGraphic](EN-UO-Topic-items#uo-getgraphic) — Reads the graphic of an item or body of a character and returns it in hexadecimal text.
- [UO.GetGump](EN-UO-Topic-gumps#uo-getgump) — Reads one field of the selected server gump. Allows you to explicitly set the window selector.
- [UO.GetGumpButtonsDescription](EN-UO-Topic-gumps#uo-getgumpbuttonsdescription) — Returns descriptions of regular server gump buttons.
- [UO.GetGumpCount](EN-UO-Topic-gumps#uo-getgumpcount) — Short version GetGumpsCount: number of active server gumps.
- [UO.GetGumpFullLines](EN-UO-Topic-gumps#uo-getgumpfulllines) — Returns descriptions of all living elements, including nested server gumps.
- [UO.GetGumpID](EN-UO-Topic-gumps#uo-getgumpid) — Reads the GumpID window type ID from the server gump index.
- [UO.GetGumpInfo](EN-UO-Topic-gumps#uo-getgumpinfo) — Returns a consistent snapshot of the identifiers and elements of a single server gump.
- [UO.GetGumpsCount](EN-UO-Topic-gumps#uo-getgumpscount) — Returns the number of active server gumps.
- [UO.GetGumpSerial](EN-UO-Topic-gumps#uo-getgumpserial) — Reads the serial of the window instance/owner by the server gump index.
- [UO.GetGumpShortLines](EN-UO-Topic-gumps#uo-getgumpshortlines) — Returns descriptions of text elements and buttons of the server gump.
- [UO.GetGumpTextLines](EN-UO-Topic-gumps#uo-getgumptextlines) — Returns non-empty texts of labels, HTML, input fields and labels of server gump switches.
- [UO.GetHidden](EN-UO-Topic-character-Part-2#uo-gethidden) — Tests the character's stealth.
- [UO.GetHP](EN-UO-Topic-character-Part-2#uo-gethp) — Reads the current health from the local model.
- [UO.GetIgnoreList](EN-UO-Topic-search-Part-2#uo-getignorelist) — Shows specific ID added to the serial filter via Ignore.
- [UO.GetInfo](EN-UO-Topic-diagnostics-introspection#uo-getinfo) — Returns the character name only for the exact character selector.
- [UO.GetInt](EN-UO-Topic-character-Part-2#uo-getint) — Reads the character's current Intelligence (INT).
- [UO.GetIntelligence](EN-UO-Topic-character-Part-2#uo-getintelligence) — Reads the character's current Intelligence (INT).
- [UO.GetJournal](EN-UO-Topic-journal#uo-getjournal) — Reads the text of a line at the current index and selects that entry for GetFoundedText/Line*.
- [UO.GetJournalColor](EN-UO-Topic-journal#uo-getjournalcolor) — Reads the hue field of a row at the current index without changing the selected entry.
- [UO.GetJournalSerial](EN-UO-Topic-journal#uo-getjournalserial) — Reads the serial field of a row at the current index without changing the selected entry.
- [UO.GetLandscapeTile](EN-UO-Topic-world-geometry#uo-getlandscapetile) — Reads the land of one cell of the current card.
- [UO.GetLandTileAt](EN-UO-Topic-world-geometry#uo-getlandtileat) — Returns the extended land record of the selected cell.
- [UO.GetLandTileData](EN-UO-Topic-world-geometry#uo-getlandtiledata) — Reads the extended land reference record from tiledata.
- [UO.GetLandTilesArray](EN-UO-Topic-world-geometry#uo-getlandtilesarray) — Searches for land tiles by graphic/type in a rectangle.
- [UO.GetLandTilesArrayEx](EN-UO-Topic-world-geometry#uo-getlandtilesarrayex) — Searches for land tiles by graphic/type in a rectangle.
- [UO.GetLastMenuItems](EN-UO-Topic-menus-context-menus#uo-getlastmenuitems) — Reads the items of the already open old server menu.
- [UO.GetLayer](EN-UO-Topic-items#uo-getlayer) — Reads the name of the equipment layer occupied by an item.
- [UO.GetLayerCount](EN-UO-Topic-world-geometry#uo-getlayercount) — Counts non-earth geometry records in one cell.
- [UO.GetLife](EN-UO-Topic-character-Part-2#uo-getlife) — Reads the current health from the local model.
- [UO.GetLocked](EN-UO-Topic-items#uo-getlocked) — Checks mobile paralysis.
- [UO.GetLuck](EN-UO-Topic-character-Part-2#uo-getluck) — Reads your character's status counter: luck points.
- [UO.GetMana](EN-UO-Topic-character-Part-2#uo-getmana) — Reads the current mana from the local model.
- [UO.GetMapCell](EN-UO-Topic-world-geometry#uo-getmapcell) — Reads graphic, height and land flags in one map cell.
- [UO.GetMaxHP](EN-UO-Topic-character-Part-2#uo-getmaxhp) — Reads maximum health from the local model.
- [UO.GetMaxLife](EN-UO-Topic-character-Part-2#uo-getmaxlife) — Reads maximum health from the local model.
- [UO.GetMaxMana](EN-UO-Topic-character-Part-2#uo-getmaxmana) — Reads maximum mana from the local model.
- [UO.GetMaxStam](EN-UO-Topic-character-Part-2#uo-getmaxstam) — Reads the maximum endurance from the local model.
- [UO.GetMaxStamina](EN-UO-Topic-character-Part-2#uo-getmaxstamina) — Reads the maximum endurance from the local model.
- [UO.GetMaxWeight](EN-UO-Topic-character-Part-2#uo-getmaxweight) — Reads your character's status counter: maximum weight in stones.
- [UO.GetMenuItems](EN-UO-Topic-menus-context-menus#uo-getmenuitems) — Reads the items of the already open old server menu.
- [UO.GetMenuItemsEx](EN-UO-Topic-menus-context-menus#uo-getmenuitemsex) — Reads the items of the already open old server menu.
- [UO.GetMobile](EN-UO-Topic-mobiles#uo-getmobile) — Collects a compact record of properties one by one ID.
- [UO.GetMobiles](EN-UO-Topic-mobiles#uo-getmobiles) — Gets an array ID of matching loaded characters/NPC.
- [UO.GetMultiAllParts](EN-UO-Topic-multis-houses#uo-getmultiallparts) — Reads records of a component of one house.
- [UO.GetMultiPartsAtPosition](EN-UO-Topic-multis-houses#uo-getmultipartsatposition) — Reads the components of houses in the specified world cell.
- [UO.GetMultis](EN-UO-Topic-multis-houses#uo-getmultis) — List of loaded objects recognized by the client as home/multi.
- [UO.GetName](EN-UO-Topic-items#uo-getname) — Reads the name of an item or character known to the client.
- [UO.GetNextStepZ](EN-UO-Topic-world-geometry#uo-getnextstepz) — Calculates the estimated height of the next step in the specified direction.
- [UO.GetNotoriety](EN-UO-Topic-mobiles#uo-getnotoriety) — Reads the character's reputation from the client model.
- [UO.GetParalisa](EN-UO-Topic-character-Part-2#uo-getparalisa) — Checks the character's paralysis flag known to the client.
- [UO.GetParalysed](EN-UO-Topic-character-Part-2#uo-getparalysed) — Checks the character's paralysis flag known to the client.
- [UO.GetParalyzed](EN-UO-Topic-character-Part-2#uo-getparalyzed) — Checks the character's paralysis flag known to the client.
- [UO.GetParent](EN-UO-Topic-containers#uo-getparent) — Reads the item's immediate parent.
- [UO.GetPathArray](EN-UO-Topic-movement#uo-getpatharray) — Returns the path from the character's current position to X/Y without performing a move.
- [UO.GetPathArray3D](EN-UO-Topic-movement#uo-getpatharray3d) — Calculates an array of the complete path between two points in the world with height control and additional filters.
- [UO.GetPauseScriptOnDisconnectStatus](EN-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus) — Reads the disconnect-pause policy of the current C# execution owner.
- [UO.GetPetsCurrent](EN-UO-Topic-mobiles#uo-getpetscurrent) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.GetPetsMax](EN-UO-Topic-mobiles#uo-getpetsmax) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.GetPhysicalResist](EN-UO-Topic-character-Part-2#uo-getphysicalresist) — Reads the current character's resistance field: physical armor/resistance.
- [UO.GetPing](EN-UO-Topic-client-connection#uo-getping) — Reads the game server response delay. Without argument, uses the last dimension; with a timeout requests a fresh response.
- [UO.GetPlayerStatusText](EN-UO-Topic-character-Part-2#uo-getplayerstatustext) — Generates a short text of the object's name and health.
- [UO.GetPoisoned](EN-UO-Topic-character-Part-2#uo-getpoisoned) — Checks the character's poisoning.
- [UO.GetPoisonResist](EN-UO-Topic-character-Part-2#uo-getpoisonresist) — Reads the current character's resistance field: poison.
- [UO.GetPrice](EN-UO-Topic-shops-vendors#uo-getprice) — Reads the Item.Price known to the client for a serial item.
- [UO.GetProfile](EN-UO-Topic-profiles-configuration#uo-getprofile) — Reads the public character description that the server sends for the Profile window.
- [UO.GetQuantity](EN-UO-Topic-items#uo-getquantity) — Reads the number of units in one item stack.
- [UO.GetQuestArrow](EN-UO-Topic-quests-virtues#uo-getquestarrow) — Reads the position of the server task arrow. Allows the script to know where the arrow received from the server is pointing; She doesn't read the Track command.
- [UO.GetRace](EN-UO-Topic-character-Part-2#uo-getrace) — Reads the character's race from the client model.
- [UO.GetResist](EN-UO-Topic-character-Part-2#uo-getresist) — Reads one of your character's resistances using a numeric or string selector.
- [UO.GetResistCold](EN-UO-Topic-character-Part-2#uo-getresistcold) — Reads the current character's resistance field: cold.
- [UO.GetResistEnergy](EN-UO-Topic-character-Part-2#uo-getresistenergy) — Reads the current character's resistance field: energy.
- [UO.GetResistFire](EN-UO-Topic-character-Part-2#uo-getresistfire) — Reads the current character's resistance field: fire.
- [UO.GetResistPhysical](EN-UO-Topic-character-Part-2#uo-getresistphysical) — Reads the current character's resistance field: physical armor/resistance.
- [UO.GetResistPoison](EN-UO-Topic-character-Part-2#uo-getresistpoison) — Reads the current character's resistance field: poison.
- [UO.GetRun](EN-UO-Topic-movement#uo-getrun) — Checks the running flag in the last known direction mobile.
- [UO.GetRunMountTimer](EN-UO-Topic-movement#uo-getrunmounttimer) — Shows the configured interval of one horse running step in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.
- [UO.GetRunUnMountTimer](EN-UO-Topic-movement#uo-getrununmounttimer) — Shows the configured interval of one walking step in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.
- [UO.GetScriptName](EN-UO-Topic-scripts-runtime#uo-getscriptname) — Reads the display name of the active run.
- [UO.GetScriptPath](EN-UO-Topic-scripts-runtime#uo-getscriptpath) — Reads the path of the active startup source file.
- [UO.GetScriptsCount](EN-UO-Topic-scripts-runtime#uo-getscriptscount) — Counts active runs in this client.
- [UO.GetScriptsList](EN-UO-Topic-scripts-runtime#uo-getscriptslist) — Returns the current numeric script indexes.
- [UO.GetScriptState](EN-UO-Topic-scripts-runtime#uo-getscriptstate) — Reads the execution status by index.
- [UO.GetSerial](EN-UO-Topic-items#uo-getserial) — Resolves the object's name to its serial and formats serial as a hex string.
- [UO.GetSex](EN-UO-Topic-character-Part-3#uo-getsex) — Reads the gender and race code from the client model.
- [UO.GetShopList](EN-UO-Topic-shops-vendors#uo-getshoplist) — Reads the products of the last active offer of the NPC-seller. Allows you to check the type, quantity and price before buying or selling.
- [UO.GetSkillCap](EN-UO-Topic-skills#uo-getskillcap) — Reads the skill limit received from the server.
- [UO.GetSkillCurrentValue](EN-UO-Topic-skills#uo-getskillcurrentvalue) — Reads the effective value of the skill with modifiers.
- [UO.GetSkillLockState](EN-UO-Topic-skills#uo-getskilllockstate) — Reads the local skill change mode.
- [UO.GetSkillValue](EN-UO-Topic-skills#uo-getskillvalue) — Reads the base value of the skill without modifiers.
- [UO.GetStam](EN-UO-Topic-character-Part-3#uo-getstam) — Reads the current stamina from the local model.
- [UO.GetStamina](EN-UO-Topic-character-Part-3#uo-getstamina) — Reads the current stamina from the local model.
- [UO.GetStaticArt](EN-UO-Topic-world-geometry#uo-getstaticart) — Gets a single Graphic image from the installed Ultima Online graphics files and returns it in memory in BMP format.
- [UO.GetStaticTileAt](EN-UO-Topic-world-geometry#uo-getstatictileat) — Returns an extended record of one record above the ground of the selected cell.
- [UO.GetStaticTileData](EN-UO-Topic-world-geometry#uo-getstatictiledata) — Reads the static graphic extended help entry from tiledata.
- [UO.GetStaticTiles](EN-UO-Topic-world-geometry#uo-getstatictiles) — Reads entries above the ground in one cell of the current map.
- [UO.GetStaticTilesArray](EN-UO-Topic-world-geometry#uo-getstatictilesarray) — Searches for Static/Multi/Item entries by graphic/type in a rectangle.
- [UO.GetStaticTilesArrayEx](EN-UO-Topic-world-geometry#uo-getstatictilesarrayex) — Searches for Static/Multi/Item entries by graphic/type in a rectangle.
- [UO.GetStatLockState](EN-UO-Topic-character-Part-3#uo-getstatlockstate) — Reads the local characteristic change mode.
- [UO.GetStatus](EN-UO-Topic-character-Part-3#uo-getstatus) — Sends a server request for the status of the specified mobile.
- [UO.GetStr](EN-UO-Topic-character-Part-3#uo-getstr) — Reads the current power (Strength, Str) of the character.
- [UO.GetStrength](EN-UO-Topic-character-Part-3#uo-getstrength) — Reads the current power (Strength, Str) of the character.
- [UO.GetSurfaceZ](EN-UO-Topic-world-geometry#uo-getsurfacez) — Reads the average height of the ground surface in a cell.
- [UO.GetTileFlags](EN-UO-Topic-world-geometry#uo-gettileflags) — Reads the bitmask of the graphic properties from the tiledata entry.
- [UO.GetTileHeight](EN-UO-Topic-world-geometry#uo-gettileheight) — Reads the height of graphic from the tiledata entry.
- [UO.GetTileLayer](EN-UO-Topic-world-geometry#uo-gettilelayer) — Reads the equipment layer number from the tiledata entry.
- [UO.GetTileName](EN-UO-Topic-world-geometry#uo-gettilename) — Reads the title graphic from the tiledata entry.
- [UO.GetTileXYM](EN-UO-Topic-world-geometry#uo-gettilexym) — Reads the matching graphic ID from the object chain of the cell of the currently loaded game card.
- [UO.GetTitle](EN-UO-Topic-character-Part-3#uo-gettitle) — Reads the character's title known to the client: for example, profession or signature after the name.
- [UO.GetTooltip](EN-UO-Topic-items#uo-gettooltip) — Reads the finished object properties text from OPL. GetTooltip and GetCliloc are synonyms.
- [UO.GetTooltipRec](EN-UO-Topic-items#uo-gettooltiprec) — Reads structured properties: cliloc ID and parameters of each entry OPL.
- [UO.GetTradeContainer](EN-UO-Topic-trade#uo-gettradecontainer) — Returns the numeric serial of one of the two exchange containers.
- [UO.GetTradeOpponent](EN-UO-Topic-trade#uo-gettradeopponent) — Returns the numeric serial of the partner character.
- [UO.GetTradeOpponentName](EN-UO-Topic-trade#uo-gettradeopponentname) — Returns the partner name received along with the exchange window.
- [UO.GetType](EN-UO-Topic-items#uo-gettype) — Reads the numeric graphic of an item or character's body.
- [UO.GetUserCodepage](EN-UO-Topic-localization#uo-getusercodepage) — Returns Encoding.Default.CodePage without reading profile settings.
- [UO.GetUserStatic](EN-UO-Topic-world-geometry#uo-getuserstatic) — Reads a saved user static record.
- [UO.GetUserStatics](EN-UO-Topic-world-geometry#uo-getuserstatics) — Reads state.UserStatics.
- [UO.GetWalkMountTimer](EN-UO-Topic-movement#uo-getwalkmounttimer) — Shows the configured interval of one step of horseback walking in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.
- [UO.GetWalkUnmountTimer](EN-UO-Topic-movement#uo-getwalkunmounttimer) — Shows the configured interval of one walking step in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.
- [UO.GetWeaponAbilities](EN-UO-Topic-combat#uo-getweaponabilities) — Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order.
- [UO.GetWeight](EN-UO-Topic-character-Part-3#uo-getweight) — Reads your character's status counter: current weight in stones.
- [UO.GetWord](EN-UO-Topic-files-json-data#uo-getword) — Gets a single word or field from text. Useful for parsing coordinates, a list of priorities, or saved script settings.
- [UO.GetWordCount](EN-UO-Topic-files-json-data#uo-getwordcount) — Counts non-empty text fields. Allows you to check the number of coordinates before parsing and determine the boundaries of enumeration of the list.
- [UO.GetWorldCell](EN-UO-Topic-world-geometry#uo-getworldcell) — Reads extended ground records, above ground records, and loaded world items in the selected area.
- [UO.GetWorldItems](EN-UO-Topic-search-Part-2#uo-getworlditems) — Returns an array ID of world items or the selected container.
- [UO.GetWorldNum](EN-UO-Topic-world-geometry#uo-getworldnum) — Reads the current card number from the client model.
- [UO.GetWorldTilesArray](EN-UO-Topic-world-geometry#uo-getworldtilesarray) — Reads extended ground records, above ground records, and loaded world items in the selected area.
- [UO.GetX](EN-UO-Topic-world-geometry#uo-getx) — Reads the X field of the loaded object or current character.
- [UO.GetY](EN-UO-Topic-world-geometry#uo-gety) — Reads the Y field of the loaded object or current character.
- [UO.GetYellowBar](EN-UO-Topic-character-Part-3#uo-getyellowbar) — Checks the yellow health bar flag mobile.
- [UO.GetZ](EN-UO-Topic-world-geometry-Part-2#uo-getz) — Reads the Z field of the loaded object or current character.
- [UO.GListClear](EN-UO-Topic-profiles-configuration#uo-glistclear) — Clears the entire temporary list before a new series of actions.
- [UO.GListGet](EN-UO-Topic-profiles-configuration#uo-glistget) — Reads a value from a temporary list by rule or counter name.
- [UO.GListPosName](EN-UO-Topic-profiles-configuration#uo-glistposname) — Reads the record name by its position to enumerate the rules.
- [UO.GListPosValue](EN-UO-Topic-profiles-configuration#uo-glistposvalue) — Reads the value of an entry by position, for example graphic, from a pre-populated list.
- [UO.GListSet](EN-UO-Topic-profiles-configuration#uo-glistset) — Writes a named value to a temporary list: for example, graphic loot rules or a counter for processed items.
- [UO.GListSize](EN-UO-Topic-profiles-configuration#uo-glistsize) — Counts named entries in a temporary list to check for emptiness or limit brute force.
- [UO.GlobalChatActiveChannel](EN-UO-Topic-speech-chat#uo-globalchatactivechannel) — Reads ChatManager.CurrentChannelName.
- [UO.GlobalChatChannelsList](EN-UO-Topic-speech-chat#uo-globalchatchannelslist) — Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).
- [UO.GlobalChatJoinChannel](EN-UO-Topic-speech-chat#uo-globalchatjoinchannel) — Requests entry into the global chat channel.
- [UO.GlobalChatLeaveChannel](EN-UO-Topic-speech-chat#uo-globalchatleavechannel) — Requests to leave the global chat channel.
- [UO.GlobalChatSendMsg](EN-UO-Topic-speech-chat#uo-globalchatsendmsg) — Sends a message to the global chat.
- [UO.Gold](EN-UO-Topic-character-Part-3#uo-gold) — Reads the amount of gold from the current character's status.
- [UO.Grab](EN-UO-Topic-items#uo-grab) — Transfers an item to the specified/receiving container, or opens the item selection.
- [UO.Ground](EN-UO-Topic-containers#uo-ground) — Returns a special land designator for the search container parameter or transfer destination.
- [UO.GumpAutoCheckBox](EN-UO-Topic-gumps#uo-gumpautocheckbox) — Sets the value of the element once in the first suitable server gump; if the element does not exist yet, saves the wait.
- [UO.GumpAutoRadiobutton](EN-UO-Topic-gumps#uo-gumpautoradiobutton) — Sets the value of the element once in the first suitable server gump; if the element does not exist yet, saves the wait.
- [UO.GumpAutoTextEntry](EN-UO-Topic-gumps#uo-gumpautotextentry) — Sets the value of the element once in the first suitable server gump; if the element does not exist yet, saves the wait.
- [UO.GumpExists](EN-UO-Topic-gumps#uo-gumpexists) — Checks for the presence of a server gump using one selector or an exact serial/GumpID pair.
- [UO.GumpObject](EN-UO-Topic-gumps#uo-gumpobject) — Selects an existing server gump for subsequent calls.

<a name="uo-letter-h"></a>

## H

- [UO.Help](EN-UO-Topic-diagnostics-introspection#uo-help) — Displays a local hint about C# Scripts IDE.
- [UO.HelpRequest](EN-UO-Topic-client-ui#uo-helprequest) — Requests the server help menu.
- [UO.Hex2Int](EN-UO-Topic-conversion-compatibility#uo-hex2int) — Converts a numeric value or numeric text to an int.
- [UO.Hidden](EN-UO-Topic-character-Part-3#uo-hidden) — Tests the character's stealth.
- [UO.Hide](EN-UO-Topic-client-ui#uo-hide) — Hide hides a loaded object locally without using Hiding.
- [UO.HighJournal](EN-UO-Topic-journal#uo-highjournal) — Returns the maximum available log index.
- [UO.HP](EN-UO-Topic-character-Part-3#uo-hp) — Reads the current health from the local model.
- [UO.HTTP_Body](EN-UO-Topic-http#uo-http_body) — Reads the text of the last HTTP-response of this script.
- [UO.HTTP_Get](EN-UO-Topic-http#uo-http_get) — Loads data on HTTP/HTTPS. Suitable for reading settings from your service or receiving a file; does not manage the game connection or run downloaded code.
- [UO.HTTP_Header](EN-UO-Topic-http#uo-http_header) — Reads the headers of the last HTTP response of this script: for example, Content-Type, to find out the declared data format. This is not the response body, request headers, or numeric code HTTP.
- [UO.HTTP_Post](EN-UO-Topic-http#uo-http_post) — Sends a text to its HTTP service using the POST method and returns the response text.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](EN-UO-Topic-search-Part-2#uo-ignore) — Adds or removes serial to the normal search ignore list.
- [UO.IgnoreDistanceCheck](EN-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — Read without arguments; change with one argument — skipping the local distance check.
- [UO.IgnoreOff](EN-UO-Topic-search-Part-2#uo-ignoreoff) — Removes one serial from the normal ignore list.
- [UO.IgnoreReset](EN-UO-Topic-search-Part-2#uo-ignorereset) — Clears the normal list of ignored serial.
- [UO.IgnoreStaminaCheck](EN-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — Read without arguments; change with one argument — skipping the local stamina threshold.
- [UO.Info](EN-UO-Topic-diagnostics-introspection#uo-info) — Reports details for a client-known item or mobile. A script receives the report as text.
- [UO.InfoColor](EN-UO-Topic-diagnostics-introspection#uo-infocolor) — Reports the hue of an item or mobile. With no arguments, chat prompts for a target and a script reads the last target.
- [UO.InfoFindList](EN-UO-Topic-search-Part-2#uo-infofindlist) — Reports saved find-list entries and their count.
- [UO.InfoGump](EN-UO-Topic-diagnostics-introspection#uo-infogump) — Inspects one open game window by ID or index. Without arguments, selects the latest.
- [UO.InfoGumps](EN-UO-Topic-diagnostics-introspection#uo-infogumps) — Lists open game windows.
- [UO.InfoTile](EN-UO-Topic-diagnostics-introspection#uo-infotile) — Reports map tile data. In a script without arguments, reads the tile under the character.
- [UO.Inj2EUO](EN-UO-Topic-conversion-compatibility#uo-inj2euo) — Encodes the 32-bit number serial with the letters A..Z for EasyUO.
- [UO.InJournal](EN-UO-Topic-journal#uo-injournal) — Searches for a message in the local log and saves the found record with its fields.
- [UO.InJournalBetweenTimes](EN-UO-Topic-journal#uo-injournalbetweentimes) — Searches for a string between two execution timestamps and stores the newest matching entry.
- [UO.InParty](EN-UO-Topic-party#uo-inparty) — Checks the presence of a current group based on the client's Party status.
- [UO.Int](EN-UO-Topic-character-Part-3#uo-int) — Reads the character's current Intelligence (INT).
- [UO.Int2Hex](EN-UO-Topic-conversion-compatibility#uo-int2hex) — Formats an int as a hexadecimal serial string.
- [UO.Intelligence](EN-UO-Topic-character-Part-3#uo-intelligence) — Reads the character's current Intelligence (INT).
- [UO.InviteToParty](EN-UO-Topic-party#uo-invitetoparty) — Requests an invitation for a character to join the group.
- [UO.IsActiveSpellAbility](EN-UO-Topic-magic#uo-isactivespellability) — Checks whether the server has reported the active state of the selected ability/spell.
- [UO.IsAlive](EN-UO-Topic-character-Part-3#uo-isalive) — Checks for the presence of an object without a sign of death.
- [UO.IsContainer](EN-UO-Topic-containers#uo-iscontainer) — Checks the Container flag in the tiledata of the graphic type of the loaded item.
- [UO.IsDead](EN-UO-Topic-character-Part-3#uo-isdead) — Checks character death.
- [UO.IsFemale](EN-UO-Topic-character-Part-3#uo-isfemale) — Checks the sign of female gender mobile.
- [UO.IsFlying](EN-UO-Topic-character-Part-3#uo-isflying) — Checks if the character is currently flying.
- [UO.IsFrozen](EN-UO-Topic-character-Part-3#uo-isfrozen) — Checks the character's paralysis flag known to the client.
- [UO.IsGump](EN-UO-Topic-gumps#uo-isgump) — Checks if there is at least one active server gump.
- [UO.IsGumpCanBeClosed](EN-UO-Topic-gumps#uo-isgumpcanbeclosed) — Checks whether local right-click closing of server gump is allowed.
- [UO.IsHidden](EN-UO-Topic-character-Part-3#uo-ishidden) — Tests the character's stealth.
- [UO.IsHouse](EN-UO-Topic-multis-houses#uo-ishouse) — Checks the multi flag for a loaded object: a house, a ship, or another multi-tile structure.
- [UO.IsMineTile](EN-UO-Topic-world-geometry-Part-2#uo-isminetile) — Checks the characteristics of a cell against local map data.
- [UO.IsMovable](EN-UO-Topic-items#uo-ismovable) — Checks local signs of portability of a known item using the Classic UO selection rules.
- [UO.IsMoving](EN-UO-Topic-movement#uo-ismoving) — Reads the character’s current movement on the client map.
- [UO.IsNPC](EN-UO-Topic-mobiles#uo-isnpc-explicit) — Checks whether the given ID identifies a loaded mobile, including a player.
- [UO.IsNpc](EN-UO-Topic-mobiles#uo-isnpc) — Checks whether a mobile, including a player, is loaded. With no arguments, checks your character.
- [UO.IsObjectExists](EN-UO-Topic-items#uo-isobjectexists) — Checks the presence of a non-deleted object in the client's local world.
- [UO.IsOnline](EN-UO-Topic-client-connection#uo-isonline) — Checks if the current session is in the game world and if its game connection is open. Use before a character action or while waiting for entry.
- [UO.IsParalysed](EN-UO-Topic-character-Part-3#uo-isparalysed) — Checks the character's paralysis flag known to the client.
- [UO.IsParalyzed](EN-UO-Topic-character-Part-3#uo-isparalyzed) — Checks the character's paralysis flag known to the client.
- [UO.IsPoisoned](EN-UO-Topic-character-Part-3#uo-ispoisoned) — Checks the character's poisoning.
- [UO.IsRunning](EN-UO-Topic-movement#uo-isrunning) — Checks the running flag in the last known direction mobile.
- [UO.IsTrade](EN-UO-Topic-trade#uo-istrade) — Checks for an open secure exchange window.
- [UO.IsTreeTile](EN-UO-Topic-world-geometry-Part-2#uo-istreetile) — Checks the characteristics of a cell against local map data.
- [UO.IsWaitTargetActive](EN-UO-Topic-targeting#uo-iswaittargetactive) — Checks whether prepared responses remain in the target queue.
- [UO.IsWarMode](EN-UO-Topic-combat#uo-iswarmode) — Checks mobile's fighting stance.
- [UO.IsWaterTile](EN-UO-Topic-world-geometry-Part-2#uo-iswatertile) — Checks the characteristics of a cell against local map data.
- [UO.IsWorldCellPassable](EN-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable) — Checks one transition to an adjacent world cell and returns the passable flag along with the height.
- [UO.IsYellowHits](EN-UO-Topic-character-Part-3#uo-isyellowhits) — Checks the yellow health bar flag mobile.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](EN-UO-Topic-journal#uo-journal) — Reads the text of a line at the current index and selects that entry for GetFoundedText/Line*.
- [UO.JournalColor](EN-UO-Topic-journal#uo-journalcolor) — Reads the hue field of a row at the current index without changing the selected entry.
- [UO.JournalSerial](EN-UO-Topic-journal#uo-journalserial) — Reads the serial field of a row at the current index without changing the selected entry.
- [UO.JournalTimer](EN-UO-Topic-journal#uo-journaltimer) — Reads the timestamp field of a row at the current index without changing the selected entry.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](EN-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — keeping a game window open.
- [UO.KeyPress](EN-UO-Topic-mouse-keyboard#uo-keypress) — Synthesizes one or more virtual-key presses.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](EN-UO-Topic-combat#uo-lastattack) — Reads the serial of the last attack target.
- [UO.LastContainer](EN-UO-Topic-containers#uo-lastcontainer) — Reads serial of the last container.
- [UO.LastGump](EN-UO-Topic-gumps#uo-lastgump) — Reads one field of the selected server gump. Uses the window selected by this script or the last element of the current list.
- [UO.LastJournalMessage](EN-UO-Topic-journal#uo-lastjournalmessage) — Reads the text of the newest local log entry.
- [UO.LastMessage](EN-UO-Topic-journal#uo-lastmessage) — Reads the text of the newest local log entry.
- [UO.LastObject](EN-UO-Topic-items#uo-lastobject) — Reads the serial of the last used object.
- [UO.LastStatus](EN-UO-Topic-character-Part-3#uo-laststatus) — Returns the serial of the last object for which the client accepted the status.
- [UO.LastStatusX](EN-UO-Topic-character-Part-3#uo-laststatusx) — Returns the stored X coordinate of the last accepted status object.
- [UO.LastStatusY](EN-UO-Topic-character-Part-3#uo-laststatusy) — Returns the stored Y coordinate of the last accepted status object.
- [UO.LastStepQUsedDoor](EN-UO-Topic-movement#uo-laststepquseddoor) — Reads or manually changes the door opening attempt flag of the last StepQ command.
- [UO.LastTarget](EN-UO-Topic-targeting#uo-lasttarget) — Reads serial of the last saved target object.
- [UO.LastTargetX](EN-UO-Topic-targeting#uo-lasttargetx) — Reads the X coordinate saved when the last target was selected.
- [UO.LastTargetY](EN-UO-Topic-targeting#uo-lasttargety) — Reads the Y coordinate saved when the last target was selected.
- [UO.LastTile](EN-UO-Topic-targeting#uo-lasttile) — Reads the last saved tile target.
- [UO.Launch](EN-UO-Topic-scripts-runtime#uo-launch) — Starts an external program or opens a document through Windows.
- [UO.LClick](EN-UO-Topic-mouse-keyboard#uo-lclick) — Synthesizes a single mouse click: left button.
- [UO.LDblClick](EN-UO-Topic-mouse-keyboard#uo-ldblclick) — Synthesizes a double mouse click: left button.
- [UO.Life](EN-UO-Topic-character-Part-3#uo-life) — Reads the current health from the local model.
- [UO.Light](EN-UO-Topic-sound-visual-environment#uo-light) — Locally sets the overall illumination of the client.
- [UO.LimitMove](EN-API-UO-LimitMove) — UO.LimitMove() returns the maximum tile distance to a destination; UO.LimitMove(distance) changes it and returns the new value.
- [UO.LineCount](EN-UO-Topic-journal#uo-linecount) — Reads the number of matching rows from the last search.
- [UO.LineID](EN-UO-Topic-journal#uo-lineid) — Returns the numeric serial of the author of the selected log entry.
- [UO.LineIndex](EN-UO-Topic-journal#uo-lineindex) — Returns the current index of the selected entry, if it is still stored in the log.
- [UO.LineMsgType](EN-UO-Topic-journal#uo-linemsgtype) — Returns the network message type of the selected log entry.
- [UO.LineName](EN-UO-Topic-journal#uo-linename) — Returns the author name of the selected journal entry.
- [UO.LineTextColor](EN-UO-Topic-journal#uo-linetextcolor) — Returns the numeric color of the selected log entry.
- [UO.LineTextFont](EN-UO-Topic-journal#uo-linetextfont) — Returns the font of the selected log entry.
- [UO.LineTime](EN-UO-Topic-journal#uo-linetime) — Returns the calendar timestamp of the selected log entry.
- [UO.LineType](EN-UO-Topic-journal#uo-linetype) — Returns the text category of the selected log entry.
- [UO.LoadHotkeys](EN-UO-Topic-profiles-configuration#uo-loadhotkeys) — Loads saved macros and hotkeys.
- [UO.LOSOptions](EN-UO-Topic-world-geometry-Part-2#uo-losoptions) — Reads or saves the local parameter mask LOS runtime.
- [UO.LowJournal](EN-UO-Topic-journal#uo-lowjournal) — Returns the minimum available log index.
- [UO.Luck](EN-UO-Topic-character-Part-3#uo-luck) — Reads your character's status counter: luck points.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](EN-UO-Topic-items#uo-makefakeitem) — Creates or modifies only a local client item.
- [UO.Mana](EN-UO-Topic-character-Part-3#uo-mana) — Reads the current mana from the local model.
- [UO.MassMove](EN-UO-Topic-items#uo-massmove) — Enables a one-time mass transfer of items of the selected type.
- [UO.MassPriceMove](EN-UO-Topic-shops-vendors#uo-masspricemove) — Enables mass transfer of items of one TYPE with automatic pricing in your vendor's inventory.
- [UO.MaxHP](EN-UO-Topic-character-Part-3#uo-maxhp) — Reads maximum health from the local model.
- [UO.MaxLife](EN-UO-Topic-character-Part-3#uo-maxlife) — Reads maximum health from the local model.
- [UO.MaxMana](EN-UO-Topic-character-Part-3#uo-maxmana) — Reads maximum mana from the local model.
- [UO.MaxStam](EN-UO-Topic-character-Part-3#uo-maxstam) — Reads the maximum endurance from the local model.
- [UO.MaxStamina](EN-UO-Topic-character-Part-4#uo-maxstamina) — Reads the maximum endurance from the local model.
- [UO.MaxWeight](EN-UO-Topic-character-Part-4#uo-maxweight) — Reads your character's status counter: maximum weight in stones.
- [UO.MenuHookPresent](EN-UO-Topic-menus-context-menus#uo-menuhookpresent) — `UO.MenuHookPresent()` removes expired registrations and returns `1` if this client has any active rule from any owner, otherwise `0`.
- [UO.MenuPresent](EN-UO-Topic-menus-context-menus#uo-menupresent) — MenuPresent directly calls WaitingMenu.
- [UO.Messenger](EN-UO-Topic-http#uo-messenger) — Creates an object for text notifications and receiving Telegram, Discord or Viber messages.
- [UO.MFGI](EN-UO-Topic-search-Part-2#uo-mfgi) — Prints the current list of search results.
- [UO.MobileCanBeRenamed](EN-UO-Topic-mobiles#uo-mobilecanberenamed) — Checks the client's known sign of the ability to rename mobile.
- [UO.Morph](EN-UO-Topic-client-ui#uo-morph) — Locally changes the current character's graphic.
- [UO.Mount](EN-UO-Topic-character-Part-4#uo-mount) — Mount and Dismount send a protocol use-object request without a manual double-click or the war-mode attack policy.
- [UO.Move](EN-UO-Topic-movement#uo-move) — Reads the character’s current movement on the client map.
- [UO.moveBetweenTwoCorners](EN-UO-Topic-movement-Part-2#uo-movebetweentwocorners) — Diagonal resolution with two side squares blocked.
- [UO.MoveBoat](EN-UO-Topic-boats#uo-moveboat) — Requests the direction and speed of the boat.
- [UO.moveCheckStamina](EN-UO-Topic-movement-Part-2#uo-movecheckstamina) — minimum movement stamina for this execution.
- [UO.moveExitOnDisconnect](EN-UO-Topic-movement-Part-2#uo-moveexitondisconnect) — Stop/refuse movement when the connection is disconnected.
- [UO.moveHeuristicMult](EN-UO-Topic-movement-Part-2#uo-moveheuristicmult) — Pathfinder heuristic multiplier as a percentage.
- [UO.moveHiddenObstacleRadius](EN-API-UO-moveHiddenObstacleRadius) — Reads or sets the hidden-obstacle bypass radius for the current run. The initial value is 10 tiles.
- [UO.MoveItem](EN-UO-Topic-items-Part-2#uo-moveitem) — Transfers one specific item/stack via serial: capture and drop into a container or onto the ground.
- [UO.MoveItems](EN-UO-Topic-items-Part-2#uo-moveitems) — Transfers all suitable items directly from one container to another or to the ground.
- [UO.MoveOff](EN-UO-Topic-movement#uo-moveoff) — Changes the MoveEnabled flag in the runtime state. This is not a universal character lock: MoveXYZ, Step and mouse are not controlled by this flag.
- [UO.MoveOn](EN-UO-Topic-movement#uo-moveon) — Changes the MoveEnabled flag in the runtime state. This is not a universal character lock: MoveXYZ, Step and mouse are not controlled by this flag.
- [UO.moveOpenDoor](EN-UO-Topic-movement-Part-2#uo-moveopendoor) — Attempts to open doors in the direction of travel.
- [UO.MoverStop](EN-UO-Topic-movement#uo-moverstop) — Stops Pathfinder's automatic route.
- [UO.moveThroughCorner](EN-UO-Topic-movement-Part-2#uo-movethroughcorner) — Resolution of the diagonal between cells with one side cell blocked.
- [UO.moveThroughNPC](EN-UO-Topic-movement-Part-2#uo-movethroughnpc) — Allowing attempts to pass through characters.
- [UO.moveTurnCost](EN-UO-Topic-movement-Part-2#uo-moveturncost) — Additional cost of changing direction when finding a path.
- [UO.MoveXY](EN-UO-Topic-movement#uo-movexy) — Moves the character to X/Y with five required parameters and waits for the result. Up to eight optional arguments can follow the five required arguments in the order shown.
- [UO.MoveXYZ](EN-UO-Topic-movement#uo-movexyz) — Moves the character to a point in the world with separate horizontal and vertical tolerances.
- [UO.Moving](EN-UO-Topic-movement#uo-moving) — Reads the character’s current movement on the client map.
- [UO.Msg](EN-UO-Topic-speech-chat#uo-msg) — Shows a local message about script progress or stopping condition. You see it, not other players.

<a name="uo-letter-n"></a>

## N

- [UO.Name](EN-UO-Topic-items-Part-2#uo-name) — Reads the character's name.
- [UO.Notoriety](EN-UO-Topic-mobiles#uo-notoriety) — Reads the character's reputation from the client model.
- [UO.NumGumpButton](EN-UO-Topic-gumps#uo-numgumpbutton) — Activates an existing server gump button based on the strict window index and exact ButtonID.
- [UO.NumGumpCheckBox](EN-UO-Topic-gumps#uo-numgumpcheckbox) — Sets the state of the flag in the server gump by index.
- [UO.NumGumpRadiobutton](EN-UO-Topic-gumps#uo-numgumpradiobutton) — Sets the state of a radio button in a server gump by index.
- [UO.NumGumpTextEntry](EN-UO-Topic-gumps#uo-numgumptextentry) — Sets the text of the input field in the server gump by index.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](EN-UO-Topic-character-Part-4#uo-objatlayer) — Finds an item on the specified layer of your own character's equipment.
- [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex) — Reads an item/container in the specified layer for the specified loaded character.
- [UO.ObstacleLookAhead](EN-UO-Topic-gameplay-settings#uo-obstaclelookahead) — Read without arguments; change with one argument — route look-ahead.
- [UO.ObstacleScanDistance](EN-UO-Topic-gameplay-settings#uo-obstaclescandistance) — Read without arguments; change with one argument — lateral detour budget.
- [UO.Online](EN-UO-Topic-client-connection#uo-online) — Checks if the current session is in the game world and if its game connection is open. Use before a character action or while waiting for entry.
- [UO.OpenContainer](EN-UO-Topic-containers#uo-opencontainer) — Requests to open a container.
- [UO.OpenDoor](EN-UO-Topic-movement-Part-2#uo-opendoor) — Requests the door to be opened for the character.
- [UO.OpenIDE](EN-UO-Topic-client-ui#uo-openide) — Bridge.OpenIDE prepares the requested path, then Invoke calls BadNewbieScriptEditorGump.Open(_world,requested). The script from the file is not run by the OpenIDE command.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](EN-UO-Topic-character-Part-4#uo-paralyzed) — Checks the character's paralysis flag known to the client.
- [UO.PartyAcceptInvite](EN-UO-Topic-party#uo-partyacceptinvite) — Accepts the saved invitation to the group.
- [UO.PartyCanLootMe](EN-UO-Topic-party#uo-partycanlootme) — Changes whether party members are allowed to remove items from a corpse.
- [UO.PartyDeclineInvite](EN-UO-Topic-party#uo-partydeclineinvite) — Declines a saved group invitation.
- [UO.PartyLeave](EN-UO-Topic-party#uo-partyleave) — Requests the current character to leave the group.
- [UO.PartyMembersList](EN-UO-Topic-party#uo-partymemberslist) — Bridge filters out non-empty Party.Members entries and stores them serial in list order.
- [UO.PartyPrivateMessageTo](EN-UO-Topic-party#uo-partyprivatemessageto) — Sends a private message to a group member.
- [UO.PartySay](EN-UO-Topic-party#uo-partysay) — Sends a message to the entire group.
- [UO.PauseResumeScript](EN-UO-Topic-scripts-runtime#uo-pauseresumescript) — Toggles manual pause of one active run. Use to temporarily stop mining or another procedure without losing its current progress.
- [UO.PauseScriptsOnDisconnect](EN-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — Read without arguments; change with one argument — pause after connection loss.
- [UO.PetsCurrent](EN-UO-Topic-mobiles#uo-petscurrent) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.PetsMax](EN-UO-Topic-mobiles#uo-petsmax) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.PhysicalResist](EN-UO-Topic-character-Part-4#uo-physicalresist) — Reads the current character's resistance field: physical armor/resistance.
- [UO.Picking](EN-UO-Topic-items-Part-2#uo-picking) — Checks whether the client's cursor is occupied by a picked up item.
- [UO.PlayWav](EN-UO-Topic-sound-visual-environment#uo-playwav) — Plays a local audio file.
- [UO.Poison](EN-UO-Topic-character-Part-4#uo-poison) — Uses the Poisoning skill, if necessary, on a given target.
- [UO.Poisoned](EN-UO-Topic-character-Part-4#uo-poisoned) — Checks the character's poisoning.
- [UO.PoisonResist](EN-UO-Topic-character-Part-4#uo-poisonresist) — Reads the current character's resistance field: poison.
- [UO.PredictedDirection](EN-UO-Topic-movement-Part-2#uo-predicteddirection) — Reads the predicted direction side after the character's already queued steps.
- [UO.PredictedX](EN-UO-Topic-movement-Part-2#uo-predictedx) — Reads the predicted X coordinate after the character's already queued steps.
- [UO.PredictedY](EN-UO-Topic-movement-Part-2#uo-predictedy) — Reads the predicted Y coordinate after the character's already queued steps.
- [UO.PredictedZ](EN-UO-Topic-movement-Part-2#uo-predictedz) — Reads the predicted Z height after the character's already queued steps.
- [UO.Press](EN-UO-Topic-mouse-keyboard#uo-press) — Synthesizes one or more virtual-key presses.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.PrivateGetTile](EN-UO-Topic-world-geometry-Part-2#uo-privategettile) — Searches for the first graphic in the given range in the local cell.
- [UO.ProfileName](EN-UO-Topic-profiles-configuration#uo-profilename) — Reads the name of the current profile.
- [UO.ProfileShardName](EN-UO-Topic-profiles-configuration#uo-profileshardname) — Reads the shard name.
- [UO.ProxyIP](EN-UO-Topic-proxy#uo-proxyip) — Reads the current profile's proxy address to verify the selected route before connecting.
- [UO.ProxyPort](EN-UO-Topic-proxy#uo-proxyport) — Reads the proxy port of the current profile to check the address/port pair.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](EN-UO-Topic-quests-virtues#uo-questrequest) — Requests the server task menu.

<a name="uo-letter-r"></a>

## R

- [UO.Race](EN-UO-Topic-character-Part-4#uo-race) — Reads the character's race from the client model.
- [UO.Random](EN-UO-Topic-files-json-data#uo-random) — Returns a random integer. The new form UO.Random(min, max) selects the number FROM min TO max inclusive.
- [UO.RClick](EN-UO-Topic-mouse-keyboard#uo-rclick) — Synthesizes a single mouse click: right button.
- [UO.RDblClick](EN-UO-Topic-mouse-keyboard#uo-rdblclick) — Synthesizes a double mouse click: right button.
- [UO.ReadStaticsXY](EN-UO-Topic-world-geometry-Part-2#uo-readstaticsxy) — Reads flat static records of the current card in the cell.
- [UO.ReceiveObjectName](EN-UO-Topic-items-Part-2#uo-receiveobjectname) — Requests the name of an object with a single-click request.
- [UO.RemoveEarrings](EN-UO-Topic-character-Part-4#uo-removeearrings) — Requests removal of an item from the Ear layer.
- [UO.RemoveFigure](EN-UO-Topic-client-ui#uo-removefigure) — Deletes a local map figure by its ID.
- [UO.RemoveFromParty](EN-UO-Topic-party#uo-removefromparty) — Requests the removal of a group member via serial.
- [UO.RemoveHat](EN-UO-Topic-character-Part-4#uo-removehat) — Requests removal of an item from the Hat layer.
- [UO.RemoveNeckless](EN-UO-Topic-character-Part-4#uo-removeneckless) — Requests an item to be removed from the Neck layer.
- [UO.RemoveRing](EN-UO-Topic-character-Part-4#uo-removering) — Requests removal of an item from the Ring layer.
- [UO.RemoveUserStatic](EN-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) — Deletes the user static record at ID.
- [UO.Rename](EN-UO-Topic-mobiles#uo-rename) — Requests a character/pet name change.
- [UO.RenameMobile](EN-UO-Topic-mobiles#uo-renamemobile) — Requests a character/pet name change.
- [UO.ReqProfile](EN-UO-Topic-profiles-configuration#uo-reqprofile) — Prints the character's known profile text.
- [UO.RequestContextMenu](EN-UO-Topic-menus-context-menus#uo-requestcontextmenu) — Requests the object's context menu.
- [UO.RequestStats](EN-UO-Topic-character-Part-4#uo-requeststats) — Requests the character's status via serial.
- [UO.ReqVirtuesGump](EN-UO-Topic-quests-virtues#uo-reqvirtuesgump) — Requests a character's virtues window.
- [UO.Resend](EN-UO-Topic-client-connection#uo-resend) — Sends a request to resync the world.
- [UO.ResetProfile](EN-UO-Topic-profiles-configuration#uo-resetprofile) — Resets the active profile to default values.
- [UO.ResistCold](EN-UO-Topic-character-Part-4#uo-resistcold) — Reads the current character's resistance field: cold.
- [UO.ResistEnergy](EN-UO-Topic-character-Part-4#uo-resistenergy) — Reads the current character's resistance field: energy.
- [UO.ResistFire](EN-UO-Topic-character-Part-4#uo-resistfire) — Reads the current character's resistance field: fire.
- [UO.ResistPhysical](EN-UO-Topic-character-Part-4#uo-resistphysical) — Reads the current character's resistance field: physical armor/resistance.
- [UO.ResistPoison](EN-UO-Topic-character-Part-4#uo-resistpoison) — Reads the current character's resistance field: poison.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](EN-UO-Topic-speech-chat#uo-salute) — Requests a greeting animation.
- [UO.SaveConfig](EN-UO-Topic-profiles-configuration#uo-saveconfig) — Saves the current ClassicUO profile.
- [UO.SaveHotkeys](EN-UO-Topic-profiles-configuration#uo-savehotkeys) — Saves macros and hotkeys.
- [UO.Say](EN-UO-Topic-speech-chat#uo-say) — Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.
- [UO.SayU](EN-UO-Topic-speech-chat#uo-sayu) — Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.
- [UO.ScanInt](EN-UO-Topic-conversion-compatibility#uo-scanint) — Finds the first signed double/hex number in the string, starting at position.
- [UO.SelectGump](EN-UO-Topic-gumps#uo-selectgump) — Selects an existing server gump for subsequent calls.
- [UO.SelectIgnoreList](EN-UO-Topic-search-Part-2#uo-selectignorelist) — Toggles the active named search filter. It is useful to change the set of exceptions between mining, sorting and targeting without deleting the saved rules.
- [UO.Self](EN-UO-Topic-character-Part-4#uo-self) — Returns ID of the current character.
- [UO.Sell](EN-UO-Topic-shops-vendors#uo-sell) — Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.
- [UO.SendGumpSelect](EN-UO-Topic-gumps#uo-sendgumpselect) — Sends the ButtonID for the selected server gump.
- [UO.SendShopReply](EN-UO-Topic-shops-vendors#uo-sendshopreply) — Sends the product selection to the last active offer of the NPC-seller. The direction of the transaction is determined by the offer: buying from NPC or selling to him.
- [UO.ServerPrint](EN-UO-Topic-client-ui#uo-serverprint) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.Set](EN-UO-Topic-profiles-configuration#uo-set) — Changes one of three legacy settings.
- [UO.SetARExtParams](EN-UO-Topic-character-Part-4#uo-setarextparams) — Specifies a server from the list of shards and a character for subsequent login. Useful when the script needs to be reconnected by a certain character of the same account.
- [UO.SetArm](EN-UO-Topic-character-Part-4#uo-setarm) — Remembers the current weapon and shield in a named set.
- [UO.SetARStatus](EN-UO-Topic-character-Part-4#uo-setarstatus) — Enables or disables automatic reconnection.
- [UO.SetAutoBuyDelay](EN-UO-Topic-shops-vendors#uo-setautobuydelay) — automatic-buy delay.
- [UO.SetAutoSellDelay](EN-UO-Topic-shops-vendors#uo-setautoselldelay) — automatic-sell delay.
- [UO.SetBadLocation](EN-UO-Topic-search-Part-2#uo-setbadlocation) — Adds X/Y to the list of prohibited cells for the following routes MoveXY, MoveXYZ and requests GetPathArray/GetPathArray3D.
- [UO.SetBadObject](EN-UO-Topic-search-Part-2#uo-setbadobject) — Excludes from the following routes and queries the paths of cells around loaded world objects selected by graphic and hue.
- [UO.SetCatchBag](EN-UO-Topic-containers#uo-setcatchbag) — Selects the container that receives items moved by `Grab`.
- [UO.SetClassMask](EN-UO-Topic-combat#uo-setclassmask) — Creates or replaces a custom equipment class for classMask into UO.AttackNearest. You choose the name and graphic/type of things; built-in job titles are not required.
- [UO.SetContextMenuHook](EN-UO-Topic-menus-context-menus#uo-setcontextmenuhook) — Registers a one-time selection of a context menu item.
- [UO.SetDefault](EN-UO-Topic-profiles-configuration#uo-setdefault) — Saves the named alias serial in the runtime state.
- [UO.SetDress](EN-UO-Topic-character-Part-4#uo-setdress) — Remembers currently worn clothing and armor for subsequent restoration.
- [UO.SetDressSpeed](EN-UO-Topic-character-Part-4#uo-setdressspeed) — Sets a pause between requests to change clothes.
- [UO.SetEasyUO](EN-UO-Topic-profiles-configuration#uo-seteasyuo) — Writes a string value to the Windows registry EasyUO.
- [UO.SetEvent](EN-UO-Topic-scripts-runtime#uo-setevent) — Enables or disables monitoring of changes in the character's state and allows you to select a one-time or repeating reaction.
- [UO.SetEventProc](EN-UO-Topic-scripts-runtime#uo-seteventproc) — Designates a procedure that the client will run when an observed state changes: for example, when health is lost, mana changes, or a new mobile appears.
- [UO.SetGlobal](EN-UO-Topic-profiles-configuration#uo-setglobal) — Stores a text value by key for scripts and profiles to share.
- [UO.SetGlobalShared](EN-API-UO-SetGlobalShared) — Stores a text value by key for scripts and profiles to share.
- [UO.SetGump](EN-UO-Topic-gumps#uo-setgump) — Changes the field of an existing server gump.
- [UO.SetJournalLine](EN-UO-Topic-journal#uo-setjournalline) — Changes the text of a line; a separate one-argument form specifies the lower bound of the search.
- [UO.SetMulPath](EN-UO-Topic-profiles-configuration#uo-setmulpath) — Saves the path string mulPath at runtime.
- [UO.SetPauseScriptOnDisconnectStatus](EN-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) — Changes the current C# execution owner's disconnect-pause policy.
- [UO.SetRec](EN-UO-Topic-record-playback#uo-setrec) — Prepares the recording of the next legacy command UO.
- [UO.SetReceivingContainer](EN-UO-Topic-containers#uo-setreceivingcontainer) — Sets the receiving container for the future Grab.
- [UO.SetRunMountTimer](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer) — Sets the step interval for running on horseback. Use to intentionally slow down or return to standard speed. You cannot speed up movement beyond the standard tempo with this command.
- [UO.SetRunUnmountTimer](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer) — Sets the walking stride interval. Use to intentionally slow down or return to standard speed. You cannot speed up movement beyond the standard tempo with this command.
- [UO.SetScriptName](EN-UO-Topic-scripts-runtime#uo-setscriptname) — Changes the display name of one active run. Helps distinguish between running tasks in the list and through GetScriptName.
- [UO.SetSeason](EN-UO-Topic-sound-visual-environment#uo-setseason) — Locally changes the displayed season.
- [UO.SetShowZ](EN-UO-Topic-client-ui#uo-setshowz) — Changes the local flag showZ runtime.
- [UO.SetSilentMode](EN-UO-Topic-client-ui#uo-setsilentmode) — Changes the local flag SilentMode runtime.
- [UO.SetSkillLockState](EN-UO-Topic-skills#uo-setskilllockstate) — Requests a change to skill mode.
- [UO.SetStatLockState](EN-UO-Topic-character-Part-4#uo-setstatlockstate) — Requests a change to the characteristic mode.
- [UO.SetStatState](EN-UO-Topic-character-Part-4#uo-setstatstate) — Requests a change to the characteristic mode.
- [UO.SetWalkMountTimer](EN-UO-Topic-movement-Part-2#uo-setwalkmounttimer) — Sets the step interval for walking on horseback. Use to intentionally slow down or return to standard speed. You cannot speed up movement beyond the standard tempo with this command.
- [UO.SetWalkUnmountTimer](EN-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) — Sets the walking step interval. Use to intentionally slow down or return to standard speed. You cannot speed up movement beyond the standard tempo with this command.
- [UO.SetWarMode](EN-UO-Topic-combat#uo-setwarmode) — Requests the character's combat or peaceful mode.
- [UO.Sex](EN-UO-Topic-character-Part-4#uo-sex) — Reads the gender and race code from the client model.
- [UO.ShardName](EN-UO-Topic-client-connection#uo-shardname) — Reads the shard name.
- [UO.ShardPath](EN-UO-Topic-client-connection#uo-shardpath) — Reads the path of the current profile.
- [UO.Shop](EN-UO-Topic-shops-vendors#uo-shop) — Prints a local list of trade lines.
- [UO.ShowJournal](EN-UO-Topic-client-ui#uo-showjournal) — Opens a local client log window.
- [UO.ShutdownWindows](EN-UO-Topic-conversion-compatibility#uo-shutdownwindows) — Always rejects an attempt to shutdown Windows from a script.
- [UO.SingleProcedureExecution](EN-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — Read without arguments; change with one argument — single-procedure admission.
- [UO.SingleProcedurePerFile](EN-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — Read without arguments; change with one argument — serial procedures from one file.
- [UO.SkillLockState](EN-UO-Topic-skills#uo-skilllockstate) — Requests a change to skill mode.
- [UO.SkillVal](EN-UO-Topic-skills#uo-skillval) — Reads the legacy value of a skill or its mode/growth.
- [UO.Snap](EN-UO-Topic-client-ui#uo-snap) — Saves a snapshot of the client's graphics window.
- [UO.Snoop](EN-UO-Topic-skills#uo-snoop) — Uses a container/object, typically requesting that it be opened.
- [UO.Sound](EN-UO-Topic-sound-visual-environment#uo-sound) — Plays sound on ID from client resources.
- [UO.Specmove](EN-UO-Topic-combat#uo-specmove) — Sends one step request directly to the bridge.
- [UO.Stam](EN-UO-Topic-character-Part-4#uo-stam) — Reads the current stamina from the local model.
- [UO.Stamina](EN-UO-Topic-character-Part-4#uo-stamina) — Reads the current stamina from the local model.
- [UO.StartScript](EN-UO-Topic-scripts-runtime#uo-startscript) — Starts a C# script by path and returns the number of active runs or an error code.
- [UO.StealthCnt](EN-UO-Topic-skills#uo-stealthcnt) — Reads the character's local stealth offset counter.
- [UO.Step](EN-UO-Topic-movement-Part-2#uo-step) — Requests a single step/rotation and, if a step was sent, waits for server confirmation.
- [UO.StepQ](EN-UO-Topic-movement-Part-2#uo-stepq) — Requests one step through the queue; the additional form may wait for the queue to become free and to be confirmed.
- [UO.StopAllScripts](EN-UO-Topic-scripts-runtime#uo-stopallscripts) — Works only with runs of the current session. An open tab without execution is not an active launch. Stopping does not delete the original file or disconnect the connection to the server.
- [UO.StopBoat](EN-UO-Topic-boats#uo-stopboat) — Requests the boat to stop moving.
- [UO.StopScript](EN-UO-Topic-scripts-runtime#uo-stopscript) — Requests the cancellation of one active launch, including one that is paused. Use when this run needs to be completed rather than continued later.
- [UO.Str](EN-UO-Topic-character-Part-4#uo-str) — Reads the character's current Strength.
- [UO.Strength](EN-UO-Topic-character-Part-4#uo-strength) — Reads the current power (Strength, Str) of the character.
- [UO.SubExists](EN-UO-Topic-scripts-runtime#uo-subexists) — Checks whether the C# delegate with the specified name is registered with the current execution.

<a name="uo-letter-t"></a>

## T

- [UO.Target](EN-UO-Topic-targeting#uo-target) — Cancels/sets the expected target or sends an explicit target packet.
- [UO.TargetByResource](EN-UO-Topic-targeting#uo-targetbyresource) — Searches for an item by graphic, prepares a given target and uses the found item.
- [UO.TargetID](EN-UO-Topic-targeting#uo-targetid) — Reads the ID of the current target cursor.
- [UO.Targeting](EN-UO-Topic-targeting#uo-targeting) — Checks for an active target selection cursor in the client.
- [UO.TargetPresent](EN-UO-Topic-targeting#uo-targetpresent) — Checks for an active target selection cursor in the client.
- [UO.TargetToObject](EN-UO-Topic-targeting#uo-targettoobject) — Immediately responds to an already active server target serial object.
- [UO.TargetToTile](EN-UO-Topic-targeting#uo-targettotile) — Immediately responds to an already active server target with tile coordinates.
- [UO.TargetToXYZ](EN-UO-Topic-targeting#uo-targettoxyz) — Immediately responds to an already active server target with tile coordinates.
- [UO.Terminate](EN-UO-Topic-scripts-runtime#uo-terminate) — Requests cancellation of a named run, the latest run, or all runs.
- [UO.TerminateAll](EN-UO-Topic-scripts-runtime#uo-terminateall) — Requests cancellation of all current runs in the session.
- [UO.TextClear](EN-UO-Topic-client-ui#uo-textclear) — Clears the local text window's buffer.
- [UO.TextClose](EN-UO-Topic-client-ui#uo-textclose) — Closes the local text window, saving the buffer.
- [UO.TextOpen](EN-UO-Topic-client-ui#uo-textopen) — Opens a local text window.
- [UO.TextPrint](EN-UO-Topic-client-ui#uo-textprint) — Adds a line to a local text window and opens it.
- [UO.TicksAnim](EN-UO-Topic-sound-visual-environment#uo-ticksanim) — Reads the saved mark TicksAnim.
- [UO.TicksDead](EN-UO-Topic-character-Part-4#uo-ticksdead) — Reads or marks a noticed death for the first time.
- [UO.TicksSkill](EN-UO-Topic-skills#uo-ticksskill) — Reads the saved mark TicksSkill.
- [UO.TicksSpell](EN-UO-Topic-magic#uo-ticksspell) — Reads the saved mark TicksSpell.
- [UO.TicksTarget](EN-UO-Topic-targeting#uo-tickstarget) — Reads the target's last provisioning timestamp via WaitTargetObject/WaitTargetTile and their calling shells.
- [UO.TicksUse](EN-UO-Topic-items-Part-2#uo-ticksuse) — Reads the saved mark TicksUse.
- [UO.Time](EN-UO-Topic-scripts-runtime#uo-time) — Reads the computer's local time of day using the number HHMMSS. Convenient for selecting the allowed operating time, not for measuring duration.
- [UO.Timer](EN-UO-Topic-scripts-runtime#uo-timer) — Reads the running time of the current runtime in tenths of a second. Suitable for your own delays and action marks.
- [UO.ToggleFly](EN-UO-Topic-character-Part-4#uo-togglefly) — Requests switching the flight of your own Gargoyle: from ground to flight, from flight to ground.
- [UO.Track](EN-UO-Topic-skills#uo-track) — Creates or removes a local arrow to coordinates. Helps mark the place of return. Does not trigger the Tracking skill, does not search for creatures, and does not move the character.
- [UO.TradeCheck](EN-UO-Topic-trade#uo-tradecheck) — Reads consent flags; the three-parameter form also modifies its own checkbox.
- [UO.TradeContainer](EN-UO-Topic-trade#uo-tradecontainer) — Returns serial of its exchange container as a hex string.
- [UO.TradeCount](EN-UO-Topic-trade#uo-tradecount) — Returns the number of open exchange windows.
- [UO.TradeName](EN-UO-Topic-trade#uo-tradename) — Returns the partner's name from the exchange window by index from zero.
- [UO.TradeOpponent](EN-UO-Topic-trade#uo-tradeopponent) — Returns serial of the partner container as a hex string; this is not a ID character.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](EN-UO-Topic-character-Part-5#uo-undress) — Removes clothing and armor from layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hands, hair, beard, backpack, mount and bank are not affected.
- [UO.Unequip](EN-UO-Topic-character-Part-5#uo-unequip) — Removes his item from the specified layer into his own backpack.
- [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems) — Takes the listed personal items into the backpack. ID of someone else's item does not remove your item from the same layer.
- [UO.UnsetArm](EN-UO-Topic-character-Part-5#uo-unsetarm) — Removes an entry for a named weapon set without disarming the character.
- [UO.UnsetCatchBag](EN-UO-Topic-containers#uo-unsetcatchbag) — Clears the receiving container for Grab.
- [UO.UnsetDress](EN-UO-Topic-character-Part-5#uo-unsetdress) — Deletes an entry for a named set of clothes without removing the items.
- [UO.UnsetReceivingContainer](EN-UO-Topic-containers#uo-unsetreceivingcontainer) — Clears the saved reception container.
- [UO.UOAMessage](EN-UO-Topic-speech-chat#uo-uoamessage) — Prints a local message in ClassicUO with hue set to UO.FontColor. Suitable for script notifications about inventory, route status or stage completion.
- [UO.UOSay](EN-UO-Topic-speech-chat#uo-uosay) — Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.
- [UO.UOSayColor](EN-UO-Topic-speech-chat#uo-uosaycolor) — Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.
- [UO.UpdateFigure](EN-UO-Topic-client-ui#uo-updatefigure) — Replaces the description of an existing local map figure.
- [UO.UpdateObject](EN-UO-Topic-items-Part-2#uo-updateobject) — Requests an update to an already loaded object.
- [UO.UseAbility](EN-UO-Topic-combat#uo-useability) — Requests the ability available to the current weapon.
- [UO.UseFromGround](EN-UO-Topic-items-Part-2#uo-usefromground) — Searches for an object of the given graphic on the ground/in the world and immediately calls its application.
- [UO.UseItemOnMobile](EN-UO-Topic-items-Part-2#uo-useitemonmobile) — Prepares the character's target and uses the item.
- [UO.UseObject](EN-UO-Topic-items-Part-2#uo-useobject) — Requests the use of an object by serial. Bridge calls GameActions.DoubleClick; The item is not searched by type.
- [UO.UseOtherPaperdollScroll](EN-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) — Uses the specified serial via bridge.UseObject, usually opening the character's paperdoll.
- [UO.UsePrimaryAbility](EN-UO-Topic-combat#uo-useprimaryability) — Summons the weapon's primary ability.
- [UO.UseProxy](EN-UO-Topic-proxy#uo-useproxy) — Checks whether this session is configured to connect through a proxy.
- [UO.UseRec](EN-UO-Topic-record-playback#uo-userec) — Repeats the saved legacy command UO.
- [UO.UserObject](EN-UO-Topic-items-Part-2#uo-userobject) — Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.
- [UO.UserStaticExists](EN-UO-Topic-world-geometry-Part-2#uo-userstaticexists) — Checks for the presence of ID in user static records.
- [UO.UseSecondaryAbility](EN-UO-Topic-combat#uo-usesecondaryability) — Summons an additional weapon ability.
- [UO.UseSelfPaperdollScroll](EN-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) — Uses the current character, usually opening a paperdoll.
- [UO.UseSkill](EN-UO-Topic-skills#uo-useskill) — Asks the server to use the skill by name.
- [UO.UseType](EN-UO-Topic-items-Part-2#uo-usetype) — Finds one item of the desired graphic/type and applies it.
- [UO.UseVirtue](EN-UO-Topic-quests-virtues#uo-usevirtue) — Requests the application of virtue.
- [UO.UseWorldObject](EN-UO-Topic-items-Part-2#uo-useworldobject) — Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](EN-UO-Topic-shops-vendors#uo-vendormenu) — Uses a seller or registers a permanent menu hook.
- [UO.Version](EN-UO-Topic-diagnostics-introspection#uo-version) — Prints the name and runtime version of the product.
- [UO.ViewRange](EN-UO-Topic-gameplay-settings#uo-viewrange) — Read without arguments; change with one argument — requested visibility range.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](EN-UO-Topic-scripts-runtime#uo-wait) — Pauses the current script for the specified number of milliseconds. Useful between repeated status checks to prevent the script from running in a continuous loop.
- [UO.WaitForClientTargetResponse](EN-UO-Topic-targeting#uo-waitforclienttargetresponse) — Waits for local selection ClientRequestObjectTarget/ClientRequestTileTarget to complete.
- [UO.WaitForTarget](EN-UO-Topic-targeting#uo-waitfortarget) — Waits for the active target cursor to appear within the timeout.
- [UO.WaitGump](EN-UO-Topic-gumps#uo-waitgump) — Registers a sequence of one-time responses to buttons. The script continues running immediately; the absence of a window does not cause a 30-second delay.
- [UO.WaitGumpCheck](EN-UO-Topic-gumps#uo-waitgumpcheck) — Changes up to three checkbox fields of the current gump.
- [UO.WaitGumpEntry](EN-UO-Topic-gumps#uo-waitgumpentry) — Changes up to three textentry fields of the current gump.
- [UO.Waiting](EN-UO-Topic-scripts-runtime#uo-waiting) — Checks whether prepared responses remain in the target queue.
- [UO.WaitingForJournalText](EN-UO-Topic-journal-Part-2#uo-waitingforjournaltext) — Expects text with additional comparison modes and optional skill/item launch.
- [UO.WaitingForMenu](EN-UO-Topic-menus-context-menus#uo-waitingformenu) — The required number of server menu appearances is limited.
- [UO.WaitingMenu](EN-UO-Topic-menus-context-menus#uo-waitingmenu) — Reads _world.ServerMenus.Snapshot().Length != 0.
- [UO.WaitJournalLine](EN-UO-Topic-journal-Part-2#uo-waitjournalline) — Waits for a suitable message in the local log.
- [UO.WaitJournalLineSystem](EN-UO-Topic-journal-Part-2#uo-waitjournallinesystem) — Waits for a suitable message with the name of the author System.
- [UO.WaitMenu](EN-UO-Topic-menus-context-menus#uo-waitmenu) — Each title/item pair adds one single-use rule; the 2/4/6-argument forms create 1/2/3 rules respectively.
- [UO.WaitTarget](EN-UO-Topic-targeting#uo-waittarget) — Places serial in the queue of the next target request, or selects a target using filters.
- [UO.WaitTargetGround](EN-UO-Topic-targeting#uo-waittargetground) — Searches for an item by graphic/hue and puts it in the queue for the next target.
- [UO.WaitTargetLast](EN-UO-Topic-targeting#uo-waittargetlast) — Prepares a response to the next server target via the alias lasttarget.
- [UO.WaitTargetObject](EN-UO-Topic-targeting#uo-waittargetobject) — Prepares one or two sequential serial responses to server sights.
- [UO.WaitTargetObjectType](EN-UO-Topic-targeting#uo-waittargetobjecttype) — Prepares two sequential targets: a given object and a found object on the ground.
- [UO.WaitTargetSelf](EN-UO-Topic-targeting#uo-waittargetself) — Prepares a response to the next server target via the alias self.
- [UO.WaitTargetTile](EN-UO-Topic-targeting#uo-waittargettile) — Prepares a coordinate target with optional tile graphics.
- [UO.WaitTargetType](EN-UO-Topic-targeting#uo-waittargettype) — Searches for an item by graphic/hue and puts it in the queue for the next target.
- [UO.WaitTargetXYZ](EN-UO-Topic-targeting#uo-waittargetxyz) — Prepares a coordinate target with graphic=0 for the next server sight.
- [UO.WaitTextEntry](EN-UO-Topic-menus-context-menus#uo-waittextentry) — Tries to write text to the textentry of the current gump.
- [UO.WarMode](EN-UO-Topic-combat#uo-warmode) — Reads or queries the character's combat mode.
- [UO.WarTargetID](EN-UO-Topic-combat#uo-wartargetid) — Reads the serial of the last attack target.
- [UO.WearItem](EN-UO-Topic-character-Part-5#uo-wearitem) — Equips the selected item to your character's number layer.
- [UO.Weight](EN-UO-Topic-character-Part-5#uo-weight) — Reads your character's status counter: current weight in stones.
- [UO.WorldNum](EN-UO-Topic-world-geometry-Part-2#uo-worldnum) — Reads the current card number from the client model.

<a name="uo-letter-x"></a>

## X

- [UO.X](EN-UO-Topic-world-geometry-Part-2#uo-x) — Reads the X coordinate from the client model.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](EN-UO-Topic-world-geometry-Part-2#uo-y) — Reads the Y coordinate from the client model.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](EN-UO-Topic-world-geometry-Part-2#uo-z) — Reads the Z height from the client model.

<!-- GAMEPLAY-API -->

## Execution state and gameplay settings

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)
