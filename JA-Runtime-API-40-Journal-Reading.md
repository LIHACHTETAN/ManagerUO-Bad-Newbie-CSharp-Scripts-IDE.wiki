[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# ランタイム API - ログの読み取り

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](JA-UO-Topic-journal#uo-addtojournal)

[Journal](JA-UO-Topic-journal)

SystemMessage/クライアントブリッジ経由で送信されたテキストを印刷します。 ClassicUO では、リストされたコマンドは 1 つのクライアント ログを使用します。

<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](JA-UO-Topic-journal#uo-addtosystemjournal)

[Journal](JA-UO-Topic-journal)

SystemMessage/クライアントブリッジ経由で送信されたテキストを印刷します。 ClassicUO では、リストされたコマンドは 1 つのクライアント ログを使用します。

<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](JA-UO-Topic-journal#uo-addtosystemjournalex)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](JA-UO-Topic-journal#uo-changejournallength)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](JA-UO-Topic-journal#uo-clearjournal)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](JA-UO-Topic-journal#uo-clearsystemjournal)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](JA-UO-Topic-client-ui#uo-clientprint)

[Client UI](JA-UO-Topic-client-ui)

SystemMessage/クライアントブリッジ経由で送信されたテキストを印刷します。 ClassicUO では、リストされたコマンドは 1 つのクライアント ログを使用します。

<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](JA-UO-Topic-client-ui#uo-colorprint)

[Client UI](JA-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](JA-UO-Topic-client-ui#uo-consoleprint)

[Client UI](JA-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](JA-UO-Topic-journal#uo-deletejournal)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](JA-UO-Topic-gumps#uo-getgumptextlines)

[Gump ウィンドウ](JA-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getjournal"></a>
### [UO.GetJournal](JA-UO-Topic-journal#uo-getjournal)

[Journal](JA-UO-Topic-journal)

保存されたログ行のテキストを返します。インデックス 0 - 最新行、次に過去行。インデックスが使用できない場合は、空の文字列を返します。

<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](JA-UO-Topic-journal#uo-getjournalcolor)

[Journal](JA-UO-Topic-journal)

保存されたログ行の色をインデックスによって返します。 0 は最新のラインです。 GetJournal および GetJournalSerial と一緒に使用します。

<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](JA-UO-Topic-journal#uo-getjournalserial)

[Journal](JA-UO-Topic-journal)

インデックスによって serial ログ行ソースを返します。 0 は最新のラインです。これは送信者の serial であり、メッセージ インデックスではありません。

<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](JA-UO-Topic-speech-chat#uo-globalchatactivechannel)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](JA-UO-Topic-speech-chat#uo-globalchatchannelslist)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](JA-UO-Topic-speech-chat#uo-globalchatjoinchannel)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](JA-UO-Topic-speech-chat#uo-globalchatleavechannel)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](JA-UO-Topic-speech-chat#uo-globalchatsendmsg)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-highjournal"></a>
### [UO.HighJournal](JA-UO-Topic-journal#uo-highjournal)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-injournal"></a>
### [UO.InJournal](JA-UO-Topic-journal#uo-injournal)

[Journal](JA-UO-Topic-journal)

ランタイムによって設定されたジャーナル カーソルを尊重して、現在のインジェクション ジャーナルを最新の行から古い保持行に向かって検索します。デフォルトでは、部分文字列の一致は **大文字と小文字を区別します**。成功すると、ランタイムは、一致したジャーナル行と、`GetFoundedText*`、`FoundedParamId`、`Line*` アクセサーのゼロベースの一致した代替 ID を保存します。

<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](JA-UO-Topic-journal#uo-injournalbetweentimes)

[Journal](JA-UO-Topic-journal)

Converts the absolute `Now()` timestamps to the current journal time window and searches only entries in that interval. The order of `startTime` and `endTime` is normalized by the bridge. On success the matched line and matched pipe-alternative index are stored for `GetFoundedText*`, `FoundedParamId` and `Line*`.

<a id="api-uo-journal"></a>
### [UO.Journal](JA-UO-Topic-journal#uo-journal)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](JA-UO-Topic-journal#uo-journalcolor)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](JA-UO-Topic-journal#uo-journalserial)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](JA-UO-Topic-journal#uo-journaltimer)

[Journal](JA-UO-Topic-journal)

Returns the timestamp captured for the journal entry, converted to the same millisecond epoch used by global `Now()`. It does **not** return the age of the message.

<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](JA-UO-Topic-journal#uo-lastjournalmessage)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](JA-UO-Topic-journal#uo-lastmessage)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](JA-UO-Topic-journal#uo-linetextcolor)

[Journal](JA-UO-Topic-journal)

最後に見つかったログ エントリのテキストの色 (色合い) を返します。

<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](JA-UO-Topic-journal#uo-linetextfont)

[Journal](JA-UO-Topic-journal)

最後に見つかったログ エントリの ID フォントを返します。

<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](JA-UO-Topic-journal#uo-lowjournal)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](JA-UO-Topic-party#uo-partyprivatemessageto)

[パーティー](JA-UO-Topic-party)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-print"></a>
### [UO.Print](JA-UO-Topic-client-ui#uo-print)

[Client UI](JA-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-sayu"></a>
### [UO.SayU](JA-UO-Topic-speech-chat#uo-sayu)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](JA-UO-Topic-client-ui#uo-serverprint)

[Client UI](JA-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](JA-UO-Topic-journal#uo-setjournalline)

[Journal](JA-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](JA-UO-Topic-client-ui#uo-showjournal)

[Client UI](JA-UO-Topic-client-ui)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-textprint"></a>
### [UO.TextPrint](JA-UO-Topic-client-ui#uo-textprint)

[Client UI](JA-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](JA-UO-Topic-speech-chat#uo-uoamessage)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](JA-UO-Topic-speech-chat#uo-uosaycolor)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](JA-UO-Topic-journal-Part-2#uo-waitingforjournaltext)

[Journal](JA-UO-Topic-journal)

Scans retained journal entries whose `JournalTimer(index)` timestamp is at or after `startTime`, newest first, and waits up to `maxDelay` for a match. Pipe-separated alternatives are checked in order. A successful match stores both the journal line index and the zero-based alternative ID used by `GetFoundedText*`/`FoundedParamId`.

<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](JA-UO-Topic-journal-Part-2#uo-waitjournalline)

[Journal](JA-UO-Topic-journal)

タイムアウトが発生するまで、ログ内の一致を待ちます。最初の制限時間は通話中に固定され、投票中には変更されません。システム フォームはさらに、システム レコードをフィルタリングします。さらに読み取るには、見つかった文字列の結果を使用し、一致で待機が終了することを確認します。

<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](JA-UO-Topic-journal-Part-2#uo-waitjournallinesystem)

[Journal](JA-UO-Topic-journal)

タイムアウトが発生するまで、ログ内の一致を待ちます。最初の制限時間は通話中に固定され、投票中には変更されません。システム フォームはさらに、システム レコードをフィルタリングします。さらに読み取るには、見つかった文字列の結果を使用し、一致で待機が終了することを確認します。
