[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager：ウィンドウ、ログ、マップ

Manager、Full_Client、Client は、選択したプロファイルの現在のゲームセッションを使います。ゲームウィンドウを閉じても終了しません。ウィンドウ、選択したパネル、フィルター、下書きは Game Manager に保存されます。下書きを復元しても自動送信されません。

ゲームチャットにはサーバーメッセージ、通常発言、叫び、パーティー、ギルド、同盟を種類別のチェックボックス付きで表示します。スクリプトログは出力、デバッグ、実行エラーをまとめ、UO.Print、UO.AddToSystemJournal、UO.AddToSystemJournalEx も表示します。編集中の未完成コードの診断は IDE Problems に残ります。

ログごとに保持する最新行数を指定します。例は 50 や 100 です。新しい行が古い行を置き換えます。0 は追加の削減を無効にし、安全上の上限はキャラクターごとに 2000 行です。全キャラクター表示も最新 N 行を表示しますが、各履歴は個別に保存します。設定は再起動後も保持され、ゲームの日誌消去コマンドは送信しません。

Manager のマップにはキャラクターごとの最新の死亡地点だけを表示します。次の死亡で以前の地点を置き換えます。プロファイル、レイヤーの切り替えや再起動で古いマーカーは復元されません。

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](JA-Home) · [C#](JA-CSharp-Language-Manual) · [UO API](JA-UO-API-by-Topic)

<a name="manager-bad-newbie-defaults"></a>
## Bad Newbie パネル：独立した設定

Bad Newbie パネルは Manager のサイドバーとワークスペースから開き、別ウィンドウにも移せます。選択したプロファイルには ViewRange、AutoCloseDoors、IgnoreStaminaCheck を含む 22 個の独立した設定があります。オフライン時やモジュール無効時も編集・保存できます。

これらは次回以降の実行用のエンジン既定値で、クライアントの GUI Profile とは別です。実行中のスクリプトは自分の値を保ちます。状態表示は即時適用か次回用の保存かを示します。リビジョンとウィンドウ間更新で古い画面による新しいデータや別プロファイルの上書きを防ぎます。

保存先は移動可能な `Game Manager/Bad Newbie/<profileGuidN>.json` です。起動時に保存済みファイルがある場合だけ既定値を上書きし、ない場合はエンジン自身の既定値を維持します。[実行設定](JA-Script-Gameplay-Settings)も参照してください。

[ゲームセッションと再接続](JA-Sessions-and-Reconnect)
