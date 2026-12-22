[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Практическое использование Runtime API

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [API](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes)

- [UO.ActivateHandle](RU-UO-Topic-client-ui#uo-activatehandle)
- [UO.Alarm](RU-UO-Topic-sound-visual-environment#uo-alarm)
- [UO.CancelTarget](RU-UO-Topic-targeting#uo-canceltarget)
- [UO.Cast](RU-UO-Topic-magic#uo-cast)
- [UO.ClientRequestObjectTarget](RU-UO-Topic-targeting#uo-clientrequestobjecttarget)
- [UO.ClientTargetResponse](RU-UO-Topic-targeting#uo-clienttargetresponse)
- [UO.Exists](RU-UO-Topic-items#uo-exists)
- [UO.FindAnyType](RU-UO-Topic-search#uo-findanytype)
- [UO.GetGumpCount](RU-UO-Topic-gumps#uo-getgumpcount)
- [UO.GetX](RU-UO-Topic-world-geometry#uo-getx)
- [UO.GetY](RU-UO-Topic-world-geometry#uo-gety)
- [UO.GetZ](RU-UO-Topic-world-geometry-Part-2#uo-getz)
- [UO.Hide](RU-UO-Topic-client-ui#uo-hide)
- [UO.Info](RU-UO-Topic-diagnostics-introspection#uo-info)
- [UO.InfoGump](RU-UO-Topic-diagnostics-introspection#uo-infogump)
- [UO.InfoGumps](RU-UO-Topic-diagnostics-introspection#uo-infogumps)
- [UO.Move](RU-UO-Topic-movement#uo-move)
- [UO.Print](RU-UO-Topic-client-ui#uo-print)
- [UO.SetMulPath](RU-UO-Topic-profiles-configuration#uo-setmulpath)
- [UO.SetShowZ](RU-UO-Topic-client-ui#uo-setshowz)
- [UO.ShutdownWindows](RU-UO-Topic-conversion-compatibility#uo-shutdownwindows)
- [UO.TargetToObject](RU-UO-Topic-targeting#uo-targettoobject)
- [UO.Timer](RU-UO-Topic-scripts-runtime#uo-timer)
- [UO.UseObject](RU-UO-Topic-items-Part-2#uo-useobject)
- [UO.UseSkill](RU-UO-Topic-skills#uo-useskill)
- [UO.WaitForClientTargetResponse](RU-UO-Topic-targeting#uo-waitforclienttargetresponse)
- [UO.WaitForTarget](RU-UO-Topic-targeting#uo-waitfortarget)
- [UO.WaitTargetObject](RU-UO-Topic-targeting#uo-waittargetobject)
- [UO.X](RU-UO-Topic-world-geometry-Part-2#uo-x)
- [UO.Y](RU-UO-Topic-world-geometry-Part-2#uo-y)
- [UO.Z](RU-UO-Topic-world-geometry-Part-2#uo-z)
<!-- GAMEPLAY-API -->

## Состояние выполнения и игровые настройки

- [UO.AutoloadFile](RU-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — выбор стартового файла.
- [UO.AutoBuyDelay](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — задержка автоматической покупки.
- [UO.AutoBuyEnabled](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — автоматическая покупка.
- [UO.AutoBuyLists](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — списки правил покупки.
- [UO.AutoBuyRules](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — правила покупки.
- [UO.AutoCloseDoorDelayMs](RU-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — задержка закрытия двери.
- [UO.AutoCloseDoors](RU-UO-Topic-gameplay-settings#uo-autoclosedoors) — закрытие дверей позади игрока.
- [UO.AutoLootBagSerial](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — сумка для добычи.
- [UO.AutoLootDelay](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — задержка сбора добычи.
- [UO.AutoLootEnabled](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — автоматический сбор добычи.
- [UO.AutoLootFromGround](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — сбор с земли.
- [UO.AutoLootLists](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — списки правил добычи.
- [UO.AutoLootRange](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — радиус сбора добычи.
- [UO.AutoLootRules](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — правила добычи.
- [UO.AutoNavigateAroundObstacles](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — обход препятствий в командах Step.
- [UO.AutoSellDelay](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — задержка автоматической продажи.
- [UO.AutoSellEnabled](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — автоматическая продажа.
- [UO.AutoSellLists](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — списки правил продажи.
- [UO.AutoSellRules](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — правила продажи.
- [UO.ObstacleLookAhead](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead) — проверка маршрута вперёд.
- [UO.ObstacleScanDistance](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) — боковой бюджет обхода.
- [UO.ViewRange](RU-UO-Topic-gameplay-settings#uo-viewrange) — запрошенная дальность видимости.
- [UO.IgnoreDistanceCheck](RU-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — пропуск локальной проверки расстояния.
- [UO.IgnoreStaminaCheck](RU-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — пропуск локального порога выносливости.
- [UO.KeepGumpOpen](RU-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — удержание игрового окна открытым.
- [UO.CommandPrefix](RU-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — префикс команд чата.
- [UO.PauseScriptsOnDisconnect](RU-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — пауза после потери соединения.
- [UO.SingleProcedureExecution](RU-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — допуск одной процедуры.
- [UO.SingleProcedurePerFile](RU-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — последовательные процедуры одного файла.
