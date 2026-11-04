[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# 運轉時的實際使用API

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [API](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes)

- [UO.ActivateHandle](ZH-TW-UO-Topic-client-ui#uoactivatehandle)
- [UO.Alarm](ZH-TW-UO-Topic-sound-visual-environment#uoalarm)
- [UO.CancelTarget](ZH-TW-UO-Topic-targeting#uocanceltarget)
- [UO.Cast](ZH-TW-UO-Topic-magic#uocast-1)
- [UO.ClientRequestObjectTarget](ZH-TW-UO-Topic-targeting#uoclientrequestobjecttarget)
- [UO.ClientTargetResponse](ZH-TW-UO-Topic-targeting#uoclienttargetresponse)
- [UO.Exists](ZH-TW-UO-Topic-items#uoexists)
- [UO.FindAnyType](ZH-TW-UO-Topic-search#uofindanytype)
- [UO.GetGumpCount](ZH-TW-UO-Topic-gumps#uogetgumpcount)
- [UO.GetX](ZH-TW-UO-Topic-world-geometry#uogetx)
- [UO.GetY](ZH-TW-UO-Topic-world-geometry#uogety)
- [UO.GetZ](ZH-TW-UO-Topic-world-geometry-Part-2#uogetz)
- [UO.Hide](ZH-TW-UO-Topic-client-ui#uohide)
- [UO.Info](ZH-TW-UO-Topic-diagnostics-introspection#uoinfo)
- [UO.InfoGump](ZH-TW-UO-Topic-diagnostics-introspection#uoinfogump-1)
- [UO.InfoGumps](ZH-TW-UO-Topic-diagnostics-introspection#uoinfogumps)
- [UO.Move](ZH-TW-UO-Topic-movement#uomove)
- [UO.NewMoveXY](ZH-TW-UO-Topic-movement-Part-2#uonewmovexy)
- [UO.Print](ZH-TW-UO-Topic-client-ui#uoprint-1)
- [UO.SetMulPath](ZH-TW-UO-Topic-profiles-configuration#uosetmulpath)
- [UO.SetShowZ](ZH-TW-UO-Topic-client-ui#uosetshowz)
- [UO.ShutdownWindows](ZH-TW-UO-Topic-conversion-compatibility#uoshutdownwindows)
- [UO.TargetToObject](ZH-TW-UO-Topic-targeting#uotargettoobject)
- [UO.Timer](ZH-TW-UO-Topic-scripts-runtime#uotimer)
- [UO.UseObject](ZH-TW-UO-Topic-items-Part-2#uouseobject)
- [UO.UseSkill](ZH-TW-UO-Topic-skills#uouseskill-1)
- [UO.WaitForClientTargetResponse](ZH-TW-UO-Topic-targeting#uowaitforclienttargetresponse)
- [UO.WaitForTarget](ZH-TW-UO-Topic-targeting#uowaitfortarget)
- [UO.WaitTargetObject](ZH-TW-UO-Topic-targeting#uowaittargetobject-1)
- [UO.X](ZH-TW-UO-Topic-world-geometry-Part-2#uox)
- [UO.Y](ZH-TW-UO-Topic-world-geometry-Part-2#uoy)
- [UO.Z](ZH-TW-UO-Topic-world-geometry-Part-2#uoz)
<!-- GAMEPLAY-API -->

## 執行狀態與遊戲設定

- [UO.AutoloadFile](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) — 啟動檔選擇.
- [UO.BackNewbieAutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) — 自動購買延遲.
- [UO.BackNewbieAutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) — 自動購買.
- [UO.BackNewbieAutoBuyLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) — 購買規則清單.
- [UO.BackNewbieAutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) — 購買規則.
- [UO.BackNewbieAutoCloseDoorDelayMs](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) — 關門延遲.
- [UO.BackNewbieAutoCloseDoors](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) — 通過後自動關門.
- [UO.BackNewbieAutoLootBagSerial](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) — 戰利品目標背包.
- [UO.BackNewbieAutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) — 拾取延遲.
- [UO.BackNewbieAutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) — 自動拾取戰利品.
- [UO.BackNewbieAutoLootFromGround](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) — 拾取地面物品.
- [UO.BackNewbieAutoLootLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) — 戰利品規則清單.
- [UO.BackNewbieAutoLootRange](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) — 拾取半徑.
- [UO.BackNewbieAutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) — 戰利品規則.
- [UO.BackNewbieAutoNavigateAroundObstacles](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) — Step 指令的避障.
- [UO.BackNewbieAutoSellDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) — 自動出售延遲.
- [UO.BackNewbieAutoSellEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) — 自動出售.
- [UO.BackNewbieAutoSellLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) — 出售規則清單.
- [UO.BackNewbieAutoSellRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) — 出售規則.
- [UO.BackNewbieObstacleLookAhead](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) — 路線前方檢查.
- [UO.BackNewbieObstacleScanDistance](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) — 側向繞行範圍.
- [UO.BackNewbieViewRange](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieviewrange) — 請求的可視距離.
- [UO.IgnoreDistanceCheck](ZH-TW-UO-Topic-gameplay-settings#uoignoredistancecheck) — 略過本機距離檢查.
- [UO.IgnoreStaminaCheck](ZH-TW-UO-Topic-gameplay-settings#uoignorestaminacheck) — 略過本機體力門檻.
- [UO.KeepGumpOpen](ZH-TW-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) — 保持遊戲視窗開啟.
- [UO.YokoAutoloadFile](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) — 啟動檔選擇.
- [UO.YokoCommandPrefix](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) — 聊天指令前綴.
- [UO.YokoPauseScriptsOnDisconnect](ZH-TW-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) — 斷線後暫停.
- [UO.YokoSingleProcedureExecution](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) — 單一程序准入.
- [UO.YokoSingleProcedurePerFile](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) — 同一檔案程序依序執行.
