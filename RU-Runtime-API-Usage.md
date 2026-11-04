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
- [UO.BackNewbieAutoBuyDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) — задержка автоматической покупки.
- [UO.BackNewbieAutoBuyEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) — автоматическая покупка.
- [UO.BackNewbieAutoBuyLists](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) — списки правил покупки.
- [UO.BackNewbieAutoBuyRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) — правила покупки.
- [UO.BackNewbieAutoCloseDoorDelayMs](RU-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) — задержка закрытия двери.
- [UO.BackNewbieAutoCloseDoors](RU-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) — закрытие дверей позади игрока.
- [UO.BackNewbieAutoLootBagSerial](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) — сумка для добычи.
- [UO.BackNewbieAutoLootDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) — задержка сбора добычи.
- [UO.BackNewbieAutoLootEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) — автоматический сбор добычи.
- [UO.BackNewbieAutoLootFromGround](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) — сбор с земли.
- [UO.BackNewbieAutoLootLists](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) — списки правил добычи.
- [UO.BackNewbieAutoLootRange](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) — радиус сбора добычи.
- [UO.BackNewbieAutoLootRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) — правила добычи.
- [UO.BackNewbieAutoNavigateAroundObstacles](RU-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) — обход препятствий в командах Step.
- [UO.BackNewbieAutoSellDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) — задержка автоматической продажи.
- [UO.BackNewbieAutoSellEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) — автоматическая продажа.
- [UO.BackNewbieAutoSellLists](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) — списки правил продажи.
- [UO.BackNewbieAutoSellRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) — правила продажи.
- [UO.BackNewbieObstacleLookAhead](RU-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) — проверка маршрута вперёд.
- [UO.BackNewbieObstacleScanDistance](RU-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) — боковой бюджет обхода.
- [UO.BackNewbieViewRange](RU-UO-Topic-gameplay-settings#uobacknewbieviewrange) — запрошенная дальность видимости.
- [UO.IgnoreDistanceCheck](RU-UO-Topic-gameplay-settings#uoignoredistancecheck) — пропуск локальной проверки расстояния.
- [UO.IgnoreStaminaCheck](RU-UO-Topic-gameplay-settings#uoignorestaminacheck) — пропуск локального порога выносливости.
- [UO.KeepGumpOpen](RU-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) — удержание игрового окна открытым.
- [UO.YokoAutoloadFile](RU-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) — выбор стартового файла.
- [UO.YokoCommandPrefix](RU-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) — префикс команд чата.
- [UO.YokoPauseScriptsOnDisconnect](RU-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) — пауза после потери соединения.
- [UO.YokoSingleProcedureExecution](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) — допуск одной процедуры.
- [UO.YokoSingleProcedurePerFile](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) — последовательные процедуры одного файла.
