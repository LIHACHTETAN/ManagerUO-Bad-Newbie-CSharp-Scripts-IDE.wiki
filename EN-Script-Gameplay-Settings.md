[Українська](Script-Gameplay-Settings) · [English](EN-Script-Gameplay-Settings) · [Русский](RU-Script-Gameplay-Settings) · [Deutsch](DE-Script-Gameplay-Settings) · [Français](FR-Script-Gameplay-Settings) · [Italiano](IT-Script-Gameplay-Settings) · [Español](ES-Script-Gameplay-Settings) · [繁體中文](ZH-TW-Script-Gameplay-Settings) · [日本語](JA-Script-Gameplay-Settings) · [한국어](KO-Script-Gameplay-Settings)

# Execution state and gameplay settings

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. The defaults rule applies to an ordinary new launch; nested UO.Exec("exec Name") copies the calling script’s current settings, and an explicitly supplied launch context keeps its captured snapshot.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

This is a shared host setting for the current character/session. It is an explicit exception to execution-local settings; the script setter and chat command update the same validated host configuration.

The policy belongs to the game session and concrete server windows, not the graphical Profile. It survives script completion and UI detachment; the matching command, window closure or world reset removes it.

The graphical C# IDE checkbox controls the editor, not engine execution. Explicit session-module permission in Manager is a separate control.

## Default

New configurations use visibility 18 for GUI and scripts, graphical perimeter 14, IgnoreStamina=true in their separate configurations, IgnoreDistance=false and pause-on-disconnect=false. Explicit saved values remain intact. Explicit command parameters, including moveThroughNPC, retain their own meaning and are not replaced by a GUI setting.

## Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

## Parameters

C# uses a typed array: the getter returns a separate copy and the setter replaces the entire array. Editing a returned object alone does not change automation. Chat passes JSON with snake_case field names.

Rules from every enabled list (`Enabled=true`) are processed, independently of which list the GUI editor displays. The `default` list is preserved; orphaned list references are recovered as disabled lists.

| UO | Purpose | Default |
| --- | --- | --- |
| [UO.AutoloadFile](EN-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) | startup-file selection | `"autoload.csx"` |
| [UO.AutoBuyDelay](EN-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) | automatic-buy delay | `3` |
| [UO.AutoBuyEnabled](EN-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) | automatic buying | `false` |
| [UO.AutoBuyLists](EN-UO-Topic-gameplay-settings-Part-2#uoautobuylists) | buy-rule lists | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.AutoBuyRules](EN-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) | buy rules | `[]` |
| [UO.AutoCloseDoorDelayMs](EN-UO-Topic-gameplay-settings#uoautoclosedoordelayms) | door-close delay | `0` |
| [UO.AutoCloseDoors](EN-UO-Topic-gameplay-settings#uoautoclosedoors) | closing doors behind the player | `false` |
| [UO.AutoLootBagSerial](EN-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) | loot destination bag | `0` |
| [UO.AutoLootDelay](EN-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) | loot delay | `600` |
| [UO.AutoLootEnabled](EN-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) | automatic looting | `false` |
| [UO.AutoLootFromGround](EN-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) | looting from the ground | `false` |
| [UO.AutoLootLists](EN-UO-Topic-gameplay-settings-Part-2#uoautolootlists) | loot-rule lists | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.AutoLootRange](EN-UO-Topic-gameplay-settings-Part-2#uoautolootrange) | loot radius | `2` |
| [UO.AutoLootRules](EN-UO-Topic-gameplay-settings-Part-2#uoautolootrules) | loot rules | `[]` |
| [UO.AutoNavigateAroundObstacles](EN-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) | obstacle avoidance for Step commands | `false` |
| [UO.AutoSellDelay](EN-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) | automatic-sell delay | `3` |
| [UO.AutoSellEnabled](EN-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) | automatic selling | `false` |
| [UO.AutoSellLists](EN-UO-Topic-gameplay-settings-Part-2#uoautoselllists) | sell-rule lists | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.AutoSellRules](EN-UO-Topic-gameplay-settings-Part-2#uoautosellrules) | sell rules | `[]` |
| [UO.ObstacleLookAhead](EN-UO-Topic-gameplay-settings#uoobstaclelookahead) | route look-ahead | `3` |
| [UO.ObstacleScanDistance](EN-UO-Topic-gameplay-settings#uoobstaclescandistance) | lateral detour budget | `2` |
| [UO.ViewRange](EN-UO-Topic-gameplay-settings#uoviewrange) | requested visibility range | `18` |
| [UO.IgnoreDistanceCheck](EN-UO-Topic-gameplay-settings#uoignoredistancecheck) | skipping the local distance check | `false` |
| [UO.IgnoreStaminaCheck](EN-UO-Topic-gameplay-settings#uoignorestaminacheck) | skipping the local stamina threshold | `true` |
| [UO.KeepGumpOpen](EN-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) | keeping a game window open | `null` |
| [UO.YokoAutoloadFile](EN-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) | startup-file selection | `"autoload.csx"` |
| [UO.YokoCommandPrefix](EN-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) | chat-command prefix | `","` |
| [UO.YokoPauseScriptsOnDisconnect](EN-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) | pause after connection loss | `false` |
| [UO.YokoSingleProcedureExecution](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) | single-procedure admission | `false` |
| [UO.YokoSingleProcedurePerFile](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) | serial procedures from one file | `false` |

## Actual behavior

The client sends a `0xC8` range request: the maximum of GUI range, active script ranges and explicitly configured chat range. Finishing an owner releases its request. The server ACK caps retained objects without rewriting GUI/script requests. `FindDistance` is separate.

For this run, true sets `moveCheckStamina=0`, false sets 1. Character passage uses the separate `moveThroughNPC` threshold; its explicit value is not replaced by GUI IgnoreStamina. The server can reject movement.

The controller processes an actual vendor offer received from the server, applies quantity/price limits and sends a buy/sell request. A getter does not open trading. Delay is scheduled after a request; it is not Wait and does not reschedule an existing deadline. Script automation ends when its run completes or is stopped. Keep the run active for the intended actions; a script that only configures rules and returns does not leave a background controller.

The controller records a traversed door and its owner’s settings. Closing targets only an observed open door from a reachable position; Stop cancels pending actions. The delay does not change server rules.

[Manager: windows, journals and map](EN-Manager-Workspace-and-Journals)
