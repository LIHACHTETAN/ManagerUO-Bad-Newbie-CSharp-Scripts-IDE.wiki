[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Практическое использование Runtime API

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [API](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes)

- [UO.ActivateHandle](RU-UO-Topic-client-ui#uoactivatehandle)
- [UO.Alarm](RU-UO-Topic-sound-visual-environment#uoalarm)
- [UO.CancelTarget](RU-UO-Topic-targeting#uocanceltarget)
- [UO.Cast](RU-UO-Topic-magic#uocast-1)
- [UO.ClientRequestObjectTarget](RU-UO-Topic-targeting#uoclientrequestobjecttarget)
- [UO.ClientTargetResponse](RU-UO-Topic-targeting#uoclienttargetresponse)
- [UO.Exists](RU-UO-Topic-items#uoexists)
- [UO.FindAnyType](RU-UO-Topic-search#uofindanytype)
- [UO.GetGumpCount](RU-UO-Topic-gumps#uogetgumpcount)
- [UO.GetX](RU-UO-Topic-world-geometry#uogetx)
- [UO.GetY](RU-UO-Topic-world-geometry#uogety)
- [UO.GetZ](RU-UO-Topic-world-geometry-Part-2#uogetz)
- [UO.Hide](RU-UO-Topic-client-ui#uohide)
- [UO.Info](RU-UO-Topic-diagnostics-introspection#uoinfo)
- [UO.InfoGump](RU-UO-Topic-diagnostics-introspection#uoinfogump-1)
- [UO.InfoGumps](RU-UO-Topic-diagnostics-introspection#uoinfogumps)
- [UO.Move](RU-UO-Topic-movement#uomove)
- [UO.NewMoveXY](RU-UO-Topic-movement-Part-2#uonewmovexy)
- [UO.Print](RU-UO-Topic-client-ui#uoprint-1)
- [UO.SetMulPath](RU-UO-Topic-profiles-configuration#uosetmulpath)
- [UO.SetShowZ](RU-UO-Topic-client-ui#uosetshowz)
- [UO.ShutdownWindows](RU-UO-Topic-conversion-compatibility#uoshutdownwindows)
- [UO.TargetToObject](RU-UO-Topic-targeting#uotargettoobject)
- [UO.Timer](RU-UO-Topic-scripts-runtime#uotimer)
- [UO.UseObject](RU-UO-Topic-items-Part-2#uouseobject)
- [UO.UseSkill](RU-UO-Topic-skills#uouseskill-1)
- [UO.WaitForClientTargetResponse](RU-UO-Topic-targeting#uowaitforclienttargetresponse)
- [UO.WaitForTarget](RU-UO-Topic-targeting#uowaitfortarget)
- [UO.WaitTargetObject](RU-UO-Topic-targeting#uowaittargetobject-1)
- [UO.X](RU-UO-Topic-world-geometry-Part-2#uox)
- [UO.Y](RU-UO-Topic-world-geometry-Part-2#uoy)
- [UO.Z](RU-UO-Topic-world-geometry-Part-2#uoz)
<!-- GAMEPLAY-API -->

## Состояние выполнения и игровые настройки

- [UO.AutoloadFile](RU-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) — выбор стартового файла.
- [UO.AutoBuyDelay](RU-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) — задержка автоматической покупки.
- [UO.AutoBuyEnabled](RU-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) — автоматическая покупка.
- [UO.AutoBuyLists](RU-UO-Topic-gameplay-settings-Part-2#uoautobuylists) — списки правил покупки.
- [UO.AutoBuyRules](RU-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) — правила покупки.
- [UO.AutoCloseDoorDelayMs](RU-UO-Topic-gameplay-settings#uoautoclosedoordelayms) — задержка закрытия двери.
- [UO.AutoCloseDoors](RU-UO-Topic-gameplay-settings#uoautoclosedoors) — закрытие дверей позади игрока.
- [UO.AutoLootBagSerial](RU-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) — сумка для добычи.
- [UO.AutoLootDelay](RU-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) — задержка сбора добычи.
- [UO.AutoLootEnabled](RU-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) — автоматический сбор добычи.
- [UO.AutoLootFromGround](RU-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) — сбор с земли.
- [UO.AutoLootLists](RU-UO-Topic-gameplay-settings-Part-2#uoautolootlists) — списки правил добычи.
- [UO.AutoLootRange](RU-UO-Topic-gameplay-settings-Part-2#uoautolootrange) — радиус сбора добычи.
- [UO.AutoLootRules](RU-UO-Topic-gameplay-settings-Part-2#uoautolootrules) — правила добычи.
- [UO.AutoNavigateAroundObstacles](RU-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) — обход препятствий в командах Step.
- [UO.AutoSellDelay](RU-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) — задержка автоматической продажи.
- [UO.AutoSellEnabled](RU-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) — автоматическая продажа.
- [UO.AutoSellLists](RU-UO-Topic-gameplay-settings-Part-2#uoautoselllists) — списки правил продажи.
- [UO.AutoSellRules](RU-UO-Topic-gameplay-settings-Part-2#uoautosellrules) — правила продажи.
- [UO.ObstacleLookAhead](RU-UO-Topic-gameplay-settings#uoobstaclelookahead) — проверка маршрута вперёд.
- [UO.ObstacleScanDistance](RU-UO-Topic-gameplay-settings#uoobstaclescandistance) — боковой бюджет обхода.
- [UO.ViewRange](RU-UO-Topic-gameplay-settings#uoviewrange) — запрошенная дальность видимости.
- [UO.IgnoreDistanceCheck](RU-UO-Topic-gameplay-settings#uoignoredistancecheck) — пропуск локальной проверки расстояния.
- [UO.IgnoreStaminaCheck](RU-UO-Topic-gameplay-settings#uoignorestaminacheck) — пропуск локального порога выносливости.
- [UO.KeepGumpOpen](RU-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) — удержание игрового окна открытым.
- [UO.YokoAutoloadFile](RU-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) — выбор стартового файла.
- [UO.YokoCommandPrefix](RU-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) — префикс команд чата.
- [UO.YokoPauseScriptsOnDisconnect](RU-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) — пауза после потери соединения.
- [UO.YokoSingleProcedureExecution](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) — допуск одной процедуры.
- [UO.YokoSingleProcedurePerFile](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) — последовательные процедуры одного файла.
