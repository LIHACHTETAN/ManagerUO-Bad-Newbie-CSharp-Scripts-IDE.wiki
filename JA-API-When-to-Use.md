# UO コマンドの使いどころ

[Коли використовувати команди UO](API-When-to-Use) · [When to use UO commands](EN-API-When-to-Use) · [Когда использовать команды UO](RU-API-When-to-Use) · [Wann UO-Befehle sinnvoll sind](DE-API-When-to-Use) · [Quand utiliser les commandes UO](FR-API-When-to-Use) · [Quando usare i comandi UO](IT-API-When-to-Use) · [Cuándo usar los comandos UO](ES-API-When-to-Use) · [何時使用 UO 命令](ZH-TW-API-When-to-Use) · [UO コマンドの使いどころ](JA-API-When-to-Use) · [UO 명령을 쓰는 경우](KO-API-When-to-Use)

[A–Z](JA-Runtime-API-Alphabetical-Index)

## キャラクターとアイテム

| コマンド | 使う場面 |
| --- | --- |
| [UO.GetHP](JA-UO-Topic-character-Part-2#uo-gethp) · [UO.GetMaxHP](JA-UO-Topic-character-Part-2#uo-getmaxhp) | 回復や撤退の判断に、現在と最大の HP を設定したしきい値と比較します。 |
| [UO.FindType](JA-UO-Topic-search-Part-2#uo-findtype) · [UO.GetFoundItems](JA-UO-Topic-search-Part-2#uo-getfounditems) | 既知のアイテムの種類は FindType で探します。同じ検索の全結果が必要なら直後に GetFoundItems を使います。 |
| [UO.GetWorldItems](JA-UO-Topic-search-Part-2#uo-getworlditems) | 読み込み済みアイテムの絞り込んだ一覧が必要なら GetWorldItems を一度呼び、返された一覧を使います。 |

## 移動とターゲット

| コマンド | 使う場面 |
| --- | --- |
| [UO.MoveXY](JA-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](JA-UO-Topic-movement#uo-movexyz) | 既知の X/Y 座標には MoveXY を使います。階や高さを指定したい場合は MoveXYZ を使います。 |
| [UO.GetPathArray3D](JA-UO-Topic-movement#uo-getpatharray3d) | 歩数を比較するときや到達可能か調べるときは、キャラクターを動かさずに経路を計算します。 |
| [UO.Follow](JA-UO-Topic-movement#uo-follow) · [UO.FollowState](JA-API-UO-FollowState) · [UO.MoverStop](JA-UO-Topic-movement#uo-moverstop) | 他のコードを実行しながら移動するときは Follow を使います。FollowState で状態を確認し、MoverStop で停止できます。到着は座標から別途確認します。 |
| [UO.moveHiddenObstacleRadius](JA-API-UO-moveHiddenObstacleRadius) | サーバーが拒否した歩みの周囲で広い迂回が必要なら、移動前に半径を設定します。通常の壁や扉には既存の経路探索ルールが適用されます。 |
| [UO.WaitTargetObject](JA-UO-Topic-targeting#uo-waittargetobject) · [UO.CancelTarget](JA-UO-Topic-targeting#uo-canceltarget) | WaitTargetObject で次の動作の対象を準備します。動作の完了や中止後にカーソルが残っていたら CancelTarget で解除します。 |

## メッセージ・ウィンドウ・セッション

| コマンド | 使う場面 |
| --- | --- |
| [UO.Print](JA-UO-Topic-client-ui#uo-print) · [UO.CharPrint](JA-UO-Topic-client-ui#uo-charprint) · [UO.UOSay](JA-UO-Topic-speech-chat#uo-uosay) | スクリプトの状況をゲーム画面の左下とジャーナルに出すには `Print` を使います。表示中の対象の上に文字を出すには `CharPrint` を使います。`UOSay` は発言をゲームサーバーに送信します。 |
| [UO.WaitJournalLine](JA-UO-Topic-journal-Part-2#uo-waitjournalline) · [UO.WaitJournalLineSystem](JA-UO-Topic-journal-Part-2#uo-waitjournallinesystem) | 操作に対応する行がジャーナルに出る場合、操作の前に開始時刻を控え、`WaitJournalLine` を使います。システム行だけを検索する場合は `WaitJournalLineSystem` を使います。正の値をミリ秒で指定すると待ち時間に上限を設けられ、0 は無期限です。 |
| [UO.Info](JA-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](JA-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.InfoTile](JA-UO-Topic-diagnostics-introspection#uo-infotile) | アイテムやキャラクターの詳細は `Info`、色相は `InfoColor`、マップのマスは `InfoTile` を使います。グラフィカルクライアントで引数を省略すると対象を選択できます。スクリプトでは既知のシリアル番号や座標を渡し、戻り値の文字列を使います。 |
| [UO.WaitForTarget](JA-UO-Topic-targeting#uo-waitfortarget) · [UO.CancelTarget](JA-UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](JA-UO-Topic-targeting#uo-cancelwaittarget) | 操作でターゲットカーソルを要求したら、`WaitForTarget` にミリ秒単位の上限を渡し、結果を確認してから選択します。操作後もカーソルが残る場合、`CancelTarget` はカーソルを閉じてキューを消去します。`CancelWaitTarget` はキューだけを消去します。 |
| [UO.WaitMenu](JA-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.CancelMenu](JA-UO-Topic-menus-context-menus#uo-cancelmenu) | 従来型のメニューで項目を選ぶには、開く前に `WaitMenu` へメニュー名と選択肢の文字列を登録して自動応答を準備します。応答が不要になったら `CancelMenu` で登録を取り消します。 |
| [UO.GetGumpsCount](JA-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](JA-UO-Topic-gumps#uo-getgumpinfo) · [UO.NumGumpButton](JA-UO-Topic-gumps#uo-numgumpbutton) | ガンプが開いたら `GetGumpsCount` でウィンドウ数を取得し、`GetGumpInfo` で該当するウィンドウを特定します。現在のインデックスとボタン ID を `NumGumpButton` に渡します。開いているウィンドウが変わったら、インデックスを調べ直します。 |
| [UO.Connect](JA-UO-Topic-client-connection#uo-connect) · [UO.Connected](JA-UO-Topic-client-connection#uo-connected) · [UO.Disconnect](JA-UO-Topic-client-connection#uo-disconnect) | 手動ログインを要求するには `Connect` を使います。要求後にログインが進むため、ゲーム内の操作前に `Connected` を確認します。`Disconnect` はゲーム接続を切断します。自動再接続が有効な場合は、再び接続することがあります。 |
| [UO.SetARStatus](JA-UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetPauseScriptOnDisconnectStatus](JA-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) | 自動再接続を許可するには `SetARStatus(1)` を使います。切断中にスクリプトを一時停止するには、`SetPauseScriptOnDisconnectStatus(1)` も設定します。再接続と一時停止は個別の設定です。 |
| [UO.StartScript](JA-UO-Topic-scripts-runtime#uo-startscript) · [UO.GetScriptsList](JA-UO-Topic-scripts-runtime#uo-getscriptslist) · [UO.GetScriptState](JA-UO-Topic-scripts-runtime#uo-getscriptstate) | 保存済みのファイルをパスで起動するには `StartScript` を使います。`0xFFFF` は起動失敗です。成功時はスクリプトの件数が返るので、`GetScriptState` に渡す現在のインデックスは `GetScriptsList` で取得します。 |
| [UO.SetGlobalShared](JA-API-UO-SetGlobalShared) · [UO.GetGlobalShared](JA-API-UO-GetGlobalShared) | 同じストアを使うプロファイル間で少量の状態を共有するには、`SetGlobalShared` で書き込み、`GetGlobalShared` で読み取ります。キーが存在しない場合は `N/A` が返ります。値が変わったときに書き込めば、ファイルへの繰り返し書き込みを減らせます。 |
