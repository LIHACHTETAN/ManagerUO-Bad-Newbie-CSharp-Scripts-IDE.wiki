[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# 運轉時的實際使用API

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [API](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes)

- [UO.ActivateHandle](ZH-TW-UO-Topic-client-ui#uo-activatehandle)
- [UO.Alarm](ZH-TW-UO-Topic-sound-visual-environment#uo-alarm)
- [UO.CancelTarget](ZH-TW-UO-Topic-targeting#uo-canceltarget)
- [UO.Cast](ZH-TW-UO-Topic-magic#uo-cast)
- [UO.ClientRequestObjectTarget](ZH-TW-UO-Topic-targeting#uo-clientrequestobjecttarget)
- [UO.ClientTargetResponse](ZH-TW-UO-Topic-targeting#uo-clienttargetresponse)
- [UO.Exists](ZH-TW-UO-Topic-items#uo-exists)
- [UO.FindAnyType](ZH-TW-UO-Topic-search#uo-findanytype)
- [UO.GetGumpCount](ZH-TW-UO-Topic-gumps#uo-getgumpcount)
- [UO.GetX](ZH-TW-UO-Topic-world-geometry#uo-getx)
- [UO.GetY](ZH-TW-UO-Topic-world-geometry#uo-gety)
- [UO.GetZ](ZH-TW-UO-Topic-world-geometry-Part-2#uo-getz)
- [UO.Hide](ZH-TW-UO-Topic-client-ui#uo-hide)
- [UO.Info](ZH-TW-UO-Topic-diagnostics-introspection#uo-info)
- [UO.InfoGump](ZH-TW-UO-Topic-diagnostics-introspection#uo-infogump)
- [UO.InfoGumps](ZH-TW-UO-Topic-diagnostics-introspection#uo-infogumps)
- [UO.Move](ZH-TW-UO-Topic-movement#uo-move)
- [UO.Print](ZH-TW-UO-Topic-client-ui#uo-print)
- [UO.SetMulPath](ZH-TW-UO-Topic-profiles-configuration#uo-setmulpath)
- [UO.SetShowZ](ZH-TW-UO-Topic-client-ui#uo-setshowz)
- [UO.ShutdownWindows](ZH-TW-UO-Topic-conversion-compatibility#uo-shutdownwindows)
- [UO.TargetToObject](ZH-TW-UO-Topic-targeting#uo-targettoobject)
- [UO.Timer](ZH-TW-UO-Topic-scripts-runtime#uo-timer)
- [UO.UseObject](ZH-TW-UO-Topic-items-Part-2#uo-useobject)
- [UO.UseSkill](ZH-TW-UO-Topic-skills#uo-useskill)
- [UO.WaitForClientTargetResponse](ZH-TW-UO-Topic-targeting#uo-waitforclienttargetresponse)
- [UO.WaitForTarget](ZH-TW-UO-Topic-targeting#uo-waitfortarget)
- [UO.WaitTargetObject](ZH-TW-UO-Topic-targeting#uo-waittargetobject)
- [UO.X](ZH-TW-UO-Topic-world-geometry-Part-2#uo-x)
- [UO.Y](ZH-TW-UO-Topic-world-geometry-Part-2#uo-y)
- [UO.Z](ZH-TW-UO-Topic-world-geometry-Part-2#uo-z)
<!-- GAMEPLAY-API -->

## 執行狀態與遊戲設定

- [UO.AutoloadFile](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — 啟動檔選擇.
- [UO.AutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — 自動購買延遲.
- [UO.AutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — 自動購買.
- [UO.AutoBuyLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — 購買規則清單.
- [UO.AutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — 購買規則.
- [UO.AutoCloseDoorDelayMs](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — 關門延遲.
- [UO.AutoCloseDoors](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoors) — 通過後自動關門.
- [UO.AutoLootBagSerial](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — 戰利品目標背包.
- [UO.AutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — 拾取延遲.
- [UO.AutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — 自動拾取戰利品.
- [UO.AutoLootFromGround](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — 拾取地面物品.
- [UO.AutoLootLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — 戰利品規則清單.
- [UO.AutoLootRange](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — 拾取半徑.
- [UO.AutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — 戰利品規則.
- [UO.AutoNavigateAroundObstacles](ZH-TW-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — Step 指令的避障.
- [UO.AutoSellDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — 自動出售延遲.
- [UO.AutoSellEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — 自動出售.
- [UO.AutoSellLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — 出售規則清單.
- [UO.AutoSellRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — 出售規則.
- [UO.ObstacleLookAhead](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclelookahead) — 路線前方檢查.
- [UO.ObstacleScanDistance](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclescandistance) — 側向繞行範圍.
- [UO.ViewRange](ZH-TW-UO-Topic-gameplay-settings#uo-viewrange) — 請求的可視距離.
- [UO.IgnoreDistanceCheck](ZH-TW-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — 略過本機距離檢查.
- [UO.IgnoreStaminaCheck](ZH-TW-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — 略過本機體力門檻.
- [UO.KeepGumpOpen](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — 保持遊戲視窗開啟.
- [UO.CommandPrefix](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — 聊天指令前綴.
- [UO.PauseScriptsOnDisconnect](ZH-TW-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — 斷線後暫停.
- [UO.SingleProcedureExecution](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — 單一程序准入.
- [UO.SingleProcedurePerFile](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — 同一檔案程序依序執行.
