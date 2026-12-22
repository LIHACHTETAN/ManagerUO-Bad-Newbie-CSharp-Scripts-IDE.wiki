[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# ランタイムの実用化 API

[ホーム](JA-Home) · [C#](JA-CSharp-Language-Manual) ​​· [IDE](JA-CSharp-IDE) · [API](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes)

- [UO.ActivateHandle](JA-UO-Topic-client-ui#uo-activatehandle)
- [UO.Alarm](JA-UO-Topic-sound-visual-environment#uo-alarm)
- [UO.CancelTarget](JA-UO-Topic-targeting#uo-canceltarget)
- [UO.Cast](JA-UO-Topic-magic#uo-cast)
- [UO.ClientRequestObjectTarget](JA-UO-Topic-targeting#uo-clientrequestobjecttarget)
- [UO.ClientTargetResponse](JA-UO-Topic-targeting#uo-clienttargetresponse)
- [UO.Exists](JA-UO-Topic-items#uo-exists)
- [UO.FindAnyType](JA-UO-Topic-search#uo-findanytype)
- [UO.GetGumpCount](JA-UO-Topic-gumps#uo-getgumpcount)
- [UO.GetX](JA-UO-Topic-world-geometry#uo-getx)
- [UO.GetY](JA-UO-Topic-world-geometry#uo-gety)
- [UO.GetZ](JA-UO-Topic-world-geometry-Part-2#uo-getz)
- [UO.Hide](JA-UO-Topic-client-ui#uo-hide)
- [UO.Info](JA-UO-Topic-diagnostics-introspection#uo-info)
- [UO.InfoGump](JA-UO-Topic-diagnostics-introspection#uo-infogump)
- [UO.InfoGumps](JA-UO-Topic-diagnostics-introspection#uo-infogumps)
- [UO.Move](JA-UO-Topic-movement#uo-move)
- [UO.Print](JA-UO-Topic-client-ui#uo-print)
- [UO.SetMulPath](JA-UO-Topic-profiles-configuration#uo-setmulpath)
- [UO.SetShowZ](JA-UO-Topic-client-ui#uo-setshowz)
- [UO.ShutdownWindows](JA-UO-Topic-conversion-compatibility#uo-shutdownwindows)
- [UO.TargetToObject](JA-UO-Topic-targeting#uo-targettoobject)
- [UO.Timer](JA-UO-Topic-scripts-runtime#uo-timer)
- [UO.UseObject](JA-UO-Topic-items-Part-2#uo-useobject)
- [UO.UseSkill](JA-UO-Topic-skills#uo-useskill)
- [UO.WaitForClientTargetResponse](JA-UO-Topic-targeting#uo-waitforclienttargetresponse)
- [UO.WaitForTarget](JA-UO-Topic-targeting#uo-waitfortarget)
- [UO.WaitTargetObject](JA-UO-Topic-targeting#uo-waittargetobject)
- [UO.X](JA-UO-Topic-world-geometry-Part-2#uo-x)
- [UO.Y](JA-UO-Topic-world-geometry-Part-2#uo-y)
- [UO.Z](JA-UO-Topic-world-geometry-Part-2#uo-z)
<!-- GAMEPLAY-API -->

## 実行状態とゲーム設定

- [UO.AutoloadFile](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — 起動ファイルの選択.
- [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — 自動購入の遅延.
- [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — 自動購入.
- [UO.AutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — 購入ルールのリスト.
- [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — 購入ルール.
- [UO.AutoCloseDoorDelayMs](JA-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — 扉を閉じるまでの遅延.
- [UO.AutoCloseDoors](JA-UO-Topic-gameplay-settings#uo-autoclosedoors) — 通過後に扉を閉じる設定.
- [UO.AutoLootBagSerial](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — 戦利品の格納バッグ.
- [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — 戦利品取得の遅延.
- [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — 戦利品の自動取得.
- [UO.AutoLootFromGround](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — 地面からの取得.
- [UO.AutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — 戦利品ルールのリスト.
- [UO.AutoLootRange](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — 取得半径.
- [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — 戦利品ルール.
- [UO.AutoNavigateAroundObstacles](JA-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — Step コマンドの障害物回避.
- [UO.AutoSellDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — 自動売却の遅延.
- [UO.AutoSellEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — 自動売却.
- [UO.AutoSellLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — 売却ルールのリスト.
- [UO.AutoSellRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — 売却ルール.
- [UO.ObstacleLookAhead](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead) — 経路の先読み.
- [UO.ObstacleScanDistance](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance) — 横方向の迂回範囲.
- [UO.ViewRange](JA-UO-Topic-gameplay-settings#uo-viewrange) — 要求する可視距離.
- [UO.IgnoreDistanceCheck](JA-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — ローカル距離確認の省略.
- [UO.IgnoreStaminaCheck](JA-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — ローカルスタミナ閾値の省略.
- [UO.KeepGumpOpen](JA-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — ゲームウィンドウの表示維持.
- [UO.CommandPrefix](JA-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — チャットコマンドの接頭辞.
- [UO.PauseScriptsOnDisconnect](JA-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — 切断後の一時停止.
- [UO.SingleProcedureExecution](JA-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — 単一プロシージャの受付.
- [UO.SingleProcedurePerFile](JA-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — 同じファイルのプロシージャの直列実行.
