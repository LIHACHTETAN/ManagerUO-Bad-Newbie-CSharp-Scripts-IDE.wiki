[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Практичне використання Runtime API

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes)

- [UO.ActivateHandle](UO-Topic-client-ui#uoactivatehandle)
- [UO.Alarm](UO-Topic-sound-visual-environment#uoalarm)
- [UO.CancelTarget](UO-Topic-targeting#uocanceltarget)
- [UO.Cast](UO-Topic-magic#uocast-1)
- [UO.ClientRequestObjectTarget](UO-Topic-targeting#uoclientrequestobjecttarget)
- [UO.ClientTargetResponse](UO-Topic-targeting#uoclienttargetresponse)
- [UO.Exists](UO-Topic-items#uoexists)
- [UO.FindAnyType](UO-Topic-search#uofindanytype)
- [UO.GetGumpCount](UO-Topic-gumps#uogetgumpcount)
- [UO.GetX](UO-Topic-world-geometry#uogetx)
- [UO.GetY](UO-Topic-world-geometry#uogety)
- [UO.GetZ](UO-Topic-world-geometry-Part-2#uogetz)
- [UO.Hide](UO-Topic-client-ui#uohide)
- [UO.Info](UO-Topic-diagnostics-introspection#uoinfo)
- [UO.InfoGump](UO-Topic-diagnostics-introspection#uoinfogump-1)
- [UO.InfoGumps](UO-Topic-diagnostics-introspection#uoinfogumps)
- [UO.Move](UO-Topic-movement#uomove)
- [UO.NewMoveXY](UO-Topic-movement-Part-2#uonewmovexy)
- [UO.Print](UO-Topic-client-ui#uoprint-1)
- [UO.SetMulPath](UO-Topic-profiles-configuration#uosetmulpath)
- [UO.SetShowZ](UO-Topic-client-ui#uosetshowz)
- [UO.ShutdownWindows](UO-Topic-conversion-compatibility#uoshutdownwindows)
- [UO.TargetToObject](UO-Topic-targeting#uotargettoobject)
- [UO.Timer](UO-Topic-scripts-runtime#uotimer)
- [UO.UseObject](UO-Topic-items-Part-2#uouseobject)
- [UO.UseSkill](UO-Topic-skills#uouseskill-1)
- [UO.WaitForClientTargetResponse](UO-Topic-targeting#uowaitforclienttargetresponse)
- [UO.WaitForTarget](UO-Topic-targeting#uowaitfortarget)
- [UO.WaitTargetObject](UO-Topic-targeting#uowaittargetobject-1)
- [UO.X](UO-Topic-world-geometry-Part-2#uox)
- [UO.Y](UO-Topic-world-geometry-Part-2#uoy)
- [UO.Z](UO-Topic-world-geometry-Part-2#uoz)
<!-- GAMEPLAY-API -->

## Стан виконання та ігрові налаштування

- [UO.AutoloadFile](UO-Topic-gameplay-settings-Part-3#uoautoloadfile) — вибір стартового файлу.
- [UO.AutoBuyDelay](UO-Topic-gameplay-settings-Part-2#uoautobuydelay) — затримка автоматичної купівлі.
- [UO.AutoBuyEnabled](UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) — автоматична купівля.
- [UO.AutoBuyLists](UO-Topic-gameplay-settings-Part-2#uoautobuylists) — списки правил купівлі.
- [UO.AutoBuyRules](UO-Topic-gameplay-settings-Part-2#uoautobuyrules) — правила купівлі.
- [UO.AutoCloseDoorDelayMs](UO-Topic-gameplay-settings#uoautoclosedoordelayms) — затримка закриття дверей.
- [UO.AutoCloseDoors](UO-Topic-gameplay-settings#uoautoclosedoors) — закриття дверей позаду.
- [UO.AutoLootBagSerial](UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) — сумка для здобичі.
- [UO.AutoLootDelay](UO-Topic-gameplay-settings-Part-2#uoautolootdelay) — затримка збирання здобичі.
- [UO.AutoLootEnabled](UO-Topic-gameplay-settings-Part-2#uoautolootenabled) — автоматичне збирання здобичі.
- [UO.AutoLootFromGround](UO-Topic-gameplay-settings-Part-2#uoautolootfromground) — збирання з землі.
- [UO.AutoLootLists](UO-Topic-gameplay-settings-Part-2#uoautolootlists) — списки правил здобичі.
- [UO.AutoLootRange](UO-Topic-gameplay-settings-Part-2#uoautolootrange) — радіус збирання здобичі.
- [UO.AutoLootRules](UO-Topic-gameplay-settings-Part-2#uoautolootrules) — правила здобичі.
- [UO.AutoNavigateAroundObstacles](UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) — обхід перешкод у командах Step.
- [UO.AutoSellDelay](UO-Topic-gameplay-settings-Part-2#uoautoselldelay) — затримка автоматичного продажу.
- [UO.AutoSellEnabled](UO-Topic-gameplay-settings-Part-2#uoautosellenabled) — автоматичний продаж.
- [UO.AutoSellLists](UO-Topic-gameplay-settings-Part-2#uoautoselllists) — списки правил продажу.
- [UO.AutoSellRules](UO-Topic-gameplay-settings-Part-2#uoautosellrules) — правила продажу.
- [UO.ObstacleLookAhead](UO-Topic-gameplay-settings#uoobstaclelookahead) — перевірка маршруту наперед.
- [UO.ObstacleScanDistance](UO-Topic-gameplay-settings#uoobstaclescandistance) — бічний бюджет обходу.
- [UO.ViewRange](UO-Topic-gameplay-settings#uoviewrange) — запитана дальність видимості.
- [UO.IgnoreDistanceCheck](UO-Topic-gameplay-settings#uoignoredistancecheck) — пропуск локальної перевірки відстані.
- [UO.IgnoreStaminaCheck](UO-Topic-gameplay-settings#uoignorestaminacheck) — пропуск локального порога витривалості.
- [UO.KeepGumpOpen](UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) — утримання ігрового вікна відкритим.
- [UO.YokoAutoloadFile](UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) — вибір стартового файлу.
- [UO.YokoCommandPrefix](UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) — префікс команд чату.
- [UO.YokoPauseScriptsOnDisconnect](UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) — пауза після втрати з’єднання.
- [UO.YokoSingleProcedureExecution](UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) — допуск однієї процедури.
- [UO.YokoSingleProcedurePerFile](UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) — послідовні процедури одного файлу.
