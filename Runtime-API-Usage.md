[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Практичне використання Runtime API

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes)

- [UO.ActivateHandle](UO-Topic-client-ui#uo-activatehandle)
- [UO.Alarm](UO-Topic-sound-visual-environment#uo-alarm)
- [UO.CancelTarget](UO-Topic-targeting#uo-canceltarget)
- [UO.Cast](UO-Topic-magic#uo-cast)
- [UO.ClientRequestObjectTarget](UO-Topic-targeting#uo-clientrequestobjecttarget)
- [UO.ClientTargetResponse](UO-Topic-targeting#uo-clienttargetresponse)
- [UO.Exists](UO-Topic-items#uo-exists)
- [UO.FindAnyType](UO-Topic-search#uo-findanytype)
- [UO.GetGumpCount](UO-Topic-gumps#uo-getgumpcount)
- [UO.GetX](UO-Topic-world-geometry#uo-getx)
- [UO.GetY](UO-Topic-world-geometry#uo-gety)
- [UO.GetZ](UO-Topic-world-geometry-Part-2#uo-getz)
- [UO.Hide](UO-Topic-client-ui#uo-hide)
- [UO.Info](UO-Topic-diagnostics-introspection#uo-info)
- [UO.InfoGump](UO-Topic-diagnostics-introspection#uo-infogump)
- [UO.InfoGumps](UO-Topic-diagnostics-introspection#uo-infogumps)
- [UO.Move](UO-Topic-movement#uo-move)
- [UO.Print](UO-Topic-client-ui#uo-print)
- [UO.SetMulPath](UO-Topic-profiles-configuration#uo-setmulpath)
- [UO.SetShowZ](UO-Topic-client-ui#uo-setshowz)
- [UO.ShutdownWindows](UO-Topic-conversion-compatibility#uo-shutdownwindows)
- [UO.TargetToObject](UO-Topic-targeting#uo-targettoobject)
- [UO.Timer](UO-Topic-scripts-runtime#uo-timer)
- [UO.UseObject](UO-Topic-items-Part-2#uo-useobject)
- [UO.UseSkill](UO-Topic-skills#uo-useskill)
- [UO.WaitForClientTargetResponse](UO-Topic-targeting#uo-waitforclienttargetresponse)
- [UO.WaitForTarget](UO-Topic-targeting#uo-waitfortarget)
- [UO.WaitTargetObject](UO-Topic-targeting#uo-waittargetobject)
- [UO.X](UO-Topic-world-geometry-Part-2#uo-x)
- [UO.Y](UO-Topic-world-geometry-Part-2#uo-y)
- [UO.Z](UO-Topic-world-geometry-Part-2#uo-z)
<!-- GAMEPLAY-API -->

## Стан виконання та ігрові налаштування

- [UO.AutoloadFile](UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — вибір стартового файлу.
- [UO.AutoBuyDelay](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — затримка автоматичної купівлі.
- [UO.AutoBuyEnabled](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — автоматична купівля.
- [UO.AutoBuyLists](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — списки правил купівлі.
- [UO.AutoBuyRules](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — правила купівлі.
- [UO.AutoCloseDoorDelayMs](UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — затримка закриття дверей.
- [UO.AutoCloseDoors](UO-Topic-gameplay-settings#uo-autoclosedoors) — закриття дверей позаду.
- [UO.AutoLootBagSerial](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — сумка для здобичі.
- [UO.AutoLootDelay](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — затримка збирання здобичі.
- [UO.AutoLootEnabled](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — автоматичне збирання здобичі.
- [UO.AutoLootFromGround](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — збирання з землі.
- [UO.AutoLootLists](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — списки правил здобичі.
- [UO.AutoLootRange](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — радіус збирання здобичі.
- [UO.AutoLootRules](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — правила здобичі.
- [UO.AutoNavigateAroundObstacles](UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — обхід перешкод у командах Step.
- [UO.AutoSellDelay](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — затримка автоматичного продажу.
- [UO.AutoSellEnabled](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — автоматичний продаж.
- [UO.AutoSellLists](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — списки правил продажу.
- [UO.AutoSellRules](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — правила продажу.
- [UO.ObstacleLookAhead](UO-Topic-gameplay-settings#uo-obstaclelookahead) — перевірка маршруту наперед.
- [UO.ObstacleScanDistance](UO-Topic-gameplay-settings#uo-obstaclescandistance) — бічний бюджет обходу.
- [UO.ViewRange](UO-Topic-gameplay-settings#uo-viewrange) — запитана дальність видимості.
- [UO.IgnoreDistanceCheck](UO-Topic-gameplay-settings#uo-ignoredistancecheck) — пропуск локальної перевірки відстані.
- [UO.IgnoreStaminaCheck](UO-Topic-gameplay-settings#uo-ignorestaminacheck) — пропуск локального порога витривалості.
- [UO.KeepGumpOpen](UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — утримання ігрового вікна відкритим.- [UO.CommandPrefix](UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — префікс команд чату.
- [UO.PauseScriptsOnDisconnect](UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — пауза після втрати з’єднання.
- [UO.SingleProcedureExecution](UO-Topic-gameplay-settings#uo-singleprocedureexecution) — допуск однієї процедури.
- [UO.SingleProcedurePerFile](UO-Topic-gameplay-settings#uo-singleprocedureperfile) — послідовні процедури одного файлу.
