[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# ランタイムの実用化 API

[ホーム](JA-Home) · [C#](JA-CSharp-Language-Manual) ​​· [IDE](JA-CSharp-IDE) · [API](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes)

- [UO.ActivateHandle](JA-UO-Topic-client-ui#uoactivatehandle)
- [UO.Alarm](JA-UO-Topic-sound-visual-environment#uoalarm)
- [UO.CancelTarget](JA-UO-Topic-targeting#uocanceltarget)
- [UO.Cast](JA-UO-Topic-magic#uocast-1)
- [UO.ClientRequestObjectTarget](JA-UO-Topic-targeting#uoclientrequestobjecttarget)
- [UO.ClientTargetResponse](JA-UO-Topic-targeting#uoclienttargetresponse)
- [UO.Exists](JA-UO-Topic-items#uoexists)
- [UO.FindAnyType](JA-UO-Topic-search#uofindanytype)
- [UO.GetGumpCount](JA-UO-Topic-gumps#uogetgumpcount)
- [UO.GetX](JA-UO-Topic-world-geometry#uogetx)
- [UO.GetY](JA-UO-Topic-world-geometry#uogety)
- [UO.GetZ](JA-UO-Topic-world-geometry-Part-2#uogetz)
- [UO.Hide](JA-UO-Topic-client-ui#uohide)
- [UO.Info](JA-UO-Topic-diagnostics-introspection#uoinfo)
- [UO.InfoGump](JA-UO-Topic-diagnostics-introspection#uoinfogump-1)
- [UO.InfoGumps](JA-UO-Topic-diagnostics-introspection#uoinfogumps)
- [UO.Move](JA-UO-Topic-movement#uomove)
- [UO.NewMoveXY](JA-UO-Topic-movement-Part-2#uonewmovexy)
- [UO.Print](JA-UO-Topic-client-ui#uoprint-1)
- [UO.SetMulPath](JA-UO-Topic-profiles-configuration#uosetmulpath)
- [UO.SetShowZ](JA-UO-Topic-client-ui#uosetshowz)
- [UO.ShutdownWindows](JA-UO-Topic-conversion-compatibility#uoshutdownwindows)
- [UO.TargetToObject](JA-UO-Topic-targeting#uotargettoobject)
- [UO.Timer](JA-UO-Topic-scripts-runtime#uotimer)
- [UO.UseObject](JA-UO-Topic-items-Part-2#uouseobject)
- [UO.UseSkill](JA-UO-Topic-skills#uouseskill-1)
- [UO.WaitForClientTargetResponse](JA-UO-Topic-targeting#uowaitforclienttargetresponse)
- [UO.WaitForTarget](JA-UO-Topic-targeting#uowaitfortarget)
- [UO.WaitTargetObject](JA-UO-Topic-targeting#uowaittargetobject-1)
- [UO.X](JA-UO-Topic-world-geometry-Part-2#uox)
- [UO.Y](JA-UO-Topic-world-geometry-Part-2#uoy)
- [UO.Z](JA-UO-Topic-world-geometry-Part-2#uoz)
<!-- GAMEPLAY-API -->

## 実行状態とゲーム設定

- [UO.AutoloadFile](JA-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) — 起動ファイルの選択.
- [UO.BackNewbieAutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) — 自動購入の遅延.
- [UO.BackNewbieAutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) — 自動購入.
- [UO.BackNewbieAutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) — 購入ルールのリスト.
- [UO.BackNewbieAutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) — 購入ルール.
- [UO.BackNewbieAutoCloseDoorDelayMs](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) — 扉を閉じるまでの遅延.
- [UO.BackNewbieAutoCloseDoors](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) — 通過後に扉を閉じる設定.
- [UO.BackNewbieAutoLootBagSerial](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) — 戦利品の格納バッグ.
- [UO.BackNewbieAutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) — 戦利品取得の遅延.
- [UO.BackNewbieAutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) — 戦利品の自動取得.
- [UO.BackNewbieAutoLootFromGround](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) — 地面からの取得.
- [UO.BackNewbieAutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) — 戦利品ルールのリスト.
- [UO.BackNewbieAutoLootRange](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) — 取得半径.
- [UO.BackNewbieAutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) — 戦利品ルール.
- [UO.BackNewbieAutoNavigateAroundObstacles](JA-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) — Step コマンドの障害物回避.
- [UO.BackNewbieAutoSellDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) — 自動売却の遅延.
- [UO.BackNewbieAutoSellEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) — 自動売却.
- [UO.BackNewbieAutoSellLists](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) — 売却ルールのリスト.
- [UO.BackNewbieAutoSellRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) — 売却ルール.
- [UO.BackNewbieObstacleLookAhead](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) — 経路の先読み.
- [UO.BackNewbieObstacleScanDistance](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) — 横方向の迂回範囲.
- [UO.BackNewbieViewRange](JA-UO-Topic-gameplay-settings#uobacknewbieviewrange) — 要求する可視距離.
- [UO.IgnoreDistanceCheck](JA-UO-Topic-gameplay-settings#uoignoredistancecheck) — ローカル距離確認の省略.
- [UO.IgnoreStaminaCheck](JA-UO-Topic-gameplay-settings#uoignorestaminacheck) — ローカルスタミナ閾値の省略.
- [UO.KeepGumpOpen](JA-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) — ゲームウィンドウの表示維持.
- [UO.YokoAutoloadFile](JA-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) — 起動ファイルの選択.
- [UO.YokoCommandPrefix](JA-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) — チャットコマンドの接頭辞.
- [UO.YokoPauseScriptsOnDisconnect](JA-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) — 切断後の一時停止.
- [UO.YokoSingleProcedureExecution](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) — 単一プロシージャの受付.
- [UO.YokoSingleProcedurePerFile](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) — 同じファイルのプロシージャの直列実行.
