[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# Runtime API - Read log

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](EN-API-UO-AddToJournal)

[Journal](EN-UO-Topic-journal)

Prints the transmitted text via the SystemMessage/client bridge. In ClassicUO, the listed commands use one client log.

<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](EN-API-UO-AddToSystemJournal)

[Journal](EN-UO-Topic-journal)

Prints the transmitted text via the SystemMessage/client bridge. In ClassicUO, the listed commands use one client log.

<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](EN-API-UO-AddToSystemJournalEx)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](EN-API-UO-ChangeJournalLength)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](EN-API-UO-ClearJournal)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](EN-API-UO-ClearSystemJournal)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](EN-API-UO-ClientPrint)

[Client UI](EN-UO-Topic-client-ui)

Prints the transmitted text via the SystemMessage/client bridge. In ClassicUO, the listed commands use one client log.

<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](EN-API-UO-ColorPrint)

[Client UI](EN-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](EN-API-UO-ConsolePrint)

[Client UI](EN-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](EN-API-UO-DeleteJournal)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](EN-API-UO-GetGumpTextLines)

[Gump windows](EN-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getjournal"></a>
### [UO.GetJournal](EN-API-UO-GetJournal)

[Journal](EN-UO-Topic-journal)

Returns the text of the saved log line. Index 0 - the newest line, then to the past. If the index is not available, returns an empty string.

<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](EN-API-UO-GetJournalColor)

[Journal](EN-UO-Topic-journal)

Returns the color of the saved log line by index; 0 is the newest line. Use with GetJournal and GetJournalSerial.

<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](EN-API-UO-GetJournalSerial)

[Journal](EN-UO-Topic-journal)

Returns serial of the log line source by index; 0 is the newest line. This is the sender's serial, not the message index.

<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](EN-API-UO-GlobalChatActiveChannel)

[Speech & Chat](EN-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](EN-API-UO-GlobalChatChannelsList)

[Speech & Chat](EN-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](EN-API-UO-GlobalChatJoinChannel)

[Speech & Chat](EN-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](EN-API-UO-GlobalChatLeaveChannel)

[Speech & Chat](EN-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](EN-API-UO-GlobalChatSendMsg)

[Speech & Chat](EN-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-highjournal"></a>
### [UO.HighJournal](EN-API-UO-HighJournal)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-injournal"></a>
### [UO.InJournal](EN-API-UO-InJournal)

[Journal](EN-UO-Topic-journal)

Searches the current Injection journal from newest toward older retained lines, respecting the journal cursor set by the runtime. By default substring matching is **case-sensitive**. On success the runtime stores the matched journal line and the zero-based matched alternative ID for `GetFoundedText*`, `FoundedParamId` and `Line*` accessors.

<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](EN-API-UO-InJournalBetweenTimes)

[Journal](EN-UO-Topic-journal)

Converts the absolute `Now()` timestamps to the current journal time window and searches only entries in that interval. The order of `startTime` and `endTime` is normalized by the bridge. On success the matched line and matched pipe-alternative index are stored for `GetFoundedText*`, `FoundedParamId` and `Line*`.

<a id="api-uo-journal"></a>
### [UO.Journal](EN-API-UO-Journal)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](EN-API-UO-JournalColor)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](EN-API-UO-JournalSerial)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](EN-API-UO-JournalTimer)

[Journal](EN-UO-Topic-journal)

Returns the timestamp captured for the journal entry, converted to the same millisecond epoch used by global `Now()`. It does **not** return the age of the message.

<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](EN-API-UO-LastJournalMessage)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](EN-API-UO-LastMessage)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](EN-API-UO-LineTextColor)

[Journal](EN-UO-Topic-journal)

Returns the text color (shade) of the last found log entry.

<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](EN-API-UO-LineTextFont)

[Journal](EN-UO-Topic-journal)

Returns the ID font of the last log entry found.

<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](EN-API-UO-LowJournal)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](EN-API-UO-PartyPrivateMessageTo)

[Party](EN-UO-Topic-party)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-print"></a>
### [UO.Print](EN-API-UO-Print)

[Client UI](EN-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-sayu"></a>
### [UO.SayU](EN-API-UO-SayU)

[Speech & Chat](EN-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](EN-API-UO-ServerPrint)

[Client UI](EN-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](EN-API-UO-SetJournalLine)

[Journal](EN-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](EN-API-UO-ShowJournal)

[Client UI](EN-UO-Topic-client-ui)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-textprint"></a>
### [UO.TextPrint](EN-API-UO-TextPrint)

[Client UI](EN-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](EN-API-UO-UOAMessage)

[Speech & Chat](EN-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](EN-API-UO-UOSayColor)

[Speech & Chat](EN-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](EN-API-UO-WaitingForJournalText)

[Journal](EN-UO-Topic-journal)

Scans retained journal entries whose `JournalTimer(index)` timestamp is at or after `startTime`, newest first, and waits up to `maxDelay` for a match. Pipe-separated alternatives are checked in order. A successful match stores both the journal line index and the zero-based alternative ID used by `GetFoundedText*`/`FoundedParamId`.

<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](EN-API-UO-WaitJournalLine)

[Journal](EN-UO-Topic-journal)

Waits for a match in the log until the timeout occurs. The initial time limit is fixed during the call and does not move during the poll. The system form additionally filters system records. For further reading, use the result of the found string and check that the wait ends with a match.

<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](EN-API-UO-WaitJournalLineSystem)

[Journal](EN-UO-Topic-journal)

Waits for a match in the log until the timeout occurs. The initial time limit is fixed during the call and does not move during the poll. The system form additionally filters system records. For further reading, use the result of the found string and check that the wait ends with a match.
