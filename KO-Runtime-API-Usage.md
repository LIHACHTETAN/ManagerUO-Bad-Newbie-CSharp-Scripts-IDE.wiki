[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# 런타임의 실제 활용 API

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [API](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes)

- [UO.ActivateHandle](KO-UO-Topic-client-ui#uoactivatehandle)
- [UO.Alarm](KO-UO-Topic-sound-visual-environment#uoalarm)
- [UO.CancelTarget](KO-UO-Topic-targeting#uocanceltarget)
- [UO.Cast](KO-UO-Topic-magic#uocast-1)
- [UO.ClientRequestObjectTarget](KO-UO-Topic-targeting#uoclientrequestobjecttarget)
- [UO.ClientTargetResponse](KO-UO-Topic-targeting#uoclienttargetresponse)
- [UO.Exists](KO-UO-Topic-items#uoexists)
- [UO.FindAnyType](KO-UO-Topic-search#uofindanytype)
- [UO.GetGumpCount](KO-UO-Topic-gumps#uogetgumpcount)
- [UO.GetX](KO-UO-Topic-world-geometry#uogetx)
- [UO.GetY](KO-UO-Topic-world-geometry#uogety)
- [UO.GetZ](KO-UO-Topic-world-geometry-Part-2#uogetz)
- [UO.Hide](KO-UO-Topic-client-ui#uohide)
- [UO.Info](KO-UO-Topic-diagnostics-introspection#uoinfo)
- [UO.InfoGump](KO-UO-Topic-diagnostics-introspection#uoinfogump-1)
- [UO.InfoGumps](KO-UO-Topic-diagnostics-introspection#uoinfogumps)
- [UO.Move](KO-UO-Topic-movement#uomove)
- [UO.NewMoveXY](KO-UO-Topic-movement-Part-2#uonewmovexy)
- [UO.Print](KO-UO-Topic-client-ui#uoprint-1)
- [UO.SetMulPath](KO-UO-Topic-profiles-configuration#uosetmulpath)
- [UO.SetShowZ](KO-UO-Topic-client-ui#uosetshowz)
- [UO.ShutdownWindows](KO-UO-Topic-conversion-compatibility#uoshutdownwindows)
- [UO.TargetToObject](KO-UO-Topic-targeting#uotargettoobject)
- [UO.Timer](KO-UO-Topic-scripts-runtime#uotimer)
- [UO.UseObject](KO-UO-Topic-items-Part-2#uouseobject)
- [UO.UseSkill](KO-UO-Topic-skills#uouseskill-1)
- [UO.WaitForClientTargetResponse](KO-UO-Topic-targeting#uowaitforclienttargetresponse)
- [UO.WaitForTarget](KO-UO-Topic-targeting#uowaitfortarget)
- [UO.WaitTargetObject](KO-UO-Topic-targeting#uowaittargetobject-1)
- [UO.X](KO-UO-Topic-world-geometry-Part-2#uox)
- [UO.Y](KO-UO-Topic-world-geometry-Part-2#uoy)
- [UO.Z](KO-UO-Topic-world-geometry-Part-2#uoz)
<!-- GAMEPLAY-API -->

## 실행 상태와 게임 설정

- [UO.AutoloadFile](KO-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) — 시작 파일 선택.
- [UO.BackNewbieAutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) — 자동 구매 지연.
- [UO.BackNewbieAutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) — 자동 구매.
- [UO.BackNewbieAutoBuyLists](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) — 구매 규칙 목록.
- [UO.BackNewbieAutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) — 구매 규칙.
- [UO.BackNewbieAutoCloseDoorDelayMs](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) — 문 닫기 지연.
- [UO.BackNewbieAutoCloseDoors](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) — 지나간 문 자동 닫기.
- [UO.BackNewbieAutoLootBagSerial](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) — 전리품 대상 가방.
- [UO.BackNewbieAutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) — 전리품 획득 지연.
- [UO.BackNewbieAutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) — 자동 전리품 획득.
- [UO.BackNewbieAutoLootFromGround](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) — 바닥 물건 획득.
- [UO.BackNewbieAutoLootLists](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) — 전리품 규칙 목록.
- [UO.BackNewbieAutoLootRange](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) — 획득 반경.
- [UO.BackNewbieAutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) — 전리품 규칙.
- [UO.BackNewbieAutoNavigateAroundObstacles](KO-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) — Step 명령의 장애물 회피.
- [UO.BackNewbieAutoSellDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) — 자동 판매 지연.
- [UO.BackNewbieAutoSellEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) — 자동 판매.
- [UO.BackNewbieAutoSellLists](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) — 판매 규칙 목록.
- [UO.BackNewbieAutoSellRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) — 판매 규칙.
- [UO.BackNewbieObstacleLookAhead](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) — 경로 앞부분 확인.
- [UO.BackNewbieObstacleScanDistance](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) — 측면 우회 범위.
- [UO.BackNewbieViewRange](KO-UO-Topic-gameplay-settings#uobacknewbieviewrange) — 요청한 가시 거리.
- [UO.IgnoreDistanceCheck](KO-UO-Topic-gameplay-settings#uoignoredistancecheck) — 로컬 거리 검사 건너뛰기.
- [UO.IgnoreStaminaCheck](KO-UO-Topic-gameplay-settings#uoignorestaminacheck) — 로컬 기력 기준 건너뛰기.
- [UO.KeepGumpOpen](KO-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) — 게임 창 열린 상태 유지.
- [UO.YokoAutoloadFile](KO-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) — 시작 파일 선택.
- [UO.YokoCommandPrefix](KO-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) — 채팅 명령 접두사.
- [UO.YokoPauseScriptsOnDisconnect](KO-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) — 연결 끊김 후 일시 중지.
- [UO.YokoSingleProcedureExecution](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) — 단일 프로시저 시작 제한.
- [UO.YokoSingleProcedurePerFile](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) — 같은 파일의 프로시저 순차 실행.
