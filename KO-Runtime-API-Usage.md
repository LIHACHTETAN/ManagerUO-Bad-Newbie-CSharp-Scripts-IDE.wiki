[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# 런타임의 실제 활용 API

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [API](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes)

- [UO.ActivateHandle](KO-UO-Topic-client-ui#uo-activatehandle)
- [UO.Alarm](KO-UO-Topic-sound-visual-environment#uo-alarm)
- [UO.CancelTarget](KO-UO-Topic-targeting#uo-canceltarget)
- [UO.Cast](KO-UO-Topic-magic#uo-cast)
- [UO.ClientRequestObjectTarget](KO-UO-Topic-targeting#uo-clientrequestobjecttarget)
- [UO.ClientTargetResponse](KO-UO-Topic-targeting#uo-clienttargetresponse)
- [UO.Exists](KO-UO-Topic-items#uo-exists)
- [UO.FindAnyType](KO-UO-Topic-search#uo-findanytype)
- [UO.GetGumpCount](KO-UO-Topic-gumps#uo-getgumpcount)
- [UO.GetX](KO-UO-Topic-world-geometry#uo-getx)
- [UO.GetY](KO-UO-Topic-world-geometry#uo-gety)
- [UO.GetZ](KO-UO-Topic-world-geometry-Part-2#uo-getz)
- [UO.Hide](KO-UO-Topic-client-ui#uo-hide)
- [UO.Info](KO-UO-Topic-diagnostics-introspection#uo-info)
- [UO.InfoGump](KO-UO-Topic-diagnostics-introspection#uo-infogump)
- [UO.InfoGumps](KO-UO-Topic-diagnostics-introspection#uo-infogumps)
- [UO.Move](KO-UO-Topic-movement#uo-move)
- [UO.Print](KO-UO-Topic-client-ui#uo-print)
- [UO.SetMulPath](KO-UO-Topic-profiles-configuration#uo-setmulpath)
- [UO.SetShowZ](KO-UO-Topic-client-ui#uo-setshowz)
- [UO.ShutdownWindows](KO-UO-Topic-conversion-compatibility#uo-shutdownwindows)
- [UO.TargetToObject](KO-UO-Topic-targeting#uo-targettoobject)
- [UO.Timer](KO-UO-Topic-scripts-runtime#uo-timer)
- [UO.UseObject](KO-UO-Topic-items-Part-2#uo-useobject)
- [UO.UseSkill](KO-UO-Topic-skills#uo-useskill)
- [UO.WaitForClientTargetResponse](KO-UO-Topic-targeting#uo-waitforclienttargetresponse)
- [UO.WaitForTarget](KO-UO-Topic-targeting#uo-waitfortarget)
- [UO.WaitTargetObject](KO-UO-Topic-targeting#uo-waittargetobject)
- [UO.X](KO-UO-Topic-world-geometry-Part-2#uo-x)
- [UO.Y](KO-UO-Topic-world-geometry-Part-2#uo-y)
- [UO.Z](KO-UO-Topic-world-geometry-Part-2#uo-z)
<!-- GAMEPLAY-API -->

## 실행 상태와 게임 설정

- [UO.AutoloadFile](KO-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — 시작 파일 선택.
- [UO.AutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — 자동 구매 지연.
- [UO.AutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — 자동 구매.
- [UO.AutoBuyLists](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — 구매 규칙 목록.
- [UO.AutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — 구매 규칙.
- [UO.AutoCloseDoorDelayMs](KO-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — 문 닫기 지연.
- [UO.AutoCloseDoors](KO-UO-Topic-gameplay-settings#uo-autoclosedoors) — 지나간 문 자동 닫기.
- [UO.AutoLootBagSerial](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — 전리품 대상 가방.
- [UO.AutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — 전리품 획득 지연.
- [UO.AutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — 자동 전리품 획득.
- [UO.AutoLootFromGround](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — 바닥 물건 획득.
- [UO.AutoLootLists](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — 전리품 규칙 목록.
- [UO.AutoLootRange](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — 획득 반경.
- [UO.AutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — 전리품 규칙.
- [UO.AutoNavigateAroundObstacles](KO-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — Step 명령의 장애물 회피.
- [UO.AutoSellDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — 자동 판매 지연.
- [UO.AutoSellEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — 자동 판매.
- [UO.AutoSellLists](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — 판매 규칙 목록.
- [UO.AutoSellRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — 판매 규칙.
- [UO.ObstacleLookAhead](KO-UO-Topic-gameplay-settings#uo-obstaclelookahead) — 경로 앞부분 확인.
- [UO.ObstacleScanDistance](KO-UO-Topic-gameplay-settings#uo-obstaclescandistance) — 측면 우회 범위.
- [UO.ViewRange](KO-UO-Topic-gameplay-settings#uo-viewrange) — 요청한 가시 거리.
- [UO.IgnoreDistanceCheck](KO-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — 로컬 거리 검사 건너뛰기.
- [UO.IgnoreStaminaCheck](KO-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — 로컬 기력 기준 건너뛰기.
- [UO.KeepGumpOpen](KO-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — 게임 창 열린 상태 유지.- [UO.CommandPrefix](KO-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — 채팅 명령 접두사.
- [UO.PauseScriptsOnDisconnect](KO-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — 연결 끊김 후 일시 중지.
- [UO.SingleProcedureExecution](KO-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — 단일 프로시저 시작 제한.
- [UO.SingleProcedurePerFile](KO-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — 같은 파일의 프로시저 순차 실행.
