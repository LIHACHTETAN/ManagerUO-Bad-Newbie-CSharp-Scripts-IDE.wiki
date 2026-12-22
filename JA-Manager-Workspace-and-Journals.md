[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager：ウィンドウ、ログ、マップ

Manager と Full_Client はゲームセッションを共有します。ゲームウィンドウを閉じても終了しません。ウィンドウ、選択したパネル、フィルター、下書きは Game Manager に保存されます。下書きを復元しても自動送信されません。

ゲームチャットにはサーバーメッセージ、通常発言、叫び、パーティー、ギルド、同盟、ささやき、エモート、呪文、GM チャット、グローバルチャットが表示されます。表示する種類はチェックボックスで選べます。グローバルチャットにはチャンネルと送信者が表示されます。

スクリプトログは `UO.Print`、`UO.AddToSystemJournal`、`UO.AddToSystemJournalEx` を含む出力、デバッグ、実行エラーを表示します。キャラクターがオフラインでも、実行中のスクリプトセッションの出力を確認できます。未完成のコードの診断は IDE Problems に表示されます。

Manager のメッセージ欄で `/`、`\`、`|` を使うと、順にパーティー、ギルド、同盟に送信されます。たとえば `/2 こんにちは` はパーティーの 2 番目のメンバーに個別メッセージを送ります。選択したキャラクターがゲーム内にいるときに送信できます。

ログごとに保持する最新行数を指定します。例は 50 や 100 です。新しい行が古い行を置き換えます。0 は追加の削減を無効にし、安全上の上限はキャラクターごとに 2000 行です。全キャラクター表示も最新 N 行を表示しますが、各履歴は個別に保存します。設定は再起動後も保持され、ゲームの日誌消去コマンドは送信しません。

Manager のマップにはキャラクターごとの最新の死亡地点だけを表示します。次の死亡で以前の地点を置き換えます。プロファイル、レイヤーの切り替えや再起動で古いマーカーは復元されません。

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](JA-Home) · [C#](JA-CSharp-Language-Manual) · [UO API](JA-UO-API-by-Topic)

<a name="manager-bad-newbie-defaults"></a>
## BadNewbie パネル：独立した設定

BadNewbie パネルは Manager のサイドバーとワークスペースから開き、別ウィンドウにも移せます。選択したプロファイルには ViewRange、AutoCloseDoors、IgnoreStaminaCheck を含む 22 個の独立した設定があります。オフライン時やモジュール無効時も編集・保存できます。

これらは次回以降の実行用のエンジン既定値で、クライアントの GUI Profile とは別です。実行中のスクリプトは自分の値を保ちます。状態表示は即時適用か次回用の保存かを示します。リビジョンとウィンドウ間更新で古い画面による新しいデータや別プロファイルの上書きを防ぎます。

保存先は移動可能な `Game Manager/BadNewbie/<profileGuidN>.json` です。起動時に保存済みファイルがある場合だけ既定値を上書きし、ない場合はエンジン自身の既定値を維持します。[実行設定](JA-Script-Gameplay-Settings)も参照してください。
