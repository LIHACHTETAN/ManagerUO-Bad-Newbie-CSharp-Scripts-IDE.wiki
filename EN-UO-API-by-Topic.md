[Українська](UO-API-by-Topic) · [Русский](RU-UO-API-by-Topic) · [English](EN-UO-API-by-Topic) · [Deutsch](DE-UO-API-by-Topic) · [Français](FR-UO-API-by-Topic) · [Italiano](IT-UO-API-by-Topic) · [Español](ES-UO-API-by-Topic) · [繁體中文](ZH-TW-UO-API-by-Topic) · [日本語](JA-UO-API-by-Topic) · [한국어](KO-UO-API-by-Topic)

# UO API by Topic

[UO.GetGlobalShared](EN-API-UO-GetGlobalShared) · [UO.SetGlobalShared](EN-API-UO-SetGlobalShared)

[UO.LimitMove](EN-API-UO-LimitMove) — Movement distance limit.


[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Select an object or action. Each link to a team reveals its only full card. Built-in functions without `UO.` are found in the [C#](EN-CSharp-Language-Manual) section.

| Section | Destination |
| --- | --- |
| [Character](EN-UO-Topic-character) | The state of your character, characteristics, resistances and equipment. For a specific entity, use the serial overload if it is in the command card. |
| [Characters and creatures](EN-UO-Topic-mobiles) | Characters, NPC, monsters and pets already known to the client. Serial defines a specific creature, body/type – its graphics; these are different meanings. |
| [Items](EN-UO-Topic-items) | Properties, use and transfer of objects. Serial selects a specific item; type/graphic selects the view. The transfer of stack units and the number of items transferred have different parameters. |
| [Containers](EN-UO-Topic-containers) | Read content, open and select destination container. A closed or not yet loaded container does not provide the client with a complete list of items. |
| [Search](EN-UO-Topic-search) | Selecting a search area and filters, processing the result, list of items found and exceptions. Check the “not found” value using the command card: serial, quantity and list - different results. |
| [Targeting](EN-UO-Topic-targeting) | Manual response with target cursor and preset response WaitTarget. Setting an expected goal and performing an action are separate operations. |
| [Movement](EN-UO-Topic-movement) | Character movement, path building, doors, obstacles and step delays. Commands for moving things are located in Items → Moving Items. |
| [World & Geometry](EN-UO-Topic-world-geometry) | Coordinates, distances, line of sight, cross-country ability and map data. Getting a route is described separately in Movement. |
| [Multis & Houses](EN-UO-Topic-multis-houses) | Composite objects of the world: houses and other multi, their parts and position on the map. |
| [Combat](EN-UO-Topic-combat) | Attack, combat mode, weapon abilities and bandage healing. The client's request and the action taken by the server are different. |
| [Magic](EN-UO-Topic-magic) | Spells, abilities and movement with magic. For targeted action, set the target in advance and check the application conditions. |
| [Skills](EN-UO-Topic-skills) | Applying skills, reading values ​​and managing skill locks. The name of the skill and the availability of the action depend on the data supported by the client/server. |
| [Buffs & Effects](EN-UO-Topic-buffs-effects) | Effects and status check panel. A negative status check does not mean that all possible effects are absent. |
| [Journal](EN-UO-Topic-journal) | Search and wait for messages, line indexes, time, color and serial of the author. Separate old log lines from the message you expect after the action. |
| [Speech & Chat](EN-UO-Topic-speech-chat) | Character speech, emotions, chat channels and filters. Local message printing in the client is located in Client UI. |
| [Gump windows](EN-UO-Topic-gumps) | Reading server windows and sending responses: buttons, checkboxes, radio buttons and fields. ID window, serial owner and open window index are not interchangeable. |
| [Menus & Context Menus](EN-UO-Topic-menus-context-menus) | Old menus, context menus and text input. These are separate mechanisms; take the item number from the answer of the desired menu. |
| [Shops & Vendors](EN-UO-Topic-shops-vendors) | Buying, selling, store listings, delays and personal merchant prices. AllPrice and MassPriceMove use the item type where specified in their parameters. |
| [Trade](EN-UO-Topic-trade) | Window for secure exchange between players: participant, container, status, confirmation and cancellation. |
| [Party](EN-UO-Topic-party) | Group invitations, members, exit and messages. These transactions differ from general speech and commercial exchange. |
| [Books](EN-UO-Topic-books) | Reading and editing game books: title, pages and text. See the card for valid page numbers and recording effect. |
| [Quests & Virtues](EN-UO-Topic-quests-virtues) | General client requests for quests and virtues. Age of Power server missions are described in a separate section of the Wiki. |
| [Boats](EN-UO-Topic-boats) | Controlling the movement and stopping of the boat; Team availability is determined by the current boat and server. |
| [Client UI](EN-UO-Topic-client-ui) | Display messages, service windows, display objects and open IDE. These steps do not replace sending speech to the server. |
| [Mouse & Keyboard](EN-UO-Topic-mouse-keyboard) | Mouse and keyboard input. Screen coordinates, world cells, and coordinates inside a gump have different meanings. |
| [Sound & Visual Environment](EN-UO-Topic-sound-visual-environment) | Sounds, lighting, season and client weather effects. |
| [Client & Connection](EN-UO-Topic-client-connection) | Connection, world entry status, latency, server address and character list. |
| [Proxy](EN-UO-Topic-proxy) | Compatible names API for proxies. The mere presence of a name in the registry does not prove support for the transport: the actual restrictions are indicated in each card. |
| [Profiles & Configuration](EN-UO-Topic-profiles-configuration) | Profiles, saving settings, global values ​​and hotkeys. The global runtime value and the local procedure variable have different lifetimes. |
| [Scripts & Runtime](EN-UO-Topic-scripts-runtime) | Start, pause, stop scripts and procedures, instance information, events and wait. Terminate and StopScript operate at different execution levels. |
| [Record/Playback](EN-UO-Topic-record-playback) | Record and repeat supported actions. The composition of the recording and playback restrictions are determined by the implementation of the commands. |
| [HTTP](EN-UO-Topic-http) | HTTP-queries and reading the response. The status code, header, and response body are separate data. [UO.Messenger](EN-UO-Topic-http#uo-messenger) - text messages on Telegram, Discord and Viber. |
| [Files/JSON/Data](EN-UO-Topic-files-json-data) | Files, JSON, C# arrays and collections, and compatible UO helpers. Built-in functions C# are written without UO. |
| [Conversion & Compatibility](EN-UO-Topic-conversion-compatibility) | Converts numbers, serial and old script formats. A compatible name may have restrictions or an explicitly prohibited operation - this is indicated on the card. |
| [Localization](EN-UO-Topic-localization) | Retrieving localized cliloc text and encoding information. The command names API are not translated when changing the language. |
| [Diagnostics & Introspection](EN-UO-Topic-diagnostics-introspection) | Inspection of objects, tiles and gumps, checking names, parameters and signatures API. The presence of a signature does not confirm the possibility of a game action in the current state. |


## Other registered teams

- UO.Equipt
- UO.IsNPC


[Info / Hide / Mount / Global](EN-Information-and-Shared-Globals)
<!-- EXECUTION-OWNERSHIP -->

## Execution state and gameplay settings

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

The graphical C# IDE checkbox controls the editor, not engine execution. Explicit session-module permission in Manager is a separate control.

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)
