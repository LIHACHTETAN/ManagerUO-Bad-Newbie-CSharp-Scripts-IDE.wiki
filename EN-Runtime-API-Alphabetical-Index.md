[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# Game API UO: alphabetical index

[Game client events](EN-CSharp-Events#uo-client-events)



[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

All registered C#-names are presented on separate cards. The case of the name in C# is significant; the signature and acceptable values ​​are given in the card.

[When to use UO commands](EN-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](EN-Runtime-API-Alphabetical-Index#uo-letter-a) · [B](EN-Runtime-API-Alphabetical-Index#uo-letter-b) · [C](EN-Runtime-API-Alphabetical-Index#uo-letter-c) · [D](EN-Runtime-API-Alphabetical-Index#uo-letter-d) · [E](EN-Runtime-API-Alphabetical-Index#uo-letter-e) · [F](EN-Runtime-API-Alphabetical-Index#uo-letter-f) · [G](EN-Runtime-API-Alphabetical-Index#uo-letter-g) · [H](EN-Runtime-API-Alphabetical-Index#uo-letter-h) · [I](EN-Runtime-API-Alphabetical-Index#uo-letter-i) · [J](EN-Runtime-API-Alphabetical-Index#uo-letter-j) · [K](EN-Runtime-API-Alphabetical-Index#uo-letter-k) · [L](EN-Runtime-API-Alphabetical-Index#uo-letter-l) · [M](EN-Runtime-API-Alphabetical-Index#uo-letter-m) · [N](EN-Runtime-API-Alphabetical-Index#uo-letter-n) · [O](EN-Runtime-API-Alphabetical-Index#uo-letter-o) · [P](EN-Runtime-API-Alphabetical-Index#uo-letter-p) · [Q](EN-Runtime-API-Alphabetical-Index#uo-letter-q) · [R](EN-Runtime-API-Alphabetical-Index#uo-letter-r) · [S](EN-Runtime-API-Alphabetical-Index#uo-letter-s) · [T](EN-Runtime-API-Alphabetical-Index#uo-letter-t) · [U](EN-Runtime-API-Alphabetical-Index#uo-letter-u) · [V](EN-Runtime-API-Alphabetical-Index#uo-letter-v) · [W](EN-Runtime-API-Alphabetical-Index#uo-letter-w) · [X](EN-Runtime-API-Alphabetical-Index#uo-letter-x) · [Y](EN-Runtime-API-Alphabetical-Index#uo-letter-y) · [Z](EN-Runtime-API-Alphabetical-Index#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](EN-UO-Commands-01#entry-api-uo-activatehandle) — Requests Windows/SDL to bring the current client window to the front.
- [UO.AddChatUserIgnore](EN-UO-Commands-01#entry-api-uo-addchatuserignore) — Adds the sender's name to the local log message filtering list. The filter operates on this client and does not send a request to the server.
- [UO.AddDir](EN-UO-Commands-01#entry-api-uo-adddir) — The value is added to the list `AddDir` of the current runtime state.
- [UO.AddFigure](EN-UO-Commands-01#entry-api-uo-addfigure) — Adds a local figure to the ClassicUO world map and returns its ID. The figure is stored on the client side, the game server is not notified.
- [UO.AddFindList](EN-UO-Commands-01#entry-api-uo-addfindlist) — Adds the type/hue rule to the named set for UO.FindList.
- [UO.AddGate](EN-UO-Commands-01#entry-api-uo-addgate) — The value is added to the list `AddGate` of the current runtime state. In ClassicUO, this compatibility-list does not trigger a game action and does not have a documented public getter to read.
- [UO.AddGumpIgnoreByID](EN-UO-Commands-01#entry-api-uo-addgumpignorebyid) — Adds the numeric ID gump to the local exception list used by `UO.GetGumpInfo`.
- [UO.AddGumpIgnoreBySerial](EN-UO-Commands-01#entry-api-uo-addgumpignorebyserial) — Adds serial gump to the local exception list used by `UO.GetGumpInfo`.
- [UO.AddIgnoreList](EN-UO-Commands-01#entry-api-uo-addignorelist) — Prepares a named set of things that should be skipped when searching: for example, do not select gold or do not select things of a certain color.
- [UO.AddJournalIgnore](EN-UO-Commands-01#entry-api-uo-addjournalignore) — Adds a local text filter for ClassicUO game log entries.
- [UO.AddObject](EN-UO-Commands-01#entry-api-uo-addobject) — Stores a named serial object for later use by scripts. The two-argument form specifies the object immediately; one-argument triggers the selection of an object by the cursor.
- [UO.AddRecall](EN-UO-Commands-01#entry-api-uo-addrecall) — The value is added to the list `AddRecall` of the current runtime state.
- [UO.AddStep](EN-UO-Commands-01#entry-api-uo-addstep) — Each call adds a string representation of the argument to the list `AddStep` of the current runtime state.
- [UO.AddToJournal](EN-UO-Commands-01#entry-api-uo-addtojournal) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.AddToSystemJournal](EN-UO-Commands-01#entry-api-uo-addtosystemjournal) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.AddToSystemJournalEx](EN-UO-Commands-01#entry-api-uo-addtosystemjournalex) — Outputs a local line to the game window and log with an approximate display of the specified design. Useful for distinguishable script diagnostic messages.
- [UO.AddType](EN-UO-Commands-01#entry-api-uo-addtype) — Stores a friendly name for the item or body graphic type mobile.
- [UO.AddUserStatic](EN-UO-Commands-01#entry-api-uo-adduserstatic) — Adds a custom static entry to the local script state.
- [UO.Alarm](EN-UO-Commands-01#entry-api-uo-alarm) — Prints the word Alarm to the local ClassicUO syslog. Use as a note about the occurrence of a condition in the script.
- [UO.Alive](EN-UO-Commands-01#entry-api-uo-alive) — Checks for the presence of an object without a sign of death.
- [UO.AllPrice](EN-UO-Commands-01#entry-api-uo-allprice) — Enables automatic price entry after placing an item in your vendor's inventory.
- [UO.AlwaysRun](EN-UO-Commands-01#entry-api-uo-alwaysrun) — always-running policy of this execution.
- [UO.ApiNameExists](EN-UO-Commands-01#entry-api-uo-apinameexists) — Checks the registration of the name of the native function being called.
- [UO.ApiParameterExists](EN-UO-Commands-01#entry-api-uo-apiparameterexists) — Checks whether a runtime value or named object is registered.
- [UO.ApiSignatureExists](EN-UO-Commands-01#entry-api-uo-apisignatureexists) — Tests the registration of a name with the given number of arguments.
- [UO.Arm](EN-UO-Commands-01#entry-api-uo-arm) — Restores a previously saved named set of weapons and shields.
- [UO.Armor](EN-UO-Commands-01#entry-api-uo-armor) — Reads the current character's resistance field: physical armor/resistance.
- [UO.Attack](EN-UO-Commands-01#entry-api-uo-attack) — Directs an attack request to a specific serial. Suitable when the target has already been selected by the user or found by another team; There is no independent search by clothing/distance here.
- [UO.AttackNearest](EN-UO-Commands-01#entry-api-uo-attacknearest) — Selects one suitable combat target and passes it to the attack handler. Filters limit acceptable characters; custom classMask sets equipment and class priority, nearest — choice within a class.
- [UO.AutoBuy](EN-UO-Commands-02#entry-api-uo-autobuy) — Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.
- [UO.AutoBuyDelay](EN-UO-Commands-02#entry-api-uo-autobuydelay) — Read without arguments; change with one argument — automatic-buy delay.
- [UO.AutoBuyEnabled](EN-UO-Commands-02#entry-api-uo-autobuyenabled) — Read without arguments; change with one argument — automatic buying.
- [UO.AutoBuyEx](EN-UO-Commands-02#entry-api-uo-autobuyex) — Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.
- [UO.AutoBuyLists](EN-UO-Commands-02#entry-api-uo-autobuylists) — Read without arguments; change with one argument — buy-rule lists.
- [UO.AutoBuyRules](EN-UO-Commands-02#entry-api-uo-autobuyrules) — Read without arguments; change with one argument — buy rules.
- [UO.AutoCloseDoorDelayMs](EN-UO-Commands-02#entry-api-uo-autoclosedoordelayms) — Read without arguments; change with one argument — door-close delay.
- [UO.AutoCloseDoors](EN-UO-Commands-02#entry-api-uo-autoclosedoors) — Read without arguments; change with one argument — closing doors behind the player.
- [UO.AutoloadFile](EN-UO-Commands-02#entry-api-uo-autoloadfile) — Read without arguments; change with one argument — startup-file selection.
- [UO.AutoLootBagSerial](EN-UO-Commands-02#entry-api-uo-autolootbagserial) — Read without arguments; change with one argument — loot destination bag.
- [UO.AutoLootDelay](EN-UO-Commands-02#entry-api-uo-autolootdelay) — Read without arguments; change with one argument — loot delay.
- [UO.AutoLootEnabled](EN-UO-Commands-02#entry-api-uo-autolootenabled) — Read without arguments; change with one argument — automatic looting.
- [UO.AutoLootFromGround](EN-UO-Commands-02#entry-api-uo-autolootfromground) — Read without arguments; change with one argument — looting from the ground.
- [UO.AutoLootLists](EN-UO-Commands-02#entry-api-uo-autolootlists) — Read without arguments; change with one argument — loot-rule lists.
- [UO.AutoLootRange](EN-UO-Commands-02#entry-api-uo-autolootrange) — Read without arguments; change with one argument — loot radius.
- [UO.AutoLootRules](EN-UO-Commands-02#entry-api-uo-autolootrules) — Read without arguments; change with one argument — loot rules.
- [UO.AutoMenu](EN-UO-Commands-02#entry-api-uo-automenu) — On update, the client looks for an open menu containing `prompt` in its title and an item containing `choice`, ignoring case.
- [UO.AutoNavigateAroundObstacles](EN-UO-Commands-02#entry-api-uo-autonavigatearoundobstacles) — Read without arguments; change with one argument — obstacle avoidance for Step commands.
- [UO.AutoSell](EN-UO-Commands-02#entry-api-uo-autosell) — Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.
- [UO.AutoSellDelay](EN-UO-Commands-02#entry-api-uo-autoselldelay) — Read without arguments; change with one argument — automatic-sell delay.
- [UO.AutoSellEnabled](EN-UO-Commands-02#entry-api-uo-autosellenabled) — Read without arguments; change with one argument — automatic selling.
- [UO.AutoSellLists](EN-UO-Commands-02#entry-api-uo-autoselllists) — Read without arguments; change with one argument — sell-rule lists.
- [UO.AutoSellRules](EN-UO-Commands-02#entry-api-uo-autosellrules) — Read without arguments; change with one argument — sell rules.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](EN-UO-Commands-02#entry-api-uo-backpack) — Returns the ID of the current character's equipped backpack.
- [UO.BandageSelf](EN-UO-Commands-02#entry-api-uo-bandageself) — Places the character as UO.Wait-target and uses a bandage of type `0x0E21` selected from the backpack. The operation is sent by the client and executed asynchronously by the server.
- [UO.BookClearText](EN-UO-Commands-02#entry-api-uo-bookcleartext) — Removes text from all pages of an open editable book, preserving the title and author.
- [UO.BookGetPageText](EN-UO-Commands-02#entry-api-uo-bookgetpagetext) — Reads the text of one page of the last opened book.
- [UO.BookSetHeader](EN-UO-Commands-02#entry-api-uo-booksetheader) — Specifies the title and author of the open editable book.
- [UO.BookSetPageText](EN-UO-Commands-02#entry-api-uo-booksetpagetext) — Replaces the text of one page of an open editable book.
- [UO.BookSetText](EN-UO-Commands-02#entry-api-uo-booksettext) — Writes text from the first page of an open editable book.
- [UO.Bow](EN-UO-Commands-02#entry-api-uo-bow) — Sends the bow character's action via GameActions.EmoteAction.
- [UO.Buy](EN-UO-Commands-02#entry-api-uo-buy) — Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](EN-UO-Commands-02#entry-api-uo-calcdir) — Calculates the direction from one world point to another. The character does not move.
- [UO.CallSub](EN-UO-Commands-02#entry-api-uo-callsub) — Launches the C# delegate previously registered in the current execution via RegisterRoutine(name, handler).
- [UO.CancelAllMenuHooks](EN-UO-Commands-02#entry-api-uo-cancelallmenuhooks) — Removes all registered automatic hooks from old client server menus.
- [UO.CancelGump](EN-API-UO-CancelGump) — Closes the selected server gump via a compatible resolver CloseSimpleGump.
- [UO.CancelMenu](EN-API-UO-CancelMenu) — Removes all registered automatic hooks from old client server menus.
- [UO.CancelMove](EN-UO-Commands-02#entry-api-uo-cancelmove) — Disables allowing further movement by the script via MoveOff.
- [UO.CancelTarget](EN-API-UO-CancelTarget) — Cancels the active cursor and clears prepared crosshair responses.
- [UO.CancelTrade](EN-UO-Commands-02#entry-api-uo-canceltrade) — Cancels the selected exchange and closes its window.
- [UO.CancelWaitTarget](EN-UO-Commands-02#entry-api-uo-cancelwaittarget) — Clears prepared crosshair responses.
- [UO.CanChangeName](EN-UO-Commands-02#entry-api-uo-canchangename) — Checks the client's known sign of the ability to rename mobile.
- [UO.Cast](EN-UO-Commands-03#entry-api-uo-cast) — Requests the use of a spell by name. Exactly one parameter: spellName, for example UO.Cast("Heal").
- [UO.CastAbility](EN-UO-Commands-03#entry-api-uo-castability) — Toggles the currently selected ability of the current weapon via UseAbility: Calling an already selected ability again deselects it.
- [UO.CastToObject](EN-UO-Commands-03#entry-api-uo-casttoobject) — Places a waiting object target and sends a spell by name or numeric ID.
- [UO.ChangeJournalLength](EN-UO-Commands-03#entry-api-uo-changejournallength) — Changes the client log history limit that is retained.
- [UO.ChangeProfile](EN-UO-Commands-03#entry-api-uo-changeprofile) — Changes the selected profile for the next self-client connection when the session is disconnected.
- [UO.CharacterTitle](EN-UO-Commands-03#entry-api-uo-charactertitle) — Reads the character's title.
- [UO.CharName](EN-UO-Commands-03#entry-api-uo-charname) — Reads the character's name.
- [UO.CharPrint](EN-UO-Commands-03#entry-api-uo-charprint) — Creates an inscription visible only to you above the loaded object: for example, a mark of the selected target or a warning above your character.
- [UO.CharTitle](EN-UO-Commands-03#entry-api-uo-chartitle) — Reads the character's title.
- [UO.CheckLag](EN-UO-Commands-03#entry-api-uo-checklag) — Checks whether a fresh response from the game server has been received within the allotted time. Convenient before continuing the script after a network delay.
- [UO.CheckLOS](EN-UO-Commands-03#entry-api-uo-checklos) — Checks the local passability of a line between two map points via CheckPortableLineOfSight.
- [UO.CircleTrans](EN-UO-Commands-03#entry-api-uo-circletrans) — Reads or changes the active profile's transparency circle setting.
- [UO.ClearBadLocationList](EN-UO-Commands-03#entry-api-uo-clearbadlocationlist) — Deletes all pairs saved by SetBadLocation.
- [UO.ClearBadObjectList](EN-UO-Commands-03#entry-api-uo-clearbadobjectlist) — Removes all type/hue/radius rules added by SetBadObject in the current runtime.
- [UO.ClearChatUserIgnore](EN-UO-Commands-03#entry-api-uo-clearchatuserignore) — Removes all case-insensitive sender name filters JournalManager.
- [UO.ClearClassMask](EN-UO-Commands-03#entry-api-uo-clearclassmask) — Removes one custom equipment rule or all rules of the current script runtime. Useful before reconfiguring sets or disabling temporary priority.
- [UO.ClearContextMenu](EN-UO-Commands-03#entry-api-uo-clearcontextmenu) — Removes the current local context menu model.
- [UO.ClearFigures](EN-UO-Commands-03#entry-api-uo-clearfigures) — Deletes all custom map shapes and their runtime entries.
- [UO.ClearFindList](EN-UO-Commands-03#entry-api-uo-clearfindlist) — Removes the definitions of one named search set or all sets AddFindList of the current runtime. Used before re-configuring filters to prevent rules from piling up.
- [UO.ClearGumpsIgnore](EN-UO-Commands-03#entry-api-uo-cleargumpsignore) — Clears both sets of ignored gump ID and gump serial runtime.
- [UO.ClearIgnoreList](EN-UO-Commands-03#entry-api-uo-clearignorelist) — Resets search exceptions. With a name - only one set of type/hue. Without arguments - all named sets and all serial added via Ignore. It is useful to start a new sort with clean rules.
- [UO.ClearInfoWindow](EN-UO-Commands-03#entry-api-uo-clearinfowindow) — Clears the lines of the client text window.
- [UO.ClearJournal](EN-UO-Commands-03#entry-api-uo-clearjournal) — Removes lines from the shared local log.
- [UO.ClearJournalIgnore](EN-UO-Commands-03#entry-api-uo-clearjournalignore) — Removes all text filters JournalManager.
- [UO.ClearShopList](EN-UO-Commands-03#entry-api-uo-clearshoplist) — Clears this owner’s buy/sell rules and disables both automations. List definitions and loot rules remain. The command does not cancel a request already sent to the server.
- [UO.ClearSystemJournal](EN-UO-Commands-03#entry-api-uo-clearsystemjournal) — Removes lines with author name System.
- [UO.ClearUserStatics](EN-UO-Commands-03#entry-api-uo-clearuserstatics) — Removes all user static runtime entries and local static manager objects.
- [UO.Click](EN-UO-Commands-03#entry-api-uo-click) — Sends a single click on an object via GameActions.SingleClick.
- [UO.ClickOnObject](EN-UO-Commands-03#entry-api-uo-clickonobject) — Sends a single click on an object via GameActions.SingleClick.
- [UO.ClientHide](EN-UO-Commands-03#entry-api-uo-clienthide) — Hides by serial a loaded item or other character only in the ClassicUO display, including containers, paperdoll and equipped items.
- [UO.ClientInfo](EN-UO-Commands-03#entry-api-uo-clientinfo) — Reads brief information about the running client.
- [UO.ClientMarkChar](EN-UO-Commands-03#entry-api-uo-clientmarkchar) — Updates client labels LastTarget and/or LastAttack.
- [UO.ClientPath](EN-UO-Commands-03#entry-api-uo-clientpath) — Returns the client installation/executable directory.
- [UO.ClientPrint](EN-UO-Commands-03#entry-api-uo-clientprint) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.ClientPrintEx](EN-UO-Commands-03#entry-api-uo-clientprintex) — Creates an inscription visible only to you above the loaded object: for example, a mark of the selected target or a warning above your character.
- [UO.ClientProfilePath](EN-UO-Commands-04#entry-api-uo-clientprofilepath) — Returns the current client profile directory.
- [UO.ClientRequestObjectTarget](EN-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) — Opens a local crosshair for manually selecting an item or character.
- [UO.ClientRequestTileTarget](EN-UO-Commands-04#entry-api-uo-clientrequesttiletarget) — Opens a local crosshair for manually selecting a point/tile or object.
- [UO.ClientTargetResponse](EN-UO-Commands-04#entry-api-uo-clienttargetresponse) — Copies the result of the last local ClientRequest* to an array.
- [UO.ClientTargetResponsePresent](EN-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) — Checks whether a response was received to the last local select request.
- [UO.CloseClientGump](EN-UO-Commands-04#entry-api-uo-closeclientgump) — Removes local server gumps whose ServerSerial matches the passed ID.
- [UO.CloseClientUIWindow](EN-UO-Commands-04#entry-api-uo-closeclientuiwindow) — Closes the local client window of the specified type for a specific object.
- [UO.CloseHandle](EN-UO-Commands-04#entry-api-uo-closehandle) — Requests the current client application to exit via Client.Game.Exit.
- [UO.CloseMenu](EN-UO-Commands-04#entry-api-uo-closemenu) — Cancels all active old server menus via CancelForBadNewbie.
- [UO.CloseSimpleGump](EN-UO-Commands-04#entry-api-uo-closesimplegump) — Locally closes a server gump that is allowed to be closed by a strict index.
- [UO.CloseUO](EN-UO-Commands-04#entry-api-uo-closeuo) — Requests the current client application to exit via Client.Game.Exit.
- [UO.ColdResist](EN-UO-Commands-04#entry-api-uo-coldresist) — Reads the current character's resistance field: cold.
- [UO.ColorPrint](EN-UO-Commands-04#entry-api-uo-colorprint) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.CommandPrefix](EN-UO-Commands-04#entry-api-uo-commandprefix) — Read without arguments; change with one argument — chat-command prefix.
- [UO.ConColor](EN-UO-Commands-04#entry-api-uo-concolor) — Sets UO hue for subsequent system messages of this script runtime.
- [UO.ConfirmTrade](EN-UO-Commands-04#entry-api-uo-confirmtrade) — Sets the custom consent flag on the selected exchange.
- [UO.Connect](EN-API-UO-Connect) — Requests connection or reconnection of the current client session.
- [UO.Connected](EN-API-UO-Connected) — Checks if the current session is in the game world and if its game connection is open. Use before a character action or while waiting for entry.
- [UO.ConnectedTime](EN-UO-Commands-04#entry-api-uo-connectedtime) — Returns the calendar stamp of the character's last successful entry into the world. Helps you understand if the connection has changed while waiting or pausing before continuing the same task.
- [UO.ConsoleEntryReply](EN-UO-Commands-04#entry-api-uo-consoleentryreply) — Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.
- [UO.ConsoleEntryUnicodeReply](EN-UO-Commands-04#entry-api-uo-consoleentryunicodereply) — Replies with text to the active server prompt via MessageManager.SendServerPromptResponse.
- [UO.ConsolePrint](EN-UO-Commands-04#entry-api-uo-consoleprint) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.ContainerOf](EN-UO-Commands-04#entry-api-uo-containerof) — Reads the item's immediate parent.
- [UO.ContainerOff](EN-UO-Commands-04#entry-api-uo-containeroff) — Resets the designated receiving runtime container.
- [UO.ConvertIntegerToFlags](EN-UO-Commands-04#entry-api-uo-convertintegertoflags) — Parses a numeric mask of tile flags into an array of enumeration names TileFlag.
- [UO.Count](EN-UO-Commands-04#entry-api-uo-count) — Performs a search and summarizes the units of found items.
- [UO.CountEx](EN-API-UO-CountEx) — Returns item units directly inside the container, without traversing nested bags.
- [UO.CountGround](EN-UO-Commands-04#entry-api-uo-countground) — Performs a search and summarizes the units of found items.

<a name="uo-letter-d"></a>

## D

- [UO.Date](EN-UO-Commands-04#entry-api-uo-date) — Reads the local calendar date of the computer with the number YYMMDD. Useful for naming a daily series of activities or detecting date changes.
- [UO.Dead](EN-UO-Commands-04#entry-api-uo-dead) — Checks character death.
- [UO.DeleteFindList](EN-UO-Commands-04#entry-api-uo-deletefindlist) — Removes all definitions that match the specified list, list/type, or list/type/color prefix. Allows you to remove one type of item or a specific hue, while maintaining the rest of the set rules.
- [UO.DeleteIgnoreList](EN-UO-Commands-04#entry-api-uo-deleteignorelist) — Removes the entire named filter or selected rules within it. Use when a certain type or hue needs to be allowed back into the search, while keeping other exceptions.
- [UO.DeleteJournal](EN-UO-Commands-04#entry-api-uo-deletejournal) — Removes lines from the shared local log.
- [UO.DeleteObject](EN-UO-Commands-04#entry-api-uo-deleteobject) — Removes the stored object name from the runtime table.
- [UO.Dex](EN-UO-Commands-04#entry-api-uo-dex) — Reads the character's current Dexterity, DEX.
- [UO.Dexterity](EN-UO-Commands-04#entry-api-uo-dexterity) — Reads the character's current Dexterity, DEX.
- [UO.Dir](EN-UO-Commands-05#entry-api-uo-dir) — Reads the character direction from the client model.
- [UO.Direction](EN-UO-Commands-05#entry-api-uo-direction) — Reads the character direction from the client model.
- [UO.Disarm](EN-UO-Commands-05#entry-api-uo-disarm) — Removes weapons and shields from hands: layers 1 and 2. Does not affect clothing.
- [UO.Disconnect](EN-API-UO-Disconnect) — Disconnects the current or installed client transport and prepares scripts for reconnection.
- [UO.DisconnectedTime](EN-API-UO-DisconnectedTime) — Returns the calendar stamp of the last time the game connection was lost.
- [UO.Dismount](EN-API-UO-Dismount) — Mount and Dismount send a protocol use-object request without a manual double-click or the war-mode attack policy.
- [UO.Dist](EN-UO-Commands-05#entry-api-uo-dist) — Calculates the distance in cells between two world points: the greatest of the absolute differences between X and Y.
- [UO.Drag](EN-UO-Commands-05#entry-api-uo-drag) — Raises a specific item to the cursor; a separate four-argument form drags the mouse in a Windows window.
- [UO.DragItem](EN-UO-Commands-05#entry-api-uo-dragitem) — Picks up a specific item and remembers it for DropItem this runtime.
- [UO.Dress](EN-UO-Commands-05#entry-api-uo-dress) — Restores a previously saved named clothing set.
- [UO.DressSavedSet](EN-UO-Commands-05#entry-api-uo-dresssavedset) — Restores a set of clothes saved by calling UO.SetDress() without a name.
- [UO.DressSpeed](EN-UO-Commands-05#entry-api-uo-dressspeed) — Reads or sets the pause between dressing/undressing operations in the current runtime. Helps to avoid sending a series of actions too quickly for server rules.
- [UO.Drop](EN-UO-Commands-05#entry-api-uo-drop) — Performs a complete transfer of the specified item, by default to the ground under the character.
- [UO.DropCheckCoord](EN-UO-Commands-05#entry-api-uo-dropcheckcoord) — Reads or changes the coordinate range check when dropping items on the ground.
- [UO.DropDelay](EN-UO-Commands-05#entry-api-uo-dropdelay) — Reads or changes the GrabDelay runtime delay used by item transfers.
- [UO.DropHere](EN-UO-Commands-05#entry-api-uo-drophere) — Transfers the entire specified item/stack to the ground at the character's current point.
- [UO.DropItem](EN-UO-Commands-05#entry-api-uo-dropitem) — Resets an item previously successfully picked up by Drag/DragItem in the same runtime.
- [UO.Dump](EN-UO-Commands-05#entry-api-uo-dump) — Prints a diagnostic snapshot of an object known to the client.
- [UO.Dye](EN-UO-Commands-05#entry-api-uo-dye) — Uses the transferred coloring item; the second argument presets the object UO.Wait-target.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](EN-UO-Commands-05#entry-api-uo-easyobject) — Stores the object name without an interactive target query.
- [UO.EmoteAction](EN-UO-Commands-05#entry-api-uo-emoteaction) — Sends the character action/animation string name to GameActions.EmoteAction.
- [UO.EmptyContainer](EN-UO-Commands-05#entry-api-uo-emptycontainer) — Transfers all direct contents of a chest, bag, or corpse to the specified container.
- [UO.EnergyResist](EN-UO-Commands-05#entry-api-uo-energyresist) — Reads the current character's resistance field: energy.
- [UO.Equip](EN-UO-Commands-05#entry-api-uo-equip) — Equips the selected item to the specified layer of your character.
- [UO.EquipDressSet](EN-UO-Commands-05#entry-api-uo-equipdressset) — Alternate name DressSavedSet: Restores the same unnamed set of clothes.
- [UO.EquipItems](EN-UO-Commands-05#entry-api-uo-equipitems) — Equip one item or an array of items. The layer of each item is determined by its wearable data, so the item can be put on from a backpack.
- [UO.EquipLastWeapon](EN-UO-Commands-05#entry-api-uo-equiplastweapon) — Requests re-equipment of the last saved right and left hand items.
- [UO.EquipT](EN-UO-Commands-05#entry-api-uo-equipt) — Finds a backpack item by graphic and requests equipment on the specified layer.
- [UO.Equipt](EN-UO-Commands-05#entry-api-uo-equipt-integer) — Requests equipment by numeric layer and item graphic. Returns whether the client accepted the request.
- [UO.EUO2ID](EN-UO-Commands-05#entry-api-uo-euo2id) — Decodes the EasyUO literal notation in radix 26 with A=0.
- [UO.EUO2Inj](EN-UO-Commands-05#entry-api-uo-euo2inj) — Decodes the EasyUO literal notation in radix 26 with A=0.
- [UO.EUO2Type](EN-UO-Commands-05#entry-api-uo-euo2type) — Decodes the EasyUO literal notation in radix 26 with A=0.
- [UO.Exec](EN-UO-Commands-06#entry-api-uo-exec) — Executes a text game command or runs a registered C# delegate or a loaded C# file.
- [UO.Exists](EN-UO-Commands-06#entry-api-uo-exists) — Checks the presence of a non-deleted object in the client's local world.
- [UO.ExtChangeProfile](EN-UO-Commands-06#entry-api-uo-extchangeprofile) — Changes the selected profile for the next self-client connection when the session is disconnected.
- [UO.ExtendedInfo](EN-UO-Commands-06#entry-api-uo-extendedinfo) — Returns four fields of the current client connection configuration.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](EN-UO-Commands-06#entry-api-uo-fillinfowindow) — Adds one line to a text window and displays it.
- [UO.FillNewWindow](EN-UO-Commands-06#entry-api-uo-fillnewwindow) — Replaces the contents of the client text window with the supplied text and shows the window.
- [UO.FilterSpeech](EN-UO-Commands-06#entry-api-uo-filterspeech) — Enables or disables the client speech filter.
- [UO.FilterWeather](EN-UO-Commands-06#entry-api-uo-filterweather) — Enables or disables the client weather filter.
- [UO.FindAnyType](EN-UO-Commands-06#entry-api-uo-findanytype) — Finds the nearest loaded mobile with one of the given body graphic.
- [UO.FindAtCoord](EN-UO-Commands-06#entry-api-uo-findatcoord) — Searches for loaded world objects on one exact X/Y tile of the current map.
- [UO.FindByNotoriety](EN-UO-Commands-06#entry-api-uo-findbynotoriety) — Finds the closest other character/NPC with one of the specified notoriety statuses.
- [UO.FindCount](EN-UO-Commands-07#entry-api-uo-findcount) — Reads the number of ones in the specified stack if ID is passed. The form without arguments retains a separate meaning: the number of objects of the last search.
- [UO.FindDistance](EN-UO-Commands-07#entry-api-uo-finddistance) — Reads or modifies the default horizontal search radius.
- [UO.FindFullQuantity](EN-UO-Commands-07#entry-api-uo-findfullquantity) — Reads the total number of units in the last search snapshot.
- [UO.FindItem](EN-UO-Commands-07#entry-api-uo-finditem) — Reads serial of the first result of the last regular search.
- [UO.FindList](EN-UO-Commands-07#entry-api-uo-findlist) — Searches for downloaded items or mobiles across multiple type/hue. Returns the first serial as a string and stores the entire ordered result for FindItem, FindCount and GetFoundItems.
- [UO.FindMan](EN-UO-Commands-07#entry-api-uo-findman) — Finds one serial by notoriety, distance, height, body and hue. Used to pre-select a target without automatic attack.
- [UO.FindMobile](EN-UO-Commands-07#entry-api-uo-findmobile) — Finds one closest loaded character/creature using joint string filters. The player himself is excluded.
- [UO.FindNotoriety](EN-UO-Commands-07#entry-api-uo-findnotoriety) — Searches for another mobile based on one body/type and allowed notoriety.
- [UO.FindQuantity](EN-UO-Commands-07#entry-api-uo-findquantity) — Reads the current quantity in the first search result.
- [UO.FindType](EN-UO-Commands-07#entry-api-uo-findtype) — Searches among items and characters already downloaded by the client.
- [UO.FindTypeEx](EN-UO-Commands-07#entry-api-uo-findtypeex) — Searches for one graphic and color in a container or on the ground and returns one found ID.
- [UO.FindTypesArrayEx](EN-UO-Commands-07#entry-api-uo-findtypesarrayex) — In one traversal it searches for different graphics, colors and containers and returns the one found ID. The full list is read via GetFoundItems.
- [UO.FindVertical](EN-UO-Commands-07#entry-api-uo-findvertical) — Reads or modifies the allowed height difference in the default search.
- [UO.FireResist](EN-UO-Commands-07#entry-api-uo-fireresist) — Reads the current character's resistance field: fire.
- [UO.Flying](EN-UO-Commands-07#entry-api-uo-flying) — Checks if the character is currently flying.
- [UO.Follow](EN-API-UO-Follow) — Enables background tracking of the loaded character/NPC or movement to point X, Y, Z.
- [UO.FollowAccuracyZ](EN-API-UO-FollowAccuracyZ) — Reads or sets the maximum Z height difference for `Follow` by character or mobile ID.
- [UO.Followers](EN-UO-Commands-07#entry-api-uo-followers) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.FollowersMax](EN-UO-Commands-07#entry-api-uo-followersmax) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.FollowState](EN-API-UO-FollowState) — Returns the state of the Follow route owned by the current script run.
- [UO.FontColor](EN-UO-Commands-07#entry-api-uo-fontcolor) — Sets the hue of subsequent local UO.UOAMessage of this script. Does not change the character's speech color, normal UO.Print, InfoFindList, or IDE theme.
- [UO.Forget](EN-UO-Commands-07#entry-api-uo-forget) — Without a message, removes the stored name from runtime Objects.
- [UO.FoundedParamId](EN-UO-Commands-08#entry-api-uo-foundedparamid) — Returns the number of the matched search pattern alternative.
- [UO.Frozen](EN-UO-Commands-08#entry-api-uo-frozen) — Checks the character's paralysis flag known to the client.
- [UO.FunRunning](EN-UO-Commands-08#entry-api-uo-funrunning) — Checks whether the registered C#-callback with the specified name is executed. Result 1 enables manual pause; a completed or canceled task gives 0.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](EN-UO-Commands-08#entry-api-uo-gameserveripstring) — Reads the configured server address from the client's global settings.
- [UO.GetAbilityID](EN-UO-Commands-08#entry-api-uo-getabilityid) — Resolves a weapon ability name or number string in the ID client directory.
- [UO.GetAbilityName](EN-UO-Commands-08#entry-api-uo-getabilityname) — Returns the name of a weapon's ability from its ID directory.
- [UO.GetActiveAbility](EN-UO-Commands-08#entry-api-uo-getactiveability) — Reads the name of your character's activated combat ability.
- [UO.GetAlive](EN-UO-Commands-08#entry-api-uo-getalive) — Checks for the presence of an object without a sign of death.
- [UO.GetAltName](EN-UO-Commands-08#entry-api-uo-getaltname) — Reads the character's title known to the client: for example, profession or signature after the name.
- [UO.GetArmor](EN-UO-Commands-08#entry-api-uo-getarmor) — Reads the current character's resistance field: physical armor/resistance.
- [UO.GetArrayLength](EN-UO-Commands-08#entry-api-uo-getarraylength) — Counts immediate array cells for limited iteration and safe index reading.
- [UO.GetARStatus](EN-UO-Commands-08#entry-api-uo-getarstatus) — Reads the flag for automatic reconnection of the current manager session or global client.
- [UO.GetAutoBuyDelay](EN-UO-Commands-08#entry-api-uo-getautobuydelay) — automatic-buy delay.
- [UO.GetAutoSellDelay](EN-UO-Commands-08#entry-api-uo-getautoselldelay) — automatic-sell delay.
- [UO.GetBuffBarInfo](EN-UO-Commands-08#entry-api-uo-getbuffbarinfo) — Returns a snapshot of the current character's buff icons.
- [UO.GetCharsListForShard](EN-UO-Commands-08#entry-api-uo-getcharslistforshard) — Returns the character names of the current shard known to the client.
- [UO.GetCliloc](EN-UO-Commands-08#entry-api-uo-getcliloc) — Reads the finished object properties text from OPL. GetTooltip and GetCliloc are synonyms.
- [UO.GetClilocByID](EN-UO-Commands-08#entry-api-uo-getclilocbyid) — Translates the cliloc template from game files and substitutes the passed parameters.
- [UO.GetColdResist](EN-UO-Commands-08#entry-api-uo-getcoldresist) — Reads the current character's resistance field: cold.
- [UO.GetColor](EN-UO-Commands-08#entry-api-uo-getcolor) — Reads the hue of an object and formats it as a hexadecimal string.
- [UO.GetContent](EN-UO-Commands-08#entry-api-uo-getcontent) — Reads the direct contents of a container or loaded items on the ground.
- [UO.GetContextMenu](EN-UO-Commands-08#entry-api-uo-getcontextmenu) — Reads the item strings of the current context menu model.
- [UO.GetDead](EN-UO-Commands-08#entry-api-uo-getdead) — Checks character death.
- [UO.GetDex](EN-UO-Commands-08#entry-api-uo-getdex) — Reads the character's current Dexterity, DEX.
- [UO.GetDexterity](EN-UO-Commands-08#entry-api-uo-getdexterity) — Reads the character's current Dexterity, DEX.
- [UO.GetDir](EN-UO-Commands-08#entry-api-uo-getdir) — Reads the character direction from the client model.
- [UO.GetDirection](EN-UO-Commands-09#entry-api-uo-getdirection) — Reads the character direction from the client model.
- [UO.GetDistance](EN-UO-Commands-09#entry-api-uo-getdistance) — Measures the distance in cells based on the maximum X/Y differences. This is geometric estimation without pathfinding.
- [UO.GetEasyUO](EN-UO-Commands-09#entry-api-uo-geteasyuo) — Reads a string from the user's Windows registry EasyUO.
- [UO.GetEnergyResist](EN-UO-Commands-09#entry-api-uo-getenergyresist) — Reads the current character's resistance field: energy.
- [UO.GetEquipment](EN-UO-Commands-09#entry-api-uo-getequipment) — Reads the list of equipment on non-zero object layers.
- [UO.GetFindedList](EN-UO-Commands-09#entry-api-uo-getfindedlist) — Creates a copy of the list ID of the last normal search.
- [UO.GetFireResist](EN-UO-Commands-09#entry-api-uo-getfireresist) — Reads the current character's resistance field: fire.
- [UO.GetFlags](EN-UO-Commands-09#entry-api-uo-getflags) — Reads the Entity.Flags bitmask from a local known object.
- [UO.GetFlying](EN-UO-Commands-09#entry-api-uo-getflying) — Checks if the character is currently flying.
- [UO.GetFollowers](EN-UO-Commands-09#entry-api-uo-getfollowers) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.GetFollowersMax](EN-UO-Commands-09#entry-api-uo-getfollowersmax) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.GetFoundedText](EN-UO-Commands-09#entry-api-uo-getfoundedtext) — Returns the text of the selected log entry.
- [UO.GetFoundedTextColor](EN-UO-Commands-09#entry-api-uo-getfoundedtextcolor) — Returns the color of the selected log entry.
- [UO.GetFoundedTextID](EN-UO-Commands-09#entry-api-uo-getfoundedtextid) — Returns the number of the matched search pattern alternative.
- [UO.GetFoundedTextIndex](EN-UO-Commands-09#entry-api-uo-getfoundedtextindex) — Returns the current index of the selected entry, if it is still stored in the log.
- [UO.GetFoundedTextSerial](EN-UO-Commands-09#entry-api-uo-getfoundedtextserial) — Returns serial of the author of the selected log entry.
- [UO.GetFoundedTextTimer](EN-UO-Commands-09#entry-api-uo-getfoundedtexttimer) — Returns the millisecond timestamp of the selected log entry.
- [UO.GetFoundItems](EN-UO-Commands-09#entry-api-uo-getfounditems) — Creates a copy of the list ID of the last normal search.
- [UO.GetFrozen](EN-UO-Commands-09#entry-api-uo-getfrozen) — Checks the character's paralysis flag known to the client.
- [UO.GetGlobal](EN-API-UO-GetGlobal) — Reads a text value by key from storage shared by scripts and profiles.
- [UO.GetGlobalShared](EN-API-UO-GetGlobalShared) — Reads a text value by key from storage shared by scripts and profiles.
- [UO.GetGold](EN-UO-Commands-09#entry-api-uo-getgold) — Reads the amount of gold from the current character's status.
- [UO.GetGraphic](EN-UO-Commands-09#entry-api-uo-getgraphic) — Reads the graphic of an item or body of a character and returns it in hexadecimal text.
- [UO.GetGump](EN-API-UO-GetGump) — Reads one field of the selected server gump. Allows you to explicitly set the window selector.
- [UO.GetGumpButtonsDescription](EN-UO-Commands-09#entry-api-uo-getgumpbuttonsdescription) — Returns descriptions of regular server gump buttons.
- [UO.GetGumpCount](EN-UO-Commands-09#entry-api-uo-getgumpcount) — Short version GetGumpsCount: number of active server gumps.
- [UO.GetGumpFullLines](EN-UO-Commands-09#entry-api-uo-getgumpfulllines) — Returns descriptions of all living elements, including nested server gumps.
- [UO.GetGumpID](EN-UO-Commands-09#entry-api-uo-getgumpid) — Reads the GumpID window type ID from the server gump index.
- [UO.GetGumpInfo](EN-API-UO-GetGumpInfo) — Returns a consistent snapshot of the identifiers and elements of a single server gump.
- [UO.GetGumpsCount](EN-UO-Commands-09#entry-api-uo-getgumpscount) — Returns the number of active server gumps.
- [UO.GetGumpSerial](EN-UO-Commands-09#entry-api-uo-getgumpserial) — Reads the serial of the window instance/owner by the server gump index.
- [UO.GetGumpShortLines](EN-UO-Commands-09#entry-api-uo-getgumpshortlines) — Returns descriptions of text elements and buttons of the server gump.
- [UO.GetGumpTextLines](EN-UO-Commands-09#entry-api-uo-getgumptextlines) — Returns non-empty texts of labels, HTML, input fields and labels of server gump switches.
- [UO.GetHidden](EN-UO-Commands-10#entry-api-uo-gethidden) — Tests the character's stealth.
- [UO.GetHP](EN-UO-Commands-10#entry-api-uo-gethp) — Reads the current health from the local model.
- [UO.GetIgnoreList](EN-UO-Commands-10#entry-api-uo-getignorelist) — Shows specific ID added to the serial filter via Ignore.
- [UO.GetInfo](EN-UO-Commands-10#entry-api-uo-getinfo) — Returns the character name only for the exact character selector.
- [UO.GetInt](EN-UO-Commands-10#entry-api-uo-getint) — Reads the character's current Intelligence (INT).
- [UO.GetIntelligence](EN-UO-Commands-10#entry-api-uo-getintelligence) — Reads the character's current Intelligence (INT).
- [UO.GetJournal](EN-UO-Commands-10#entry-api-uo-getjournal) — Reads the text of a line at the current index and selects that entry for GetFoundedText/Line*.
- [UO.GetJournalColor](EN-UO-Commands-10#entry-api-uo-getjournalcolor) — Reads the hue field of a row at the current index without changing the selected entry.
- [UO.GetJournalSerial](EN-UO-Commands-10#entry-api-uo-getjournalserial) — Reads the serial field of a row at the current index without changing the selected entry.
- [UO.GetLandscapeTile](EN-UO-Commands-10#entry-api-uo-getlandscapetile) — Reads the land of one cell of the current card.
- [UO.GetLandTileAt](EN-UO-Commands-10#entry-api-uo-getlandtileat) — Returns the extended land record of the selected cell.
- [UO.GetLandTileData](EN-UO-Commands-10#entry-api-uo-getlandtiledata) — Reads the extended land reference record from tiledata.
- [UO.GetLandTilesArray](EN-UO-Commands-10#entry-api-uo-getlandtilesarray) — Searches for land tiles by graphic/type in a rectangle.
- [UO.GetLandTilesArrayEx](EN-UO-Commands-10#entry-api-uo-getlandtilesarrayex) — Searches for land tiles by graphic/type in a rectangle.
- [UO.GetLastMenuItems](EN-UO-Commands-10#entry-api-uo-getlastmenuitems) — Reads the items of the already open old server menu.
- [UO.GetLayer](EN-UO-Commands-10#entry-api-uo-getlayer) — Reads the name of the equipment layer occupied by an item.
- [UO.GetLayerCount](EN-UO-Commands-10#entry-api-uo-getlayercount) — Counts non-earth geometry records in one cell.
- [UO.GetLife](EN-UO-Commands-10#entry-api-uo-getlife) — Reads the current health from the local model.
- [UO.GetLocked](EN-UO-Commands-10#entry-api-uo-getlocked) — Checks mobile paralysis.
- [UO.GetLuck](EN-UO-Commands-10#entry-api-uo-getluck) — Reads your character's status counter: luck points.
- [UO.GetMana](EN-UO-Commands-10#entry-api-uo-getmana) — Reads the current mana from the local model.
- [UO.GetMapCell](EN-UO-Commands-10#entry-api-uo-getmapcell) — Reads graphic, height and land flags in one map cell.
- [UO.GetMaxHP](EN-UO-Commands-10#entry-api-uo-getmaxhp) — Reads maximum health from the local model.
- [UO.GetMaxLife](EN-UO-Commands-10#entry-api-uo-getmaxlife) — Reads maximum health from the local model.
- [UO.GetMaxMana](EN-UO-Commands-10#entry-api-uo-getmaxmana) — Reads maximum mana from the local model.
- [UO.GetMaxStam](EN-UO-Commands-10#entry-api-uo-getmaxstam) — Reads the maximum endurance from the local model.
- [UO.GetMaxStamina](EN-UO-Commands-10#entry-api-uo-getmaxstamina) — Reads the maximum endurance from the local model.
- [UO.GetMaxWeight](EN-UO-Commands-10#entry-api-uo-getmaxweight) — Reads your character's status counter: maximum weight in stones.
- [UO.GetMenuItems](EN-UO-Commands-10#entry-api-uo-getmenuitems) — Reads the items of the already open old server menu.
- [UO.GetMenuItemsEx](EN-UO-Commands-11#entry-api-uo-getmenuitemsex) — Reads the items of the already open old server menu.
- [UO.GetMobile](EN-UO-Commands-11#entry-api-uo-getmobile) — Collects a compact record of properties one by one ID.
- [UO.GetMobiles](EN-UO-Commands-11#entry-api-uo-getmobiles) — Gets an array ID of matching loaded characters/NPC.
- [UO.GetMultiAllParts](EN-UO-Commands-11#entry-api-uo-getmultiallparts) — Reads records of a component of one house.
- [UO.GetMultiPartsAtPosition](EN-UO-Commands-11#entry-api-uo-getmultipartsatposition) — Reads the components of houses in the specified world cell.
- [UO.GetMultis](EN-UO-Commands-11#entry-api-uo-getmultis) — List of loaded objects recognized by the client as home/multi.
- [UO.GetName](EN-UO-Commands-11#entry-api-uo-getname) — Reads the name of an item or character known to the client.
- [UO.GetNextStepZ](EN-UO-Commands-11#entry-api-uo-getnextstepz) — Calculates the estimated height of the next step in the specified direction.
- [UO.GetNotoriety](EN-UO-Commands-11#entry-api-uo-getnotoriety) — Reads the character's reputation from the client model.
- [UO.GetParalisa](EN-UO-Commands-11#entry-api-uo-getparalisa) — Checks the character's paralysis flag known to the client.
- [UO.GetParalysed](EN-UO-Commands-11#entry-api-uo-getparalysed) — Checks the character's paralysis flag known to the client.
- [UO.GetParalyzed](EN-UO-Commands-11#entry-api-uo-getparalyzed) — Checks the character's paralysis flag known to the client.
- [UO.GetParent](EN-UO-Commands-11#entry-api-uo-getparent) — Reads the item's immediate parent.
- [UO.GetPathArray](EN-UO-Commands-11#entry-api-uo-getpatharray) — Returns the path from the character's current position to X/Y without performing a move.
- [UO.GetPathArray3D](EN-UO-Commands-11#entry-api-uo-getpatharray3d) — Calculates an array of the complete path between two points in the world with height control and additional filters.
- [UO.GetPauseScriptOnDisconnectStatus](EN-UO-Commands-11#entry-api-uo-getpausescriptondisconnectstatus) — Reads the disconnect-pause policy of the current C# execution owner.
- [UO.GetPetsCurrent](EN-UO-Commands-11#entry-api-uo-getpetscurrent) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.GetPetsMax](EN-UO-Commands-11#entry-api-uo-getpetsmax) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.GetPhysicalResist](EN-UO-Commands-11#entry-api-uo-getphysicalresist) — Reads the current character's resistance field: physical armor/resistance.
- [UO.GetPing](EN-UO-Commands-11#entry-api-uo-getping) — Reads the game server response delay. Without argument, uses the last dimension; with a timeout requests a fresh response.
- [UO.GetPlayerStatusText](EN-UO-Commands-11#entry-api-uo-getplayerstatustext) — Generates a short text of the object's name and health.
- [UO.GetPoisoned](EN-UO-Commands-11#entry-api-uo-getpoisoned) — Checks the character's poisoning.
- [UO.GetPoisonResist](EN-UO-Commands-11#entry-api-uo-getpoisonresist) — Reads the current character's resistance field: poison.
- [UO.GetPrice](EN-UO-Commands-11#entry-api-uo-getprice) — Reads the Item.Price known to the client for a serial item.
- [UO.GetProfile](EN-UO-Commands-12#entry-api-uo-getprofile) — Reads the public character description that the server sends for the Profile window.
- [UO.GetQuantity](EN-UO-Commands-12#entry-api-uo-getquantity) — Reads the number of units in one item stack.
- [UO.GetQuestArrow](EN-UO-Commands-12#entry-api-uo-getquestarrow) — Reads the position of the server task arrow. Allows the script to know where the arrow received from the server is pointing; She doesn't read the Track command.
- [UO.GetRace](EN-UO-Commands-12#entry-api-uo-getrace) — Reads the character's race from the client model.
- [UO.GetResist](EN-UO-Commands-12#entry-api-uo-getresist) — Reads one of your character's resistances using a numeric or string selector.
- [UO.GetResistCold](EN-UO-Commands-12#entry-api-uo-getresistcold) — Reads the current character's resistance field: cold.
- [UO.GetResistEnergy](EN-UO-Commands-12#entry-api-uo-getresistenergy) — Reads the current character's resistance field: energy.
- [UO.GetResistFire](EN-UO-Commands-12#entry-api-uo-getresistfire) — Reads the current character's resistance field: fire.
- [UO.GetResistPhysical](EN-UO-Commands-12#entry-api-uo-getresistphysical) — Reads the current character's resistance field: physical armor/resistance.
- [UO.GetResistPoison](EN-UO-Commands-12#entry-api-uo-getresistpoison) — Reads the current character's resistance field: poison.
- [UO.GetRun](EN-UO-Commands-12#entry-api-uo-getrun) — Checks the running flag in the last known direction mobile.
- [UO.GetRunMountTimer](EN-UO-Commands-12#entry-api-uo-getrunmounttimer) — Shows the configured interval of one horse running step in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.
- [UO.GetRunUnMountTimer](EN-UO-Commands-12#entry-api-uo-getrununmounttimer) — Shows the configured interval of one walking step in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.
- [UO.GetScriptName](EN-UO-Commands-12#entry-api-uo-getscriptname) — Reads the display name of the active run.
- [UO.GetScriptPath](EN-UO-Commands-12#entry-api-uo-getscriptpath) — Reads the path of the active startup source file.
- [UO.GetScriptsCount](EN-UO-Commands-12#entry-api-uo-getscriptscount) — Counts active runs in this client.
- [UO.GetScriptsList](EN-UO-Commands-12#entry-api-uo-getscriptslist) — Returns the current numeric script indexes.
- [UO.GetScriptState](EN-UO-Commands-12#entry-api-uo-getscriptstate) — Reads the execution status by index.
- [UO.GetSerial](EN-UO-Commands-12#entry-api-uo-getserial) — Resolves the object's name to its serial and formats serial as a hex string.
- [UO.GetSex](EN-UO-Commands-12#entry-api-uo-getsex) — Reads the gender and race code from the client model.
- [UO.GetShopList](EN-UO-Commands-12#entry-api-uo-getshoplist) — Reads the products of the last active offer of the NPC-seller. Allows you to check the type, quantity and price before buying or selling.
- [UO.GetSkillCap](EN-UO-Commands-12#entry-api-uo-getskillcap) — Reads the skill limit received from the server.
- [UO.GetSkillCurrentValue](EN-UO-Commands-12#entry-api-uo-getskillcurrentvalue) — Reads the effective value of the skill with modifiers.
- [UO.GetSkillLockState](EN-UO-Commands-12#entry-api-uo-getskilllockstate) — Reads the local skill change mode.
- [UO.GetSkillValue](EN-UO-Commands-12#entry-api-uo-getskillvalue) — Reads the base value of the skill without modifiers.
- [UO.GetStam](EN-UO-Commands-12#entry-api-uo-getstam) — Reads the current stamina from the local model.
- [UO.GetStamina](EN-UO-Commands-12#entry-api-uo-getstamina) — Reads the current stamina from the local model.
- [UO.GetStaticArt](EN-UO-Commands-13#entry-api-uo-getstaticart) — Gets a single Graphic image from the installed Ultima Online graphics files and returns it in memory in BMP format.
- [UO.GetStaticTileAt](EN-UO-Commands-13#entry-api-uo-getstatictileat) — Returns an extended record of one record above the ground of the selected cell.
- [UO.GetStaticTileData](EN-UO-Commands-13#entry-api-uo-getstatictiledata) — Reads the static graphic extended help entry from tiledata.
- [UO.GetStaticTiles](EN-UO-Commands-13#entry-api-uo-getstatictiles) — Reads entries above the ground in one cell of the current map.
- [UO.GetStaticTilesArray](EN-UO-Commands-13#entry-api-uo-getstatictilesarray) — Searches for Static/Multi/Item entries by graphic/type in a rectangle.
- [UO.GetStaticTilesArrayEx](EN-UO-Commands-13#entry-api-uo-getstatictilesarrayex) — Searches for Static/Multi/Item entries by graphic/type in a rectangle.
- [UO.GetStatLockState](EN-UO-Commands-12#entry-api-uo-getstatlockstate) — Reads the local characteristic change mode.
- [UO.GetStatus](EN-UO-Commands-13#entry-api-uo-getstatus) — Sends a server request for the status of the specified mobile.
- [UO.GetStr](EN-UO-Commands-13#entry-api-uo-getstr) — Reads the current power (Strength, Str) of the character.
- [UO.GetStrength](EN-UO-Commands-13#entry-api-uo-getstrength) — Reads the current power (Strength, Str) of the character.
- [UO.GetSurfaceZ](EN-UO-Commands-13#entry-api-uo-getsurfacez) — Reads the average height of the ground surface in a cell.
- [UO.GetTileFlags](EN-UO-Commands-13#entry-api-uo-gettileflags) — Reads the bitmask of the graphic properties from the tiledata entry.
- [UO.GetTileHeight](EN-UO-Commands-13#entry-api-uo-gettileheight) — Reads the height of graphic from the tiledata entry.
- [UO.GetTileLayer](EN-UO-Commands-13#entry-api-uo-gettilelayer) — Reads the equipment layer number from the tiledata entry.
- [UO.GetTileName](EN-UO-Commands-13#entry-api-uo-gettilename) — Reads the title graphic from the tiledata entry.
- [UO.GetTileXYM](EN-UO-Commands-13#entry-api-uo-gettilexym) — Reads the matching graphic ID from the object chain of the cell of the currently loaded game card.
- [UO.GetTitle](EN-UO-Commands-13#entry-api-uo-gettitle) — Reads the character's title known to the client: for example, profession or signature after the name.
- [UO.GetTooltip](EN-UO-Commands-13#entry-api-uo-gettooltip) — Reads the finished object properties text from OPL. GetTooltip and GetCliloc are synonyms.
- [UO.GetTooltipRec](EN-UO-Commands-13#entry-api-uo-gettooltiprec) — Reads structured properties: cliloc ID and parameters of each entry OPL.
- [UO.GetTradeContainer](EN-UO-Commands-13#entry-api-uo-gettradecontainer) — Returns the numeric serial of one of the two exchange containers.
- [UO.GetTradeOpponent](EN-UO-Commands-13#entry-api-uo-gettradeopponent) — Returns the numeric serial of the partner character.
- [UO.GetTradeOpponentName](EN-UO-Commands-13#entry-api-uo-gettradeopponentname) — Returns the partner name received along with the exchange window.
- [UO.GetType](EN-UO-Commands-13#entry-api-uo-gettype) — Reads the numeric graphic of an item or character's body.
- [UO.GetUserCodepage](EN-UO-Commands-13#entry-api-uo-getusercodepage) — Returns Encoding.Default.CodePage without reading profile settings.
- [UO.GetUserStatic](EN-UO-Commands-13#entry-api-uo-getuserstatic) — Reads a saved user static record.
- [UO.GetUserStatics](EN-UO-Commands-13#entry-api-uo-getuserstatics) — Reads state.UserStatics.
- [UO.GetWalkMountTimer](EN-UO-Commands-13#entry-api-uo-getwalkmounttimer) — Shows the configured interval of one step of horseback walking in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.
- [UO.GetWalkUnmountTimer](EN-UO-Commands-13#entry-api-uo-getwalkunmounttimer) — Shows the configured interval of one walking step in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.
- [UO.GetWeaponAbilities](EN-UO-Commands-13#entry-api-uo-getweaponabilities) — Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order.
- [UO.GetWeight](EN-UO-Commands-13#entry-api-uo-getweight) — Reads your character's status counter: current weight in stones.
- [UO.GetWord](EN-UO-Commands-14#entry-api-uo-getword) — Gets a single word or field from text. Useful for parsing coordinates, a list of priorities, or saved script settings.
- [UO.GetWordCount](EN-UO-Commands-14#entry-api-uo-getwordcount) — Counts non-empty text fields. Allows you to check the number of coordinates before parsing and determine the boundaries of enumeration of the list.
- [UO.GetWorldCell](EN-UO-Commands-14#entry-api-uo-getworldcell) — Reads extended ground records, above ground records, and loaded world items in the selected area.
- [UO.GetWorldItems](EN-UO-Commands-14#entry-api-uo-getworlditems) — Returns an array ID of world items or the selected container.
- [UO.GetWorldNum](EN-UO-Commands-14#entry-api-uo-getworldnum) — Reads the current card number from the client model.
- [UO.GetWorldTilesArray](EN-UO-Commands-14#entry-api-uo-getworldtilesarray) — Reads extended ground records, above ground records, and loaded world items in the selected area.
- [UO.GetX](EN-UO-Commands-14#entry-api-uo-getx) — Reads the X field of the loaded object or current character.
- [UO.GetY](EN-UO-Commands-14#entry-api-uo-gety) — Reads the Y field of the loaded object or current character.
- [UO.GetYellowBar](EN-UO-Commands-14#entry-api-uo-getyellowbar) — Checks the yellow health bar flag mobile.
- [UO.GetZ](EN-UO-Commands-14#entry-api-uo-getz) — Reads the Z field of the loaded object or current character.
- [UO.GListClear](EN-UO-Commands-08#entry-api-uo-glistclear) — Clears the entire temporary list before a new series of actions.
- [UO.GListGet](EN-UO-Commands-08#entry-api-uo-glistget) — Reads a value from a temporary list by rule or counter name.
- [UO.GListPosName](EN-UO-Commands-08#entry-api-uo-glistposname) — Reads the record name by its position to enumerate the rules.
- [UO.GListPosValue](EN-UO-Commands-08#entry-api-uo-glistposvalue) — Reads the value of an entry by position, for example graphic, from a pre-populated list.
- [UO.GListSet](EN-UO-Commands-08#entry-api-uo-glistset) — Writes a named value to a temporary list: for example, graphic loot rules or a counter for processed items.
- [UO.GListSize](EN-UO-Commands-08#entry-api-uo-glistsize) — Counts named entries in a temporary list to check for emptiness or limit brute force.
- [UO.GlobalChatActiveChannel](EN-UO-Commands-14#entry-api-uo-globalchatactivechannel) — Reads ChatManager.CurrentChannelName.
- [UO.GlobalChatChannelsList](EN-UO-Commands-14#entry-api-uo-globalchatchannelslist) — Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).
- [UO.GlobalChatJoinChannel](EN-UO-Commands-14#entry-api-uo-globalchatjoinchannel) — Requests entry into the global chat channel.
- [UO.GlobalChatLeaveChannel](EN-UO-Commands-14#entry-api-uo-globalchatleavechannel) — Requests to leave the global chat channel.
- [UO.GlobalChatSendMsg](EN-UO-Commands-14#entry-api-uo-globalchatsendmsg) — Sends a message to the global chat.
- [UO.Gold](EN-UO-Commands-14#entry-api-uo-gold) — Reads the amount of gold from the current character's status.
- [UO.Grab](EN-UO-Commands-14#entry-api-uo-grab) — Transfers an item to the specified/receiving container, or opens the item selection.
- [UO.Ground](EN-UO-Commands-14#entry-api-uo-ground) — Returns a special land designator for the search container parameter or transfer destination.
- [UO.GumpAutoCheckBox](EN-UO-Commands-14#entry-api-uo-gumpautocheckbox) — Sets the value of the element once in the first suitable server gump; if the element does not exist yet, saves the wait.
- [UO.GumpAutoRadiobutton](EN-UO-Commands-14#entry-api-uo-gumpautoradiobutton) — Sets the value of the element once in the first suitable server gump; if the element does not exist yet, saves the wait.
- [UO.GumpAutoTextEntry](EN-UO-Commands-14#entry-api-uo-gumpautotextentry) — Sets the value of the element once in the first suitable server gump; if the element does not exist yet, saves the wait.
- [UO.GumpExists](EN-UO-Commands-14#entry-api-uo-gumpexists) — Checks for the presence of a server gump using one selector or an exact serial/GumpID pair.
- [UO.GumpObject](EN-UO-Commands-14#entry-api-uo-gumpobject) — Selects an existing server gump for subsequent calls.

<a name="uo-letter-h"></a>

## H

- [UO.Help](EN-UO-Commands-15#entry-api-uo-help) — Displays a local hint about C# Scripts IDE.
- [UO.HelpRequest](EN-UO-Commands-15#entry-api-uo-helprequest) — Requests the server help menu.
- [UO.Hex2Int](EN-UO-Commands-15#entry-api-uo-hex2int) — Converts a numeric value or numeric text to an int.
- [UO.Hidden](EN-UO-Commands-15#entry-api-uo-hidden) — Tests the character's stealth.
- [UO.Hide](EN-API-UO-Hide) — Hide hides a loaded object locally without using Hiding.
- [UO.HighJournal](EN-UO-Commands-15#entry-api-uo-highjournal) — Returns the maximum available log index.
- [UO.HP](EN-UO-Commands-14#entry-api-uo-hp) — Reads the current health from the local model.
- [UO.HTTP_Body](EN-UO-Commands-14#entry-api-uo-http_body) — Reads the text of the last HTTP-response of this script.
- [UO.HTTP_Get](EN-UO-Commands-14#entry-api-uo-http_get) — Loads data on HTTP/HTTPS. Suitable for reading settings from your service or receiving a file; does not manage the game connection or run downloaded code.
- [UO.HTTP_Header](EN-UO-Commands-14#entry-api-uo-http_header) — Reads the headers of the last HTTP response of this script: for example, Content-Type, to find out the declared data format. This is not the response body, request headers, or numeric code HTTP.
- [UO.HTTP_Post](EN-UO-Commands-15#entry-api-uo-http_post) — Sends a text to its HTTP service using the POST method and returns the response text.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](EN-UO-Commands-15#entry-api-uo-ignore) — Adds or removes serial to the normal search ignore list.
- [UO.IgnoreDistanceCheck](EN-UO-Commands-15#entry-api-uo-ignoredistancecheck) — Read without arguments; change with one argument — skipping the local distance check.
- [UO.IgnoreOff](EN-UO-Commands-15#entry-api-uo-ignoreoff) — Removes one serial from the normal ignore list.
- [UO.IgnoreReset](EN-UO-Commands-15#entry-api-uo-ignorereset) — Clears the normal list of ignored serial.
- [UO.IgnoreStaminaCheck](EN-UO-Commands-15#entry-api-uo-ignorestaminacheck) — Read without arguments; change with one argument — skipping the local stamina threshold.
- [UO.Info](EN-API-UO-Info) — Reports details for a client-known item or mobile. A script receives the report as text.
- [UO.InfoColor](EN-API-UO-InfoColor) — Reports the hue of an item or mobile. With no arguments, chat prompts for a target and a script reads the last target.
- [UO.InfoFindList](EN-API-UO-InfoFindList) — Reports saved find-list entries and their count.
- [UO.InfoGump](EN-API-UO-InfoGump) — Inspects one open game window by ID or index. Without arguments, selects the latest.
- [UO.InfoGumps](EN-API-UO-InfoGumps) — Lists open game windows.
- [UO.InfoTile](EN-API-UO-InfoTile) — Reports map tile data. In a script without arguments, reads the tile under the character.
- [UO.Inj2EUO](EN-UO-Commands-15#entry-api-uo-inj2euo) — Encodes the 32-bit number serial with the letters A..Z for EasyUO.
- [UO.InJournal](EN-UO-Commands-15#entry-api-uo-injournal) — Searches for a message in the local log and saves the found record with its fields.
- [UO.InJournalBetweenTimes](EN-UO-Commands-15#entry-api-uo-injournalbetweentimes) — Searches for a string between two execution timestamps and stores the newest matching entry.
- [UO.InParty](EN-UO-Commands-15#entry-api-uo-inparty) — Checks the presence of a current group based on the client's Party status.
- [UO.Int](EN-UO-Commands-15#entry-api-uo-int) — Reads the character's current Intelligence (INT).
- [UO.Int2Hex](EN-UO-Commands-15#entry-api-uo-int2hex) — Formats an int as a hexadecimal serial string.
- [UO.Intelligence](EN-UO-Commands-15#entry-api-uo-intelligence) — Reads the character's current Intelligence (INT).
- [UO.InviteToParty](EN-UO-Commands-15#entry-api-uo-invitetoparty) — Requests an invitation for a character to join the group.
- [UO.IsActiveSpellAbility](EN-UO-Commands-15#entry-api-uo-isactivespellability) — Checks whether the server has reported the active state of the selected ability/spell.
- [UO.IsAlive](EN-UO-Commands-15#entry-api-uo-isalive) — Checks for the presence of an object without a sign of death.
- [UO.IsContainer](EN-UO-Commands-15#entry-api-uo-iscontainer) — Checks the Container flag in the tiledata of the graphic type of the loaded item.
- [UO.IsDead](EN-UO-Commands-15#entry-api-uo-isdead) — Checks character death.
- [UO.IsFemale](EN-UO-Commands-15#entry-api-uo-isfemale) — Checks the sign of female gender mobile.
- [UO.IsFlying](EN-UO-Commands-15#entry-api-uo-isflying) — Checks if the character is currently flying.
- [UO.IsFrozen](EN-UO-Commands-15#entry-api-uo-isfrozen) — Checks the character's paralysis flag known to the client.
- [UO.IsGump](EN-UO-Commands-15#entry-api-uo-isgump) — Checks if there is at least one active server gump.
- [UO.IsGumpCanBeClosed](EN-UO-Commands-15#entry-api-uo-isgumpcanbeclosed) — Checks whether local right-click closing of server gump is allowed.
- [UO.IsHidden](EN-UO-Commands-15#entry-api-uo-ishidden) — Tests the character's stealth.
- [UO.IsHouse](EN-UO-Commands-16#entry-api-uo-ishouse) — Checks the multi flag for a loaded object: a house, a ship, or another multi-tile structure.
- [UO.IsMineTile](EN-UO-Commands-16#entry-api-uo-isminetile) — Checks the characteristics of a cell against local map data.
- [UO.IsMovable](EN-UO-Commands-16#entry-api-uo-ismovable) — Checks local signs of portability of a known item using the Classic UO selection rules.
- [UO.IsMoving](EN-UO-Commands-16#entry-api-uo-ismoving) — Reads the character’s current movement on the client map.
- [UO.IsNPC](EN-UO-Commands-16#entry-api-uo-isnpc-explicit) — Checks whether the given ID identifies a loaded mobile, including a player.
- [UO.IsNpc](EN-UO-Commands-16#entry-api-uo-isnpc) — Checks whether a mobile, including a player, is loaded. With no arguments, checks your character.
- [UO.IsObjectExists](EN-UO-Commands-16#entry-api-uo-isobjectexists) — Checks the presence of a non-deleted object in the client's local world.
- [UO.IsOnline](EN-UO-Commands-16#entry-api-uo-isonline) — Checks if the current session is in the game world and if its game connection is open. Use before a character action or while waiting for entry.
- [UO.IsParalysed](EN-UO-Commands-16#entry-api-uo-isparalysed) — Checks the character's paralysis flag known to the client.
- [UO.IsParalyzed](EN-UO-Commands-16#entry-api-uo-isparalyzed) — Checks the character's paralysis flag known to the client.
- [UO.IsPoisoned](EN-UO-Commands-16#entry-api-uo-ispoisoned) — Checks the character's poisoning.
- [UO.IsRunning](EN-UO-Commands-16#entry-api-uo-isrunning) — Checks the running flag in the last known direction mobile.
- [UO.IsTrade](EN-UO-Commands-16#entry-api-uo-istrade) — Checks for an open secure exchange window.
- [UO.IsTreeTile](EN-UO-Commands-16#entry-api-uo-istreetile) — Checks the characteristics of a cell against local map data.
- [UO.IsWaitTargetActive](EN-UO-Commands-16#entry-api-uo-iswaittargetactive) — Checks whether prepared responses remain in the target queue.
- [UO.IsWarMode](EN-UO-Commands-16#entry-api-uo-iswarmode) — Checks mobile's fighting stance.
- [UO.IsWaterTile](EN-UO-Commands-16#entry-api-uo-iswatertile) — Checks the characteristics of a cell against local map data.
- [UO.IsWorldCellPassable](EN-UO-Commands-16#entry-api-uo-isworldcellpassable) — Checks one transition to an adjacent world cell and returns the passable flag along with the height.
- [UO.IsYellowHits](EN-UO-Commands-16#entry-api-uo-isyellowhits) — Checks the yellow health bar flag mobile.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](EN-UO-Commands-16#entry-api-uo-journal) — Reads the text of a line at the current index and selects that entry for GetFoundedText/Line*.
- [UO.JournalColor](EN-UO-Commands-16#entry-api-uo-journalcolor) — Reads the hue field of a row at the current index without changing the selected entry.
- [UO.JournalSerial](EN-UO-Commands-16#entry-api-uo-journalserial) — Reads the serial field of a row at the current index without changing the selected entry.
- [UO.JournalTimer](EN-UO-Commands-16#entry-api-uo-journaltimer) — Reads the timestamp field of a row at the current index without changing the selected entry.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](EN-UO-Commands-16#entry-api-uo-keepgumpopen) — keeping a game window open.
- [UO.KeyPress](EN-UO-Commands-16#entry-api-uo-keypress) — Synthesizes one or more virtual-key presses.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](EN-API-UO-LastAttack) — Reads the serial of the last attack target.
- [UO.LastContainer](EN-API-UO-LastContainer) — Reads serial of the last container.
- [UO.LastGump](EN-UO-Commands-16#entry-api-uo-lastgump) — Reads one field of the selected server gump. Uses the window selected by this script or the last element of the current list.
- [UO.LastJournalMessage](EN-UO-Commands-16#entry-api-uo-lastjournalmessage) — Reads the text of the newest local log entry.
- [UO.LastMessage](EN-UO-Commands-16#entry-api-uo-lastmessage) — Reads the text of the newest local log entry.
- [UO.LastObject](EN-API-UO-LastObject) — Reads the serial of the last used object.
- [UO.LastStatus](EN-UO-Commands-16#entry-api-uo-laststatus) — Returns the serial of the last object for which the client accepted the status.
- [UO.LastStatusX](EN-UO-Commands-17#entry-api-uo-laststatusx) — Returns the stored X coordinate of the last accepted status object.
- [UO.LastStatusY](EN-UO-Commands-17#entry-api-uo-laststatusy) — Returns the stored Y coordinate of the last accepted status object.
- [UO.LastStepQUsedDoor](EN-UO-Commands-17#entry-api-uo-laststepquseddoor) — Reads or manually changes the door opening attempt flag of the last StepQ command.
- [UO.LastTarget](EN-UO-Commands-17#entry-api-uo-lasttarget) — Reads serial of the last saved target object.
- [UO.LastTargetX](EN-UO-Commands-17#entry-api-uo-lasttargetx) — Reads the X coordinate saved when the last target was selected.
- [UO.LastTargetY](EN-UO-Commands-17#entry-api-uo-lasttargety) — Reads the Y coordinate saved when the last target was selected.
- [UO.LastTile](EN-UO-Commands-17#entry-api-uo-lasttile) — Reads the last saved tile target.
- [UO.Launch](EN-UO-Commands-17#entry-api-uo-launch) — Starts an external program or opens a document through Windows.
- [UO.LClick](EN-UO-Commands-16#entry-api-uo-lclick) — Synthesizes a single mouse click: left button.
- [UO.LDblClick](EN-UO-Commands-16#entry-api-uo-ldblclick) — Synthesizes a double mouse click: left button.
- [UO.Life](EN-UO-Commands-17#entry-api-uo-life) — Reads the current health from the local model.
- [UO.Light](EN-UO-Commands-17#entry-api-uo-light) — Locally sets the overall illumination of the client.
- [UO.LimitMove](EN-API-UO-LimitMove) — UO.LimitMove() returns the maximum tile distance to a destination; UO.LimitMove(distance) changes it and returns the new value.
- [UO.LineCount](EN-UO-Commands-17#entry-api-uo-linecount) — Reads the number of matching rows from the last search.
- [UO.LineID](EN-UO-Commands-17#entry-api-uo-lineid) — Returns the numeric serial of the author of the selected log entry.
- [UO.LineIndex](EN-UO-Commands-17#entry-api-uo-lineindex) — Returns the current index of the selected entry, if it is still stored in the log.
- [UO.LineMsgType](EN-UO-Commands-17#entry-api-uo-linemsgtype) — Returns the network message type of the selected log entry.
- [UO.LineName](EN-UO-Commands-17#entry-api-uo-linename) — Returns the author name of the selected journal entry.
- [UO.LineTextColor](EN-UO-Commands-17#entry-api-uo-linetextcolor) — Returns the numeric color of the selected log entry.
- [UO.LineTextFont](EN-UO-Commands-17#entry-api-uo-linetextfont) — Returns the font of the selected log entry.
- [UO.LineTime](EN-UO-Commands-17#entry-api-uo-linetime) — Returns the calendar timestamp of the selected log entry.
- [UO.LineType](EN-UO-Commands-17#entry-api-uo-linetype) — Returns the text category of the selected log entry.
- [UO.LoadHotkeys](EN-UO-Commands-17#entry-api-uo-loadhotkeys) — Loads saved macros and hotkeys.
- [UO.LOSOptions](EN-UO-Commands-16#entry-api-uo-losoptions) — Reads or saves the local parameter mask LOS runtime.
- [UO.LowJournal](EN-UO-Commands-17#entry-api-uo-lowjournal) — Returns the minimum available log index.
- [UO.Luck](EN-UO-Commands-17#entry-api-uo-luck) — Reads your character's status counter: luck points.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](EN-UO-Commands-17#entry-api-uo-makefakeitem) — Creates or modifies only a local client item.
- [UO.Mana](EN-UO-Commands-17#entry-api-uo-mana) — Reads the current mana from the local model.
- [UO.MassMove](EN-UO-Commands-17#entry-api-uo-massmove) — Enables a one-time mass transfer of items of the selected type.
- [UO.MassPriceMove](EN-UO-Commands-17#entry-api-uo-masspricemove) — Enables mass transfer of items of one TYPE with automatic pricing in your vendor's inventory.
- [UO.MaxHP](EN-UO-Commands-18#entry-api-uo-maxhp) — Reads maximum health from the local model.
- [UO.MaxLife](EN-UO-Commands-18#entry-api-uo-maxlife) — Reads maximum health from the local model.
- [UO.MaxMana](EN-UO-Commands-18#entry-api-uo-maxmana) — Reads maximum mana from the local model.
- [UO.MaxStam](EN-UO-Commands-18#entry-api-uo-maxstam) — Reads the maximum endurance from the local model.
- [UO.MaxStamina](EN-UO-Commands-18#entry-api-uo-maxstamina) — Reads the maximum endurance from the local model.
- [UO.MaxWeight](EN-UO-Commands-18#entry-api-uo-maxweight) — Reads your character's status counter: maximum weight in stones.
- [UO.MenuHookPresent](EN-UO-Commands-18#entry-api-uo-menuhookpresent) — `UO.MenuHookPresent()` removes expired registrations and returns `1` if this client has any active rule from any owner, otherwise `0`.
- [UO.MenuPresent](EN-UO-Commands-18#entry-api-uo-menupresent) — MenuPresent directly calls WaitingMenu.
- [UO.Messenger](EN-UO-Commands-18#entry-api-uo-messenger) — Creates an object for text notifications and receiving Telegram, Discord or Viber messages.
- [UO.MFGI](EN-UO-Commands-17#entry-api-uo-mfgi) — Prints the current list of search results.
- [UO.MobileCanBeRenamed](EN-UO-Commands-18#entry-api-uo-mobilecanberenamed) — Checks the client's known sign of the ability to rename mobile.
- [UO.Morph](EN-UO-Commands-18#entry-api-uo-morph) — Locally changes the current character's graphic.
- [UO.Mount](EN-API-UO-Mount) — Mount and Dismount send a protocol use-object request without a manual double-click or the war-mode attack policy.
- [UO.Move](EN-API-UO-Move) — Reads the character’s current movement on the client map.
- [UO.moveBetweenTwoCorners](EN-UO-Commands-25#entry-api-uo-movebetweentwocorners) — Diagonal resolution with two side squares blocked.
- [UO.MoveBoat](EN-UO-Commands-18#entry-api-uo-moveboat) — Requests the direction and speed of the boat.
- [UO.moveCheckStamina](EN-UO-Commands-25#entry-api-uo-movecheckstamina) — minimum movement stamina for this execution.
- [UO.moveExitOnDisconnect](EN-API-UO-moveExitOnDisconnect) — Stop/refuse movement when the connection is disconnected.
- [UO.moveHeuristicMult](EN-UO-Commands-25#entry-api-uo-moveheuristicmult) — Pathfinder heuristic multiplier as a percentage.
- [UO.moveHiddenObstacleRadius](EN-API-UO-moveHiddenObstacleRadius) — Reads or sets the hidden-obstacle bypass radius for the current run. The initial value is 10 tiles.
- [UO.MoveItem](EN-UO-Commands-18#entry-api-uo-moveitem) — Transfers one specific item/stack via serial: capture and drop into a container or onto the ground.
- [UO.MoveItems](EN-UO-Commands-18#entry-api-uo-moveitems) — Transfers all suitable items directly from one container to another or to the ground.
- [UO.MoveOff](EN-UO-Commands-18#entry-api-uo-moveoff) — Changes the MoveEnabled flag in the runtime state. This is not a universal character lock: MoveXYZ, Step and mouse are not controlled by this flag.
- [UO.MoveOn](EN-UO-Commands-18#entry-api-uo-moveon) — Changes the MoveEnabled flag in the runtime state. This is not a universal character lock: MoveXYZ, Step and mouse are not controlled by this flag.
- [UO.moveOpenDoor](EN-UO-Commands-25#entry-api-uo-moveopendoor) — Attempts to open doors in the direction of travel.
- [UO.MoverStop](EN-UO-Commands-18#entry-api-uo-moverstop) — Stops Pathfinder's automatic route.
- [UO.moveThroughCorner](EN-UO-Commands-25#entry-api-uo-movethroughcorner) — Resolution of the diagonal between cells with one side cell blocked.
- [UO.moveThroughNPC](EN-UO-Commands-25#entry-api-uo-movethroughnpc) — Allowing attempts to pass through characters.
- [UO.moveTurnCost](EN-UO-Commands-25#entry-api-uo-moveturncost) — Additional cost of changing direction when finding a path.
- [UO.MoveXY](EN-API-UO-MoveXY) — Moves the character to X/Y with five required parameters and waits for the result. Up to eight optional arguments can follow the five required arguments in the order shown.
- [UO.MoveXYZ](EN-API-UO-MoveXYZ) — Moves the character to a point in the world with separate horizontal and vertical tolerances.
- [UO.Moving](EN-UO-Commands-18#entry-api-uo-moving) — Reads the character’s current movement on the client map.
- [UO.Msg](EN-UO-Commands-18#entry-api-uo-msg) — Shows a local message about script progress or stopping condition. You see it, not other players.

<a name="uo-letter-n"></a>

## N

- [UO.Name](EN-UO-Commands-18#entry-api-uo-name) — Reads the character's name.
- [UO.Notoriety](EN-UO-Commands-18#entry-api-uo-notoriety) — Reads the character's reputation from the client model.
- [UO.NumGumpButton](EN-UO-Commands-18#entry-api-uo-numgumpbutton) — Activates an existing server gump button based on the strict window index and exact ButtonID.
- [UO.NumGumpCheckBox](EN-UO-Commands-18#entry-api-uo-numgumpcheckbox) — Sets the state of the flag in the server gump by index.
- [UO.NumGumpRadiobutton](EN-UO-Commands-18#entry-api-uo-numgumpradiobutton) — Sets the state of a radio button in a server gump by index.
- [UO.NumGumpTextEntry](EN-UO-Commands-18#entry-api-uo-numgumptextentry) — Sets the text of the input field in the server gump by index.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](EN-UO-Commands-18#entry-api-uo-objatlayer) — Finds an item on the specified layer of your own character's equipment.
- [UO.ObjAtLayerEx](EN-UO-Commands-18#entry-api-uo-objatlayerex) — Reads an item/container in the specified layer for the specified loaded character.
- [UO.ObstacleLookAhead](EN-UO-Commands-18#entry-api-uo-obstaclelookahead) — Read without arguments; change with one argument — route look-ahead.
- [UO.ObstacleScanDistance](EN-UO-Commands-18#entry-api-uo-obstaclescandistance) — Read without arguments; change with one argument — lateral detour budget.
- [UO.Online](EN-UO-Commands-18#entry-api-uo-online) — Checks if the current session is in the game world and if its game connection is open. Use before a character action or while waiting for entry.
- [UO.OpenContainer](EN-API-UO-OpenContainer) — Requests to open a container.
- [UO.OpenDoor](EN-UO-Commands-18#entry-api-uo-opendoor) — Requests the door to be opened for the character.
- [UO.OpenIDE](EN-API-UO-OpenIDE) — Bridge.OpenIDE prepares the requested path, then Invoke calls BadNewbieScriptEditorGump.Open(_world,requested). The script from the file is not run by the OpenIDE command.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](EN-UO-Commands-19#entry-api-uo-paralyzed) — Checks the character's paralysis flag known to the client.
- [UO.PartyAcceptInvite](EN-UO-Commands-19#entry-api-uo-partyacceptinvite) — Accepts the saved invitation to the group.
- [UO.PartyCanLootMe](EN-UO-Commands-19#entry-api-uo-partycanlootme) — Changes whether party members are allowed to remove items from a corpse.
- [UO.PartyDeclineInvite](EN-UO-Commands-19#entry-api-uo-partydeclineinvite) — Declines a saved group invitation.
- [UO.PartyLeave](EN-UO-Commands-19#entry-api-uo-partyleave) — Requests the current character to leave the group.
- [UO.PartyMembersList](EN-UO-Commands-19#entry-api-uo-partymemberslist) — Bridge filters out non-empty Party.Members entries and stores them serial in list order.
- [UO.PartyPrivateMessageTo](EN-UO-Commands-19#entry-api-uo-partyprivatemessageto) — Sends a private message to a group member.
- [UO.PartySay](EN-UO-Commands-19#entry-api-uo-partysay) — Sends a message to the entire group.
- [UO.PauseResumeScript](EN-API-UO-PauseResumeScript) — Toggles manual pause of one active run. Use to temporarily stop mining or another procedure without losing its current progress.
- [UO.PauseScriptsOnDisconnect](EN-API-UO-PauseScriptsOnDisconnect) — Read without arguments; change with one argument — pause after connection loss.
- [UO.PetsCurrent](EN-UO-Commands-19#entry-api-uo-petscurrent) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.PetsMax](EN-UO-Commands-19#entry-api-uo-petsmax) — Helps decide in advance whether the character has enough space for the next tamed or summoned creature.
- [UO.PhysicalResist](EN-UO-Commands-19#entry-api-uo-physicalresist) — Reads the current character's resistance field: physical armor/resistance.
- [UO.Picking](EN-UO-Commands-19#entry-api-uo-picking) — Checks whether the client's cursor is occupied by a picked up item.
- [UO.PlayWav](EN-UO-Commands-19#entry-api-uo-playwav) — Plays a local audio file.
- [UO.Poison](EN-UO-Commands-19#entry-api-uo-poison) — Uses the Poisoning skill, if necessary, on a given target.
- [UO.Poisoned](EN-UO-Commands-19#entry-api-uo-poisoned) — Checks the character's poisoning.
- [UO.PoisonResist](EN-UO-Commands-19#entry-api-uo-poisonresist) — Reads the current character's resistance field: poison.
- [UO.PredictedDirection](EN-UO-Commands-19#entry-api-uo-predicteddirection) — Reads the predicted direction side after the character's already queued steps.
- [UO.PredictedX](EN-UO-Commands-19#entry-api-uo-predictedx) — Reads the predicted X coordinate after the character's already queued steps.
- [UO.PredictedY](EN-UO-Commands-19#entry-api-uo-predictedy) — Reads the predicted Y coordinate after the character's already queued steps.
- [UO.PredictedZ](EN-UO-Commands-19#entry-api-uo-predictedz) — Reads the predicted Z height after the character's already queued steps.
- [UO.Press](EN-UO-Commands-19#entry-api-uo-press) — Synthesizes one or more virtual-key presses.
- [UO.Print](EN-UO-Commands-19#entry-api-uo-print) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.PrivateGetTile](EN-UO-Commands-19#entry-api-uo-privategettile) — Searches for the first graphic in the given range in the local cell.
- [UO.ProfileName](EN-API-UO-ProfileName) — Reads the name of the current profile.
- [UO.ProfileShardName](EN-API-UO-ProfileShardName) — Reads the shard name.
- [UO.ProxyIP](EN-UO-Commands-19#entry-api-uo-proxyip) — Reads the current profile's proxy address to verify the selected route before connecting.
- [UO.ProxyPort](EN-UO-Commands-19#entry-api-uo-proxyport) — Reads the proxy port of the current profile to check the address/port pair.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](EN-UO-Commands-19#entry-api-uo-questrequest) — Requests the server task menu.

<a name="uo-letter-r"></a>

## R

- [UO.Race](EN-UO-Commands-19#entry-api-uo-race) — Reads the character's race from the client model.
- [UO.Random](EN-UO-Commands-19#entry-api-uo-random) — Returns a random integer. The new form UO.Random(min, max) selects the number FROM min TO max inclusive.
- [UO.RClick](EN-UO-Commands-19#entry-api-uo-rclick) — Synthesizes a single mouse click: right button.
- [UO.RDblClick](EN-UO-Commands-19#entry-api-uo-rdblclick) — Synthesizes a double mouse click: right button.
- [UO.ReadStaticsXY](EN-UO-Commands-19#entry-api-uo-readstaticsxy) — Reads flat static records of the current card in the cell.
- [UO.ReceiveObjectName](EN-UO-Commands-19#entry-api-uo-receiveobjectname) — Requests the name of an object with a single-click request.
- [UO.RemoveEarrings](EN-UO-Commands-20#entry-api-uo-removeearrings) — Requests removal of an item from the Ear layer.
- [UO.RemoveFigure](EN-UO-Commands-20#entry-api-uo-removefigure) — Deletes a local map figure by its ID.
- [UO.RemoveFromParty](EN-UO-Commands-20#entry-api-uo-removefromparty) — Requests the removal of a group member via serial.
- [UO.RemoveHat](EN-UO-Commands-20#entry-api-uo-removehat) — Requests removal of an item from the Hat layer.
- [UO.RemoveNeckless](EN-UO-Commands-20#entry-api-uo-removeneckless) — Requests an item to be removed from the Neck layer.
- [UO.RemoveRing](EN-UO-Commands-20#entry-api-uo-removering) — Requests removal of an item from the Ring layer.
- [UO.RemoveUserStatic](EN-UO-Commands-20#entry-api-uo-removeuserstatic) — Deletes the user static record at ID.
- [UO.Rename](EN-UO-Commands-20#entry-api-uo-rename) — Requests a character/pet name change.
- [UO.RenameMobile](EN-UO-Commands-20#entry-api-uo-renamemobile) — Requests a character/pet name change.
- [UO.ReqProfile](EN-UO-Commands-20#entry-api-uo-reqprofile) — Prints the character's known profile text.
- [UO.RequestContextMenu](EN-UO-Commands-20#entry-api-uo-requestcontextmenu) — Requests the object's context menu.
- [UO.RequestStats](EN-UO-Commands-20#entry-api-uo-requeststats) — Requests the character's status via serial.
- [UO.ReqVirtuesGump](EN-UO-Commands-20#entry-api-uo-reqvirtuesgump) — Requests a character's virtues window.
- [UO.Resend](EN-API-UO-Resend) — Sends a request to resync the world.
- [UO.ResetProfile](EN-UO-Commands-20#entry-api-uo-resetprofile) — Resets the active profile to default values.
- [UO.ResistCold](EN-UO-Commands-20#entry-api-uo-resistcold) — Reads the current character's resistance field: cold.
- [UO.ResistEnergy](EN-UO-Commands-20#entry-api-uo-resistenergy) — Reads the current character's resistance field: energy.
- [UO.ResistFire](EN-UO-Commands-20#entry-api-uo-resistfire) — Reads the current character's resistance field: fire.
- [UO.ResistPhysical](EN-UO-Commands-20#entry-api-uo-resistphysical) — Reads the current character's resistance field: physical armor/resistance.
- [UO.ResistPoison](EN-UO-Commands-20#entry-api-uo-resistpoison) — Reads the current character's resistance field: poison.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](EN-UO-Commands-20#entry-api-uo-salute) — Requests a greeting animation.
- [UO.SaveConfig](EN-UO-Commands-20#entry-api-uo-saveconfig) — Saves the current ClassicUO profile.
- [UO.SaveHotkeys](EN-UO-Commands-20#entry-api-uo-savehotkeys) — Saves macros and hotkeys.
- [UO.Say](EN-UO-Commands-20#entry-api-uo-say) — Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.
- [UO.SayU](EN-UO-Commands-20#entry-api-uo-sayu) — Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.
- [UO.ScanInt](EN-UO-Commands-20#entry-api-uo-scanint) — Finds the first signed double/hex number in the string, starting at position.
- [UO.SelectGump](EN-UO-Commands-20#entry-api-uo-selectgump) — Selects an existing server gump for subsequent calls.
- [UO.SelectIgnoreList](EN-UO-Commands-20#entry-api-uo-selectignorelist) — Toggles the active named search filter. It is useful to change the set of exceptions between mining, sorting and targeting without deleting the saved rules.
- [UO.Self](EN-UO-Commands-20#entry-api-uo-self) — Returns ID of the current character.
- [UO.Sell](EN-UO-Commands-20#entry-api-uo-sell) — Creates, updates or removes a rule in this execution’s default list. A new rule is enabled, but a disabled list is not automatically enabled. Graphical profile settings do not change.
- [UO.SendGumpSelect](EN-UO-Commands-20#entry-api-uo-sendgumpselect) — Sends the ButtonID for the selected server gump.
- [UO.SendShopReply](EN-UO-Commands-20#entry-api-uo-sendshopreply) — Sends the product selection to the last active offer of the NPC-seller. The direction of the transaction is determined by the offer: buying from NPC or selling to him.
- [UO.ServerPrint](EN-UO-Commands-20#entry-api-uo-serverprint) — Shows a local message about script progress or stopping condition. You see it, not other players.
- [UO.Set](EN-UO-Commands-20#entry-api-uo-set) — Changes one of three legacy settings.
- [UO.SetARExtParams](EN-UO-Commands-21#entry-api-uo-setarextparams) — Specifies a server from the list of shards and a character for subsequent login. Useful when the script needs to be reconnected by a certain character of the same account.
- [UO.SetArm](EN-UO-Commands-21#entry-api-uo-setarm) — Remembers the current weapon and shield in a named set.
- [UO.SetARStatus](EN-UO-Commands-21#entry-api-uo-setarstatus) — Enables or disables automatic reconnection.
- [UO.SetAutoBuyDelay](EN-UO-Commands-21#entry-api-uo-setautobuydelay) — automatic-buy delay.
- [UO.SetAutoSellDelay](EN-UO-Commands-21#entry-api-uo-setautoselldelay) — automatic-sell delay.
- [UO.SetBadLocation](EN-UO-Commands-21#entry-api-uo-setbadlocation) — Adds X/Y to the list of prohibited cells for the following routes MoveXY, MoveXYZ and requests GetPathArray/GetPathArray3D.
- [UO.SetBadObject](EN-UO-Commands-21#entry-api-uo-setbadobject) — Excludes from the following routes and queries the paths of cells around loaded world objects selected by graphic and hue.
- [UO.SetCatchBag](EN-UO-Commands-21#entry-api-uo-setcatchbag) — Selects the container that receives items moved by `Grab`.
- [UO.SetClassMask](EN-UO-Commands-21#entry-api-uo-setclassmask) — Creates or replaces a custom equipment class for classMask into UO.AttackNearest. You choose the name and graphic/type of things; built-in job titles are not required.
- [UO.SetContextMenuHook](EN-UO-Commands-21#entry-api-uo-setcontextmenuhook) — Registers a one-time selection of a context menu item.
- [UO.SetDefault](EN-UO-Commands-21#entry-api-uo-setdefault) — Saves the named alias serial in the runtime state.
- [UO.SetDress](EN-UO-Commands-21#entry-api-uo-setdress) — Remembers currently worn clothing and armor for subsequent restoration.
- [UO.SetDressSpeed](EN-UO-Commands-21#entry-api-uo-setdressspeed) — Sets a pause between requests to change clothes.
- [UO.SetEasyUO](EN-UO-Commands-21#entry-api-uo-seteasyuo) — Writes a string value to the Windows registry EasyUO.
- [UO.SetEvent](EN-UO-Commands-21#entry-api-uo-setevent) — Enables or disables monitoring of changes in the character's state and allows you to select a one-time or repeating reaction.
- [UO.SetEventProc](EN-UO-Commands-21#entry-api-uo-seteventproc) — Designates a procedure that the client will run when an observed state changes: for example, when health is lost, mana changes, or a new mobile appears.
- [UO.SetGlobal](EN-API-UO-SetGlobal) — Stores a text value by key for scripts and profiles to share.
- [UO.SetGlobalShared](EN-API-UO-SetGlobalShared) — Stores a text value by key for scripts and profiles to share.
- [UO.SetGump](EN-UO-Commands-21#entry-api-uo-setgump) — Changes the field of an existing server gump.
- [UO.SetJournalLine](EN-UO-Commands-21#entry-api-uo-setjournalline) — Changes the text of a line; a separate one-argument form specifies the lower bound of the search.
- [UO.SetMulPath](EN-UO-Commands-21#entry-api-uo-setmulpath) — Saves the path string mulPath at runtime.
- [UO.SetPauseScriptOnDisconnectStatus](EN-UO-Commands-21#entry-api-uo-setpausescriptondisconnectstatus) — Changes the current C# execution owner's disconnect-pause policy.
- [UO.SetRec](EN-UO-Commands-21#entry-api-uo-setrec) — Prepares the recording of the next legacy command UO.
- [UO.SetReceivingContainer](EN-UO-Commands-21#entry-api-uo-setreceivingcontainer) — Sets the receiving container for the future Grab.
- [UO.SetRunMountTimer](EN-UO-Commands-21#entry-api-uo-setrunmounttimer) — Sets the step interval for running on horseback. Use to intentionally slow down or return to standard speed. You cannot speed up movement beyond the standard tempo with this command.
- [UO.SetRunUnmountTimer](EN-UO-Commands-21#entry-api-uo-setrununmounttimer) — Sets the walking stride interval. Use to intentionally slow down or return to standard speed. You cannot speed up movement beyond the standard tempo with this command.
- [UO.SetScriptName](EN-UO-Commands-21#entry-api-uo-setscriptname) — Changes the display name of one active run. Helps distinguish between running tasks in the list and through GetScriptName.
- [UO.SetSeason](EN-UO-Commands-21#entry-api-uo-setseason) — Locally changes the displayed season.
- [UO.SetShowZ](EN-UO-Commands-21#entry-api-uo-setshowz) — Changes the local flag showZ runtime.
- [UO.SetSilentMode](EN-UO-Commands-21#entry-api-uo-setsilentmode) — Changes the local flag SilentMode runtime.
- [UO.SetSkillLockState](EN-UO-Commands-22#entry-api-uo-setskilllockstate) — Requests a change to skill mode.
- [UO.SetStatLockState](EN-UO-Commands-22#entry-api-uo-setstatlockstate) — Requests a change to the characteristic mode.
- [UO.SetStatState](EN-UO-Commands-22#entry-api-uo-setstatstate) — Requests a change to the characteristic mode.
- [UO.SetWalkMountTimer](EN-UO-Commands-22#entry-api-uo-setwalkmounttimer) — Sets the step interval for walking on horseback. Use to intentionally slow down or return to standard speed. You cannot speed up movement beyond the standard tempo with this command.
- [UO.SetWalkUnmountTimer](EN-UO-Commands-22#entry-api-uo-setwalkunmounttimer) — Sets the walking step interval. Use to intentionally slow down or return to standard speed. You cannot speed up movement beyond the standard tempo with this command.
- [UO.SetWarMode](EN-UO-Commands-22#entry-api-uo-setwarmode) — Requests the character's combat or peaceful mode.
- [UO.Sex](EN-UO-Commands-22#entry-api-uo-sex) — Reads the gender and race code from the client model.
- [UO.ShardName](EN-API-UO-ShardName) — Reads the shard name.
- [UO.ShardPath](EN-API-UO-ShardPath) — Reads the path of the current profile.
- [UO.Shop](EN-UO-Commands-22#entry-api-uo-shop) — Prints a local list of trade lines.
- [UO.ShowJournal](EN-UO-Commands-22#entry-api-uo-showjournal) — Opens a local client log window.
- [UO.ShutdownWindows](EN-UO-Commands-22#entry-api-uo-shutdownwindows) — Always rejects an attempt to shutdown Windows from a script.
- [UO.SingleProcedureExecution](EN-API-UO-SingleProcedureExecution) — Read without arguments; change with one argument — single-procedure admission.
- [UO.SingleProcedurePerFile](EN-API-UO-SingleProcedurePerFile) — Read without arguments; change with one argument — serial procedures from one file.
- [UO.SkillLockState](EN-UO-Commands-22#entry-api-uo-skilllockstate) — Requests a change to skill mode.
- [UO.SkillVal](EN-UO-Commands-22#entry-api-uo-skillval) — Reads the legacy value of a skill or its mode/growth.
- [UO.Snap](EN-UO-Commands-22#entry-api-uo-snap) — Saves a snapshot of the client's graphics window.
- [UO.Snoop](EN-UO-Commands-22#entry-api-uo-snoop) — Uses a container/object, typically requesting that it be opened.
- [UO.Sound](EN-UO-Commands-22#entry-api-uo-sound) — Plays sound on ID from client resources.
- [UO.Specmove](EN-UO-Commands-22#entry-api-uo-specmove) — Sends one step request directly to the bridge.
- [UO.Stam](EN-UO-Commands-22#entry-api-uo-stam) — Reads the current stamina from the local model.
- [UO.Stamina](EN-UO-Commands-22#entry-api-uo-stamina) — Reads the current stamina from the local model.
- [UO.StartScript](EN-UO-Commands-22#entry-api-uo-startscript) — Starts a C# script by path and returns the number of active runs or an error code.
- [UO.StealthCnt](EN-UO-Commands-22#entry-api-uo-stealthcnt) — Reads the character's local stealth offset counter.
- [UO.Step](EN-UO-Commands-22#entry-api-uo-step) — Requests a single step/rotation and, if a step was sent, waits for server confirmation.
- [UO.StepQ](EN-UO-Commands-22#entry-api-uo-stepq) — Requests one step through the queue; the additional form may wait for the queue to become free and to be confirmed.
- [UO.StopAllScripts](EN-UO-Commands-22#entry-api-uo-stopallscripts) — Works only with runs of the current session. An open tab without execution is not an active launch. Stopping does not delete the original file or disconnect the connection to the server.
- [UO.StopBoat](EN-UO-Commands-22#entry-api-uo-stopboat) — Requests the boat to stop moving.
- [UO.StopScript](EN-UO-Commands-22#entry-api-uo-stopscript) — Requests the cancellation of one active launch, including one that is paused. Use when this run needs to be completed rather than continued later.
- [UO.Str](EN-API-UO-Str) — Reads the character's current Strength.
- [UO.Strength](EN-UO-Commands-22#entry-api-uo-strength) — Reads the current power (Strength, Str) of the character.
- [UO.SubExists](EN-UO-Commands-22#entry-api-uo-subexists) — Checks whether the C# delegate with the specified name is registered with the current execution.

<a name="uo-letter-t"></a>

## T

- [UO.Target](EN-UO-Commands-22#entry-api-uo-target) — Cancels/sets the expected target or sends an explicit target packet.
- [UO.TargetByResource](EN-UO-Commands-22#entry-api-uo-targetbyresource) — Searches for an item by graphic, prepares a given target and uses the found item.
- [UO.TargetID](EN-UO-Commands-22#entry-api-uo-targetid) — Reads the ID of the current target cursor.
- [UO.Targeting](EN-UO-Commands-23#entry-api-uo-targeting) — Checks for an active target selection cursor in the client.
- [UO.TargetPresent](EN-API-UO-TargetPresent) — Checks for an active target selection cursor in the client.
- [UO.TargetToObject](EN-API-UO-TargetToObject) — Immediately responds to an already active server target serial object.
- [UO.TargetToTile](EN-API-UO-TargetToTile) — Immediately responds to an already active server target with tile coordinates.
- [UO.TargetToXYZ](EN-UO-Commands-23#entry-api-uo-targettoxyz) — Immediately responds to an already active server target with tile coordinates.
- [UO.Terminate](EN-UO-Commands-23#entry-api-uo-terminate) — Requests cancellation of a named run, the latest run, or all runs.
- [UO.TerminateAll](EN-UO-Commands-23#entry-api-uo-terminateall) — Requests cancellation of all current runs in the session.
- [UO.TextClear](EN-UO-Commands-23#entry-api-uo-textclear) — Clears the local text window's buffer.
- [UO.TextClose](EN-UO-Commands-23#entry-api-uo-textclose) — Closes the local text window, saving the buffer.
- [UO.TextOpen](EN-UO-Commands-23#entry-api-uo-textopen) — Opens a local text window.
- [UO.TextPrint](EN-UO-Commands-23#entry-api-uo-textprint) — Adds a line to a local text window and opens it.
- [UO.TicksAnim](EN-API-UO-TicksAnim) — Reads the saved mark TicksAnim.
- [UO.TicksDead](EN-UO-Commands-23#entry-api-uo-ticksdead) — Reads or marks a noticed death for the first time.
- [UO.TicksSkill](EN-API-UO-TicksSkill) — Reads the saved mark TicksSkill.
- [UO.TicksSpell](EN-API-UO-TicksSpell) — Reads the saved mark TicksSpell.
- [UO.TicksTarget](EN-UO-Commands-23#entry-api-uo-tickstarget) — Reads the target's last provisioning timestamp via WaitTargetObject/WaitTargetTile and their calling shells.
- [UO.TicksUse](EN-API-UO-TicksUse) — Reads the saved mark TicksUse.
- [UO.Time](EN-UO-Commands-23#entry-api-uo-time) — Reads the computer's local time of day using the number HHMMSS. Convenient for selecting the allowed operating time, not for measuring duration.
- [UO.Timer](EN-UO-Commands-23#entry-api-uo-timer) — Reads the running time of the current runtime in tenths of a second. Suitable for your own delays and action marks.
- [UO.ToggleFly](EN-UO-Commands-23#entry-api-uo-togglefly) — Requests switching the flight of your own Gargoyle: from ground to flight, from flight to ground.
- [UO.Track](EN-UO-Commands-23#entry-api-uo-track) — Creates or removes a local arrow to coordinates. Helps mark the place of return. Does not trigger the Tracking skill, does not search for creatures, and does not move the character.
- [UO.TradeCheck](EN-UO-Commands-23#entry-api-uo-tradecheck) — Reads consent flags; the three-parameter form also modifies its own checkbox.
- [UO.TradeContainer](EN-UO-Commands-23#entry-api-uo-tradecontainer) — Returns serial of its exchange container as a hex string.
- [UO.TradeCount](EN-UO-Commands-23#entry-api-uo-tradecount) — Returns the number of open exchange windows.
- [UO.TradeName](EN-UO-Commands-23#entry-api-uo-tradename) — Returns the partner's name from the exchange window by index from zero.
- [UO.TradeOpponent](EN-UO-Commands-23#entry-api-uo-tradeopponent) — Returns serial of the partner container as a hex string; this is not a ID character.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](EN-UO-Commands-23#entry-api-uo-undress) — Removes clothing and armor from layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hands, hair, beard, backpack, mount and bank are not affected.
- [UO.Unequip](EN-UO-Commands-23#entry-api-uo-unequip) — Removes his item from the specified layer into his own backpack.
- [UO.UnequipItems](EN-UO-Commands-23#entry-api-uo-unequipitems) — Takes the listed personal items into the backpack. ID of someone else's item does not remove your item from the same layer.
- [UO.UnsetArm](EN-UO-Commands-23#entry-api-uo-unsetarm) — Removes an entry for a named weapon set without disarming the character.
- [UO.UnsetCatchBag](EN-UO-Commands-23#entry-api-uo-unsetcatchbag) — Clears the receiving container for Grab.
- [UO.UnsetDress](EN-UO-Commands-23#entry-api-uo-unsetdress) — Deletes an entry for a named set of clothes without removing the items.
- [UO.UnsetReceivingContainer](EN-UO-Commands-23#entry-api-uo-unsetreceivingcontainer) — Clears the saved reception container.
- [UO.UOAMessage](EN-UO-Commands-23#entry-api-uo-uoamessage) — Prints a local message in ClassicUO with hue set to UO.FontColor. Suitable for script notifications about inventory, route status or stage completion.
- [UO.UOSay](EN-UO-Commands-23#entry-api-uo-uosay) — Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.
- [UO.UOSayColor](EN-UO-Commands-23#entry-api-uo-uosaycolor) — Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.
- [UO.UpdateFigure](EN-UO-Commands-23#entry-api-uo-updatefigure) — Replaces the description of an existing local map figure.
- [UO.UpdateObject](EN-UO-Commands-23#entry-api-uo-updateobject) — Requests an update to an already loaded object.
- [UO.UseAbility](EN-UO-Commands-23#entry-api-uo-useability) — Requests the ability available to the current weapon.
- [UO.UseFromGround](EN-UO-Commands-24#entry-api-uo-usefromground) — Searches for an object of the given graphic on the ground/in the world and immediately calls its application.
- [UO.UseItemOnMobile](EN-UO-Commands-24#entry-api-uo-useitemonmobile) — Prepares the character's target and uses the item.
- [UO.UseObject](EN-UO-Commands-24#entry-api-uo-useobject) — Requests the use of an object by serial. Bridge calls GameActions.DoubleClick; The item is not searched by type.
- [UO.UseOtherPaperdollScroll](EN-UO-Commands-24#entry-api-uo-useotherpaperdollscroll) — Uses the specified serial via bridge.UseObject, usually opening the character's paperdoll.
- [UO.UsePrimaryAbility](EN-UO-Commands-24#entry-api-uo-useprimaryability) — Summons the weapon's primary ability.
- [UO.UseProxy](EN-UO-Commands-24#entry-api-uo-useproxy) — Checks whether this session is configured to connect through a proxy.
- [UO.UseRec](EN-UO-Commands-24#entry-api-uo-userec) — Repeats the saved legacy command UO.
- [UO.UserObject](EN-UO-Commands-24#entry-api-uo-userobject) — Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.
- [UO.UserStaticExists](EN-UO-Commands-24#entry-api-uo-userstaticexists) — Checks for the presence of ID in user static records.
- [UO.UseSecondaryAbility](EN-UO-Commands-24#entry-api-uo-usesecondaryability) — Summons an additional weapon ability.
- [UO.UseSelfPaperdollScroll](EN-UO-Commands-24#entry-api-uo-useselfpaperdollscroll) — Uses the current character, usually opening a paperdoll.
- [UO.UseSkill](EN-UO-Commands-24#entry-api-uo-useskill) — Asks the server to use the skill by name.
- [UO.UseType](EN-UO-Commands-24#entry-api-uo-usetype) — Finds one item of the desired graphic/type and applies it.
- [UO.UseVirtue](EN-UO-Commands-24#entry-api-uo-usevirtue) — Requests the application of virtue.
- [UO.UseWorldObject](EN-UO-Commands-24#entry-api-uo-useworldobject) — Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](EN-UO-Commands-24#entry-api-uo-vendormenu) — Uses a seller or registers a permanent menu hook.
- [UO.Version](EN-UO-Commands-24#entry-api-uo-version) — Prints the name and runtime version of the product.
- [UO.ViewRange](EN-UO-Commands-24#entry-api-uo-viewrange) — Read without arguments; change with one argument — requested visibility range.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](EN-API-UO-Wait) — Pauses the current script for the specified number of milliseconds. Useful between repeated status checks to prevent the script from running in a continuous loop.
- [UO.WaitForClientTargetResponse](EN-UO-Commands-24#entry-api-uo-waitforclienttargetresponse) — Waits for local selection ClientRequestObjectTarget/ClientRequestTileTarget to complete.
- [UO.WaitForTarget](EN-API-UO-WaitForTarget) — Waits for the active target cursor to appear within the timeout.
- [UO.WaitGump](EN-API-UO-WaitGump) — Registers a sequence of one-time responses to buttons. The script continues running immediately; the absence of a window does not cause a 30-second delay.
- [UO.WaitGumpCheck](EN-UO-Commands-24#entry-api-uo-waitgumpcheck) — Changes up to three checkbox fields of the current gump.
- [UO.WaitGumpEntry](EN-UO-Commands-24#entry-api-uo-waitgumpentry) — Changes up to three textentry fields of the current gump.
- [UO.Waiting](EN-UO-Commands-25#entry-api-uo-waiting) — Checks whether prepared responses remain in the target queue.
- [UO.WaitingForJournalText](EN-API-UO-WaitingForJournalText) — Expects text with additional comparison modes and optional skill/item launch.
- [UO.WaitingForMenu](EN-API-UO-WaitingForMenu) — The required number of server menu appearances is limited.
- [UO.WaitingMenu](EN-UO-Commands-25#entry-api-uo-waitingmenu) — Reads _world.ServerMenus.Snapshot().Length != 0.
- [UO.WaitJournalLine](EN-UO-Commands-24#entry-api-uo-waitjournalline) — Waits for a suitable message in the local log.
- [UO.WaitJournalLineSystem](EN-UO-Commands-24#entry-api-uo-waitjournallinesystem) — Waits for a suitable message with the name of the author System.
- [UO.WaitMenu](EN-UO-Commands-24#entry-api-uo-waitmenu) — Each title/item pair adds one single-use rule; the 2/4/6-argument forms create 1/2/3 rules respectively.
- [UO.WaitTarget](EN-UO-Commands-24#entry-api-uo-waittarget) — Places serial in the queue of the next target request, or selects a target using filters.
- [UO.WaitTargetGround](EN-UO-Commands-24#entry-api-uo-waittargetground) — Searches for an item by graphic/hue and puts it in the queue for the next target.
- [UO.WaitTargetLast](EN-UO-Commands-24#entry-api-uo-waittargetlast) — Prepares a response to the next server target via the alias lasttarget.
- [UO.WaitTargetObject](EN-UO-Commands-24#entry-api-uo-waittargetobject) — Prepares one or two sequential serial responses to server sights.
- [UO.WaitTargetObjectType](EN-UO-Commands-25#entry-api-uo-waittargetobjecttype) — Prepares two sequential targets: a given object and a found object on the ground.
- [UO.WaitTargetSelf](EN-UO-Commands-25#entry-api-uo-waittargetself) — Prepares a response to the next server target via the alias self.
- [UO.WaitTargetTile](EN-UO-Commands-25#entry-api-uo-waittargettile) — Prepares a coordinate target with optional tile graphics.
- [UO.WaitTargetType](EN-UO-Commands-25#entry-api-uo-waittargettype) — Searches for an item by graphic/hue and puts it in the queue for the next target.
- [UO.WaitTargetXYZ](EN-UO-Commands-25#entry-api-uo-waittargetxyz) — Prepares a coordinate target with graphic=0 for the next server sight.
- [UO.WaitTextEntry](EN-UO-Commands-25#entry-api-uo-waittextentry) — Tries to write text to the textentry of the current gump.
- [UO.WarMode](EN-UO-Commands-25#entry-api-uo-warmode) — Reads or queries the character's combat mode.
- [UO.WarTargetID](EN-API-UO-WarTargetID) — Reads the serial of the last attack target.
- [UO.WearItem](EN-UO-Commands-25#entry-api-uo-wearitem) — Equips the selected item to your character's number layer.
- [UO.Weight](EN-UO-Commands-25#entry-api-uo-weight) — Reads your character's status counter: current weight in stones.
- [UO.WorldNum](EN-UO-Commands-25#entry-api-uo-worldnum) — Reads the current card number from the client model.

<a name="uo-letter-x"></a>

## X

- [UO.X](EN-UO-Commands-25#entry-api-uo-x) — Reads the X coordinate from the client model.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](EN-UO-Commands-25#entry-api-uo-y) — Reads the Y coordinate from the client model.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](EN-UO-Commands-25#entry-api-uo-z) — Reads the Z height from the client model.

<!-- GAMEPLAY-API -->

## Execution state and gameplay settings

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)
