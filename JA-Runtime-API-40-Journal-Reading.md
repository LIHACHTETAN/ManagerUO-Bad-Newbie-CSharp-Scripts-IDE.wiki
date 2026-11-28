[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# ランタイム API - ログの読み取り

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](JA-UO-Topic-journal#uo-addtojournal)

[Journal](JA-UO-Topic-journal)

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。


<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](JA-UO-Topic-journal#uo-addtosystemjournal)

[Journal](JA-UO-Topic-journal)

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。


<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](JA-UO-Topic-journal#uo-addtosystemjournalex)

[Journal](JA-UO-Topic-journal)

指定されたデザインのおおよその表示を含むローカル ラインをゲーム ウィンドウとログに出力します。スクリプト診断メッセージを区別できるようにするのに役立ちます。


<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](JA-UO-Topic-journal#uo-changejournallength)

[Journal](JA-UO-Topic-journal)

保持されるクライアント ログ履歴の制限を変更します。


<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](JA-UO-Topic-journal#uo-clearjournal)

[Journal](JA-UO-Topic-journal)

共有ローカルログから行を削除します。


<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](JA-UO-Topic-journal#uo-clearsystemjournal)

[Journal](JA-UO-Topic-journal)

著者名 System の行を削除します。


<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](JA-UO-Topic-client-ui#uo-clientprint)

[Client UI](JA-UO-Topic-client-ui)

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。


<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](JA-UO-Topic-client-ui#uo-colorprint)

[Client UI](JA-UO-Topic-client-ui)

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。


<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](JA-UO-Topic-client-ui#uo-consoleprint)

[Client UI](JA-UO-Topic-client-ui)

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。


<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](JA-UO-Topic-journal#uo-deletejournal)

[Journal](JA-UO-Topic-journal)

共有ローカルログから行を削除します。


<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](JA-UO-Topic-gumps#uo-getgumptextlines)

[Gump ウィンドウ](JA-UO-Topic-gumps)

ラベル、HTML、入力フィールド、およびサーバー ガンプ スイッチのラベル​​の空でないテキストを返します。


<a id="api-uo-getjournal"></a>
### [UO.GetJournal](JA-UO-Topic-journal#uo-getjournal)

[Journal](JA-UO-Topic-journal)

現在のインデックスにある行のテキストを読み取り、GetFoundedText/Line* のそのエントリを選択します。


<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](JA-UO-Topic-journal#uo-getjournalcolor)

[Journal](JA-UO-Topic-journal)

選択したエントリを変更せずに、現在のインデックスにある行の hue フィールドを読み取ります。


<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](JA-UO-Topic-journal#uo-getjournalserial)

[Journal](JA-UO-Topic-journal)

選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。


<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](JA-UO-Topic-speech-chat#uo-globalchatactivechannel)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

ChatManager.CurrentChannelName を読み取ります。


<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](JA-UO-Topic-speech-chat#uo-globalchatchannelslist)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。


<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](JA-UO-Topic-speech-chat#uo-globalchatjoinchannel)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

グローバル チャット チャネルへの参加を要求します。


<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](JA-UO-Topic-speech-chat#uo-globalchatleavechannel)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

グローバル チャット チャネルからの退出を要求します。


<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](JA-UO-Topic-speech-chat#uo-globalchatsendmsg)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

グローバル チャットにメッセージを送信します。


<a id="api-uo-highjournal"></a>
### [UO.HighJournal](JA-UO-Topic-journal#uo-highjournal)

[Journal](JA-UO-Topic-journal)

利用可能な最大のログ インデックスを返します。


<a id="api-uo-injournal"></a>
### [UO.InJournal](JA-UO-Topic-journal#uo-injournal)

[Journal](JA-UO-Topic-journal)

ローカル ログでメッセージを検索し、見つかったレコードをそのフィールドとともに保存します。


<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](JA-UO-Topic-journal#uo-injournalbetweentimes)

[Journal](JA-UO-Topic-journal)

2 つの実行タイムスタンプ間の文字列を検索し、一致する最新のエントリを保存します。


<a id="api-uo-journal"></a>
### [UO.Journal](JA-UO-Topic-journal#uo-journal)

[Journal](JA-UO-Topic-journal)

現在のインデックスにある行のテキストを読み取り、GetFoundedText/Line* のそのエントリを選択します。


<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](JA-UO-Topic-journal#uo-journalcolor)

[Journal](JA-UO-Topic-journal)

選択したエントリを変更せずに、現在のインデックスにある行の hue フィールドを読み取ります。


<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](JA-UO-Topic-journal#uo-journalserial)

[Journal](JA-UO-Topic-journal)

選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。


<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](JA-UO-Topic-journal#uo-journaltimer)

[Journal](JA-UO-Topic-journal)

選択したエントリを変更せずに、現在のインデックスにある行のタイムスタンプ フィールドを読み取ります。


<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](JA-UO-Topic-journal#uo-lastjournalmessage)

[Journal](JA-UO-Topic-journal)

最新のローカル ログ エントリのテキストを読み取ります。


<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](JA-UO-Topic-journal#uo-lastmessage)

[Journal](JA-UO-Topic-journal)

最新のローカル ログ エントリのテキストを読み取ります。


<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](JA-UO-Topic-journal#uo-linetextcolor)

[Journal](JA-UO-Topic-journal)

選択したログ エントリの数値の色を返します。


<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](JA-UO-Topic-journal#uo-linetextfont)

[Journal](JA-UO-Topic-journal)

選択したログ エントリのフォントを返します。


<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](JA-UO-Topic-journal#uo-lowjournal)

[Journal](JA-UO-Topic-journal)

利用可能な最小のログ インデックスを返します。


<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](JA-UO-Topic-party#uo-partyprivatemessageto)

[パーティー](JA-UO-Topic-party)

グループメンバーにプライベートメッセージを送信します。


<a id="api-uo-print"></a>
### [UO.Print](JA-UO-Topic-client-ui#uo-print)

[Client UI](JA-UO-Topic-client-ui)

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。


<a id="api-uo-sayu"></a>
### [UO.SayU](JA-UO-Topic-speech-chat#uo-sayu)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

キャラクターの通常の音声 (銀行家への住所やペットへのコマンドなど) をサーバーに送信します。


<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](JA-UO-Topic-client-ui#uo-serverprint)

[Client UI](JA-UO-Topic-client-ui)

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。


<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](JA-UO-Topic-journal#uo-setjournalline)

[Journal](JA-UO-Topic-journal)

行のテキストを変更します。別の 1 引数形式で検索の下限を指定します。


<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](JA-UO-Topic-client-ui#uo-showjournal)

[Client UI](JA-UO-Topic-client-ui)

ローカルクライアントのログウィンドウを開きます。


<a id="api-uo-textprint"></a>
### [UO.TextPrint](JA-UO-Topic-client-ui#uo-textprint)

[Client UI](JA-UO-Topic-client-ui)

ローカル テキスト ウィンドウに行を追加して開きます。


<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](JA-UO-Topic-speech-chat#uo-uoamessage)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

hue を UO.FontColor に設定して、ClassicUO でローカル メッセージを印刷します。インベントリ、ルートステータス、ステージ完了に関するスクリプト通知に適しています。


<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](JA-UO-Topic-speech-chat#uo-uosaycolor)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

キャラクターの通常の音声 (銀行家への住所やペットへのコマンドなど) をサーバーに送信します。


<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](JA-UO-Topic-journal-Part-2#uo-waitingforjournaltext)

[Journal](JA-UO-Topic-journal)

追加の比較モードとオプションのスキル/アイテムの起動を含むテキストが期待されます。


<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](JA-UO-Topic-journal-Part-2#uo-waitjournalline)

[Journal](JA-UO-Topic-journal)

ローカル ログ内の適切なメッセージを待ちます。


<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](JA-UO-Topic-journal-Part-2#uo-waitjournallinesystem)

[Journal](JA-UO-Topic-journal)

作成者 System の名前を含む適切なメッセージを待ちます。
