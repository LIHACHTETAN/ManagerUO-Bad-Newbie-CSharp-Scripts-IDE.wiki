[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# 運行時API - 讀取日誌

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](ZH-TW-UO-Topic-journal#uo-addtojournal)

[Journal](ZH-TW-UO-Topic-journal)

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。


<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](ZH-TW-UO-Topic-journal#uo-addtosystemjournal)

[Journal](ZH-TW-UO-Topic-journal)

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。


<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](ZH-TW-UO-Topic-journal#uo-addtosystemjournalex)

[Journal](ZH-TW-UO-Topic-journal)

將本機行輸出到遊戲視窗並記錄指定設計的近似顯示。對於可區分的腳本診斷訊息很有用。


<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](ZH-TW-UO-Topic-journal#uo-changejournallength)

[Journal](ZH-TW-UO-Topic-journal)

變更保留的客戶端日誌歷史記錄限制。


<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](ZH-TW-UO-Topic-journal#uo-clearjournal)

[Journal](ZH-TW-UO-Topic-journal)

從共用本機日誌中刪除行。


<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](ZH-TW-UO-Topic-journal#uo-clearsystemjournal)

[Journal](ZH-TW-UO-Topic-journal)

刪除帶有作者姓名 System 的行。


<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](ZH-TW-UO-Topic-client-ui#uo-clientprint)

[Client UI](ZH-TW-UO-Topic-client-ui)

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。


<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](ZH-TW-UO-Topic-client-ui#uo-colorprint)

[Client UI](ZH-TW-UO-Topic-client-ui)

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。


<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](ZH-TW-UO-Topic-client-ui#uo-consoleprint)

[Client UI](ZH-TW-UO-Topic-client-ui)

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。


<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](ZH-TW-UO-Topic-journal#uo-deletejournal)

[Journal](ZH-TW-UO-Topic-journal)

從共用本機日誌中刪除行。


<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](ZH-TW-UO-Topic-gumps#uo-getgumptextlines)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

傳回標籤、HTML、輸入欄位和伺服器口訣開關標籤的非空文字。


<a id="api-uo-getjournal"></a>
### [UO.GetJournal](ZH-TW-UO-Topic-journal#uo-getjournal)

[Journal](ZH-TW-UO-Topic-journal)

讀取目前索引處的行文本，並為 GetFoundedText/Line* 選擇該條目。


<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](ZH-TW-UO-Topic-journal#uo-getjournalcolor)

[Journal](ZH-TW-UO-Topic-journal)

讀取目前索引處行的 hue 字段，而不更改所選條目。


<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](ZH-TW-UO-Topic-journal#uo-getjournalserial)

[Journal](ZH-TW-UO-Topic-journal)

讀取目前索引處行的 serial 字段，而不更改所選條目。


<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](ZH-TW-UO-Topic-speech-chat#uo-globalchatactivechannel)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

讀取ChatManager.CurrentChannelName。


<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](ZH-TW-UO-Topic-speech-chat#uo-globalchatchannelslist)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

Bridge 回傳ChatManager.Channels.Keys.OrderBy(name => name)。


<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](ZH-TW-UO-Topic-speech-chat#uo-globalchatjoinchannel)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

請求進入全球聊天頻道。


<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](ZH-TW-UO-Topic-speech-chat#uo-globalchatleavechannel)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

請求離開全球聊天頻道。


<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](ZH-TW-UO-Topic-speech-chat#uo-globalchatsendmsg)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

向全域聊天發送訊息。


<a id="api-uo-highjournal"></a>
### [UO.HighJournal](ZH-TW-UO-Topic-journal#uo-highjournal)

[Journal](ZH-TW-UO-Topic-journal)

傳回最大可用日誌索引。


<a id="api-uo-injournal"></a>
### [UO.InJournal](ZH-TW-UO-Topic-journal#uo-injournal)

[Journal](ZH-TW-UO-Topic-journal)

在本機日誌中搜尋訊息並儲存找到的記錄及其欄位。


<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](ZH-TW-UO-Topic-journal#uo-injournalbetweentimes)

[Journal](ZH-TW-UO-Topic-journal)

搜尋兩個執行時間戳之間的字串並儲存最新的匹配條目。


<a id="api-uo-journal"></a>
### [UO.Journal](ZH-TW-UO-Topic-journal#uo-journal)

[Journal](ZH-TW-UO-Topic-journal)

讀取目前索引處的行文本，並為 GetFoundedText/Line* 選擇該條目。


<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](ZH-TW-UO-Topic-journal#uo-journalcolor)

[Journal](ZH-TW-UO-Topic-journal)

讀取目前索引處行的 hue 字段，而不更改所選條目。


<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](ZH-TW-UO-Topic-journal#uo-journalserial)

[Journal](ZH-TW-UO-Topic-journal)

讀取目前索引處行的 serial 字段，而不更改所選條目。


<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](ZH-TW-UO-Topic-journal#uo-journaltimer)

[Journal](ZH-TW-UO-Topic-journal)

讀取目前索引處的行的時間戳字段，而不更改所選條目。


<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](ZH-TW-UO-Topic-journal#uo-lastjournalmessage)

[Journal](ZH-TW-UO-Topic-journal)

讀取最新本機日誌條目的文字。


<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](ZH-TW-UO-Topic-journal#uo-lastmessage)

[Journal](ZH-TW-UO-Topic-journal)

讀取最新本機日誌條目的文字。


<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](ZH-TW-UO-Topic-journal#uo-linetextcolor)

[Journal](ZH-TW-UO-Topic-journal)

傳回所選日誌條目的數字顏色。


<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](ZH-TW-UO-Topic-journal#uo-linetextfont)

[Journal](ZH-TW-UO-Topic-journal)

傳回所選日誌條目的字型。


<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](ZH-TW-UO-Topic-journal#uo-lowjournal)

[Journal](ZH-TW-UO-Topic-journal)

傳回最小可用日誌索引。


<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](ZH-TW-UO-Topic-party#uo-partyprivatemessageto)

[隊伍](ZH-TW-UO-Topic-party)

向群組成員發送私人訊息。


<a id="api-uo-print"></a>
### [UO.Print](ZH-TW-UO-Topic-client-ui#uo-print)

[Client UI](ZH-TW-UO-Topic-client-ui)

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。


<a id="api-uo-sayu"></a>
### [UO.SayU](ZH-TW-UO-Topic-speech-chat#uo-sayu)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

將角色的正常語音傳送到伺服器：例如，向銀行家發送地址或向寵物發送命令。


<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](ZH-TW-UO-Topic-client-ui#uo-serverprint)

[Client UI](ZH-TW-UO-Topic-client-ui)

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。


<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](ZH-TW-UO-Topic-journal#uo-setjournalline)

[Journal](ZH-TW-UO-Topic-journal)

更改一行文字；一種單獨的單一參數形式指定搜尋的下限。


<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](ZH-TW-UO-Topic-client-ui#uo-showjournal)

[Client UI](ZH-TW-UO-Topic-client-ui)

開啟本機客戶端日誌視窗。


<a id="api-uo-textprint"></a>
### [UO.TextPrint](ZH-TW-UO-Topic-client-ui#uo-textprint)

[Client UI](ZH-TW-UO-Topic-client-ui)

將一行新增至本機文字視窗並將其開啟。


<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](ZH-TW-UO-Topic-speech-chat#uo-uoamessage)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

在 ClassicUO 處列印本地訊息，並將 hue 設定為 UO.FontColor。適用於庫存、路線狀態或階段完成情況的腳本通知。


<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](ZH-TW-UO-Topic-speech-chat#uo-uosaycolor)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

將角色的正常語音傳送到伺服器：例如，向銀行家發送地址或向寵物發送命令。


<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](ZH-TW-UO-Topic-journal-Part-2#uo-waitingforjournaltext)

[Journal](ZH-TW-UO-Topic-journal)

需要附加比較模式和可選技能/項目啟動的文字。


<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](ZH-TW-UO-Topic-journal-Part-2#uo-waitjournalline)

[Journal](ZH-TW-UO-Topic-journal)

等待本地日誌中的合適訊息。


<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](ZH-TW-UO-Topic-journal-Part-2#uo-waitjournallinesystem)

[Journal](ZH-TW-UO-Topic-journal)

等待帶有作者係統名稱的合適訊息。
