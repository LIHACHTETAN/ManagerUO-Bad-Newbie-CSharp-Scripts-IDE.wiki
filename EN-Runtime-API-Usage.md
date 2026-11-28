[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Practical Use of Runtime API

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [API](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes)

- [UO.ActivateHandle](EN-UO-Topic-client-ui#uo-activatehandle)
- [UO.Alarm](EN-UO-Topic-sound-visual-environment#uo-alarm)
- [UO.CancelTarget](EN-UO-Topic-targeting#uo-canceltarget)
- [UO.Cast](EN-UO-Topic-magic#uo-cast)
- [UO.ClientRequestObjectTarget](EN-UO-Topic-targeting#uo-clientrequestobjecttarget)
- [UO.ClientTargetResponse](EN-UO-Topic-targeting#uo-clienttargetresponse)
- [UO.Exists](EN-UO-Topic-items#uo-exists)
- [UO.FindAnyType](EN-UO-Topic-search#uo-findanytype)
- [UO.GetGumpCount](EN-UO-Topic-gumps#uo-getgumpcount)
- [UO.GetX](EN-UO-Topic-world-geometry#uo-getx)
- [UO.GetY](EN-UO-Topic-world-geometry#uo-gety)
- [UO.GetZ](EN-UO-Topic-world-geometry-Part-2#uo-getz)
- [UO.Hide](EN-UO-Topic-client-ui#uo-hide)
- [UO.Info](EN-UO-Topic-diagnostics-introspection#uo-info)
- [UO.InfoGump](EN-UO-Topic-diagnostics-introspection#uo-infogump)
- [UO.InfoGumps](EN-UO-Topic-diagnostics-introspection#uo-infogumps)
- [UO.Move](EN-UO-Topic-movement#uo-move)
- [UO.Print](EN-UO-Topic-client-ui#uo-print)
- [UO.SetMulPath](EN-UO-Topic-profiles-configuration#uo-setmulpath)
- [UO.SetShowZ](EN-UO-Topic-client-ui#uo-setshowz)
- [UO.ShutdownWindows](EN-UO-Topic-conversion-compatibility#uo-shutdownwindows)
- [UO.TargetToObject](EN-UO-Topic-targeting#uo-targettoobject)
- [UO.Timer](EN-UO-Topic-scripts-runtime#uo-timer)
- [UO.UseObject](EN-UO-Topic-items-Part-2#uo-useobject)
- [UO.UseSkill](EN-UO-Topic-skills#uo-useskill)
- [UO.WaitForClientTargetResponse](EN-UO-Topic-targeting#uo-waitforclienttargetresponse)
- [UO.WaitForTarget](EN-UO-Topic-targeting#uo-waitfortarget)
- [UO.WaitTargetObject](EN-UO-Topic-targeting#uo-waittargetobject)
- [UO.X](EN-UO-Topic-world-geometry-Part-2#uo-x)
- [UO.Y](EN-UO-Topic-world-geometry-Part-2#uo-y)
- [UO.Z](EN-UO-Topic-world-geometry-Part-2#uo-z)
<!-- GAMEPLAY-API -->

## Execution state and gameplay settings

- [UO.AutoloadFile](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — startup-file selection.
- [UO.AutoBuyDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — automatic-buy delay.
- [UO.AutoBuyEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — automatic buying.
- [UO.AutoBuyLists](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — buy-rule lists.
- [UO.AutoBuyRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — buy rules.
- [UO.AutoCloseDoorDelayMs](EN-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — door-close delay.
- [UO.AutoCloseDoors](EN-UO-Topic-gameplay-settings#uo-autoclosedoors) — closing doors behind the player.
- [UO.AutoLootBagSerial](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — loot destination bag.
- [UO.AutoLootDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — loot delay.
- [UO.AutoLootEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — automatic looting.
- [UO.AutoLootFromGround](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — looting from the ground.
- [UO.AutoLootLists](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — loot-rule lists.
- [UO.AutoLootRange](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — loot radius.
- [UO.AutoLootRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — loot rules.
- [UO.AutoNavigateAroundObstacles](EN-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — obstacle avoidance for Step commands.
- [UO.AutoSellDelay](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — automatic-sell delay.
- [UO.AutoSellEnabled](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — automatic selling.
- [UO.AutoSellLists](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — sell-rule lists.
- [UO.AutoSellRules](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — sell rules.
- [UO.ObstacleLookAhead](EN-UO-Topic-gameplay-settings#uo-obstaclelookahead) — route look-ahead.
- [UO.ObstacleScanDistance](EN-UO-Topic-gameplay-settings#uo-obstaclescandistance) — lateral detour budget.
- [UO.ViewRange](EN-UO-Topic-gameplay-settings#uo-viewrange) — requested visibility range.
- [UO.IgnoreDistanceCheck](EN-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — skipping the local distance check.
- [UO.IgnoreStaminaCheck](EN-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — skipping the local stamina threshold.
- [UO.KeepGumpOpen](EN-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — keeping a game window open.- [UO.CommandPrefix](EN-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — chat-command prefix.
- [UO.PauseScriptsOnDisconnect](EN-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — pause after connection loss.
- [UO.SingleProcedureExecution](EN-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — single-procedure admission.
- [UO.SingleProcedurePerFile](EN-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — serial procedures from one file.
