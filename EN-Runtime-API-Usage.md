[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Practical Use of Runtime API

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [API](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes)

- [UO.ActivateHandle](EN-UO-Topic-client-ui#uoactivatehandle)
- [UO.Alarm](EN-UO-Topic-sound-visual-environment#uoalarm)
- [UO.CancelTarget](EN-UO-Topic-targeting#uocanceltarget)
- [UO.Cast](EN-UO-Topic-magic#uocast-1)
- [UO.ClientRequestObjectTarget](EN-UO-Topic-targeting#uoclientrequestobjecttarget)
- [UO.ClientTargetResponse](EN-UO-Topic-targeting#uoclienttargetresponse)
- [UO.Exists](EN-UO-Topic-items#uoexists)
- [UO.FindAnyType](EN-UO-Topic-search#uofindanytype)
- [UO.GetGumpCount](EN-UO-Topic-gumps#uogetgumpcount)
- [UO.GetX](EN-UO-Topic-world-geometry#uogetx)
- [UO.GetY](EN-UO-Topic-world-geometry#uogety)
- [UO.GetZ](EN-UO-Topic-world-geometry-Part-2#uogetz)
- [UO.Hide](EN-UO-Topic-client-ui#uohide)
- [UO.Info](EN-UO-Topic-diagnostics-introspection#uoinfo)
- [UO.InfoGump](EN-UO-Topic-diagnostics-introspection#uoinfogump-1)
- [UO.InfoGumps](EN-UO-Topic-diagnostics-introspection#uoinfogumps)
- [UO.Move](EN-UO-Topic-movement#uomove)
- [UO.NewMoveXY](EN-UO-Topic-movement-Part-2#uonewmovexy)
- [UO.Print](EN-UO-Topic-client-ui#uoprint-1)
- [UO.SetMulPath](EN-UO-Topic-profiles-configuration#uosetmulpath)
- [UO.SetShowZ](EN-UO-Topic-client-ui#uosetshowz)
- [UO.ShutdownWindows](EN-UO-Topic-conversion-compatibility#uoshutdownwindows)
- [UO.TargetToObject](EN-UO-Topic-targeting#uotargettoobject)
- [UO.Timer](EN-UO-Topic-scripts-runtime#uotimer)
- [UO.UseObject](EN-UO-Topic-items-Part-2#uouseobject)
- [UO.UseSkill](EN-UO-Topic-skills#uouseskill-1)
- [UO.WaitForClientTargetResponse](EN-UO-Topic-targeting#uowaitforclienttargetresponse)
- [UO.WaitForTarget](EN-UO-Topic-targeting#uowaitfortarget)
- [UO.WaitTargetObject](EN-UO-Topic-targeting#uowaittargetobject-1)
- [UO.X](EN-UO-Topic-world-geometry-Part-2#uox)
- [UO.Y](EN-UO-Topic-world-geometry-Part-2#uoy)
- [UO.Z](EN-UO-Topic-world-geometry-Part-2#uoz)
<!-- GAMEPLAY-API -->

## Execution state and gameplay settings

- [UO.AutoloadFile](EN-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) — startup-file selection.
- [UO.AutoBuyDelay](EN-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) — automatic-buy delay.
- [UO.AutoBuyEnabled](EN-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) — automatic buying.
- [UO.AutoBuyLists](EN-UO-Topic-gameplay-settings-Part-2#uoautobuylists) — buy-rule lists.
- [UO.AutoBuyRules](EN-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) — buy rules.
- [UO.AutoCloseDoorDelayMs](EN-UO-Topic-gameplay-settings#uoautoclosedoordelayms) — door-close delay.
- [UO.AutoCloseDoors](EN-UO-Topic-gameplay-settings#uoautoclosedoors) — closing doors behind the player.
- [UO.AutoLootBagSerial](EN-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) — loot destination bag.
- [UO.AutoLootDelay](EN-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) — loot delay.
- [UO.AutoLootEnabled](EN-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) — automatic looting.
- [UO.AutoLootFromGround](EN-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) — looting from the ground.
- [UO.AutoLootLists](EN-UO-Topic-gameplay-settings-Part-2#uoautolootlists) — loot-rule lists.
- [UO.AutoLootRange](EN-UO-Topic-gameplay-settings-Part-2#uoautolootrange) — loot radius.
- [UO.AutoLootRules](EN-UO-Topic-gameplay-settings-Part-2#uoautolootrules) — loot rules.
- [UO.AutoNavigateAroundObstacles](EN-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) — obstacle avoidance for Step commands.
- [UO.AutoSellDelay](EN-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) — automatic-sell delay.
- [UO.AutoSellEnabled](EN-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) — automatic selling.
- [UO.AutoSellLists](EN-UO-Topic-gameplay-settings-Part-2#uoautoselllists) — sell-rule lists.
- [UO.AutoSellRules](EN-UO-Topic-gameplay-settings-Part-2#uoautosellrules) — sell rules.
- [UO.ObstacleLookAhead](EN-UO-Topic-gameplay-settings#uoobstaclelookahead) — route look-ahead.
- [UO.ObstacleScanDistance](EN-UO-Topic-gameplay-settings#uoobstaclescandistance) — lateral detour budget.
- [UO.ViewRange](EN-UO-Topic-gameplay-settings#uoviewrange) — requested visibility range.
- [UO.IgnoreDistanceCheck](EN-UO-Topic-gameplay-settings#uoignoredistancecheck) — skipping the local distance check.
- [UO.IgnoreStaminaCheck](EN-UO-Topic-gameplay-settings#uoignorestaminacheck) — skipping the local stamina threshold.
- [UO.KeepGumpOpen](EN-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) — keeping a game window open.
- [UO.YokoAutoloadFile](EN-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) — startup-file selection.
- [UO.YokoCommandPrefix](EN-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) — chat-command prefix.
- [UO.YokoPauseScriptsOnDisconnect](EN-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) — pause after connection loss.
- [UO.YokoSingleProcedureExecution](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) — single-procedure admission.
- [UO.YokoSingleProcedurePerFile](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) — serial procedures from one file.
