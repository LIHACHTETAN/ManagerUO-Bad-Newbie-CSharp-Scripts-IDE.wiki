[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager：ウィンドウ、ログ、マップ

Manager、Full_Client、Client はゲームセッションを共有します。ゲームウィンドウを閉じても終了しません。ウィンドウ、選択したパネル、フィルター、下書きは Game Manager に保存されます。下書きを復元しても自動送信されません。

ゲームチャットにはサーバーメッセージ、通常発言、叫び、パーティー、ギルド、同盟を種類別のチェックボックス付きで表示します。スクリプトログは出力、デバッグ、実行エラーをまとめ、UO.Print、UO.AddToSystemJournal、UO.AddToSystemJournalEx も表示します。編集中の未完成コードの診断は IDE Problems に残ります。

ログごとに保持する最新行数を指定します。例は 50 や 100 です。新しい行が古い行を置き換えます。0 は追加の削減を無効にし、安全上の上限はキャラクターごとに 2000 行です。全キャラクター表示も最新 N 行を表示しますが、各履歴は個別に保存します。設定は再起動後も保持され、ゲームの日誌消去コマンドは送信しません。

Manager のマップにはキャラクターごとの最新の死亡地点だけを表示します。次の死亡で以前の地点を置き換えます。プロファイル、レイヤーの切り替えや再起動で古いマーカーは復元されません。

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](JA-Home) · [C#](JA-CSharp-Language-Manual) · [UO API](JA-UO-API-by-Topic)
