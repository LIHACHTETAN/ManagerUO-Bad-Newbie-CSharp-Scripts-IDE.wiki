# Runtime API — Чтение журнала

**Символов: 43**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](API-UO-AddToJournal)

[Journal](UO-Topic-journal)

Печатает переданный текст через SystemMessage/клиентский bridge. В этой реализации перечисленные команды идут по одному пути и не создают отдельный внешний журнал Stealth.

<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](API-UO-AddToSystemJournal)

[Journal](UO-Topic-journal)

Печатает переданный текст через SystemMessage/клиентский bridge. В этой реализации перечисленные команды идут по одному пути и не создают отдельный внешний журнал Stealth.

<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](API-UO-ChangeJournalLength)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](API-UO-ClearJournal)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](API-UO-ClearSystemJournal)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](API-UO-ClientPrint)

[Client UI](UO-Topic-client-ui)

Печатает переданный текст через SystemMessage/клиентский bridge. В этой реализации перечисленные команды идут по одному пути и не создают отдельный внешний журнал Stealth.

<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](API-UO-ColorPrint)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](API-UO-ConsolePrint)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](API-UO-DeleteJournal)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](API-UO-GetGumpTextLines)

[Gumps](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-getjournal"></a>
### [UO.GetJournal](API-UO-GetJournal)

[Journal](UO-Topic-journal)

Возвращает текст сохранённой строки журнала. Индекс 0 — самая новая строка, далее в прошлое. Если индекс недоступен, возвращает пустую строку.

<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](API-UO-GetJournalColor)

[Journal](UO-Topic-journal)

Возвращает цвет сохранённой строки журнала по индексу; 0 — самая новая строка. Используйте вместе с GetJournal и GetJournalSerial.

<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](API-UO-GetJournalSerial)

[Journal](UO-Topic-journal)

Возвращает serial источника строки журнала по индексу; 0 — самая новая строка. Это serial отправителя, а не индекс сообщения.

<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](API-UO-GlobalChatActiveChannel)

[Speech & Chat](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](API-UO-GlobalChatChannelsList)

[Speech & Chat](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](API-UO-GlobalChatJoinChannel)

[Speech & Chat](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](API-UO-GlobalChatLeaveChannel)

[Speech & Chat](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](API-UO-GlobalChatSendMsg)

[Speech & Chat](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-highjournal"></a>
### [UO.HighJournal](API-UO-HighJournal)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-injournal"></a>
### [UO.InJournal](API-UO-InJournal)

[Journal](UO-Topic-journal)

Searches the current Injection journal from newest toward older retained lines, respecting the journal cursor set by the runtime. By default substring matching is **case-sensitive**. On success the runtime stores the matched journal line and the zero-based matched alternative ID for `GetFoundedText*`, `FoundedParamId` and `Line*` accessors.

<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](API-UO-InJournalBetweenTimes)

[Journal](UO-Topic-journal)

Converts the absolute `Now()` timestamps to the current journal time window and searches only entries in that interval. The order of `startTime` and `endTime` is normalized by the bridge. On success the matched line and matched pipe-alternative index are stored for `GetFoundedText*`, `FoundedParamId` and `Line*`.

<a id="api-uo-journal"></a>
### [UO.Journal](API-UO-Journal)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](API-UO-JournalColor)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](API-UO-JournalSerial)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](API-UO-JournalTimer)

[Journal](UO-Topic-journal)

Returns the timestamp captured for the journal entry, converted to the same millisecond epoch used by global `Now()`. It does **not** return the age of the message.

<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](API-UO-LastJournalMessage)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](API-UO-LastMessage)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](API-UO-LineTextColor)

[Journal](UO-Topic-journal)

Возвращает цвет текста (оттенок) последней найденной записи журнала.

<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](API-UO-LineTextFont)

[Journal](UO-Topic-journal)

Возвращает ID шрифта последней найденной записи журнала.

<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](API-UO-LowJournal)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](API-UO-PartyPrivateMessageTo)

[Party](UO-Topic-party)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-print"></a>
### [UO.Print](API-UO-Print)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-sayu"></a>
### [UO.SayU](API-UO-SayU)

[Speech & Chat](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](API-UO-ServerPrint)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](API-UO-SetJournalLine)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](API-UO-ShowJournal)

[Client UI](UO-Topic-client-ui)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-textprint"></a>
### [UO.TextPrint](API-UO-TextPrint)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered Basic/ClassicUO UI route.

<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](API-UO-UOAMessage)

[Speech & Chat](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](API-UO-UOSayColor)

[Speech & Chat](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](API-UO-WaitingForJournalText)

[Journal](UO-Topic-journal)

Scans retained journal entries whose `JournalTimer(index)` timestamp is at or after `startTime`, newest first, and waits up to `maxDelay` for a match. Pipe-separated alternatives are checked in order. A successful match stores both the journal line index and the zero-based alternative ID used by `GetFoundedText*`/`FoundedParamId`.

<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](API-UO-WaitJournalLine)

[Journal](UO-Topic-journal)

Ожидает совпадение в журнале до тайм-аута. Начальная временная граница фиксируется при вызове и не сдвигается во время опроса. Системная форма дополнительно фильтрует системные записи. Для дальнейшего чтения используйте результат найденной строки и проверяйте, что ожидание завершилось совпадением.

<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](API-UO-WaitJournalLineSystem)

[Journal](UO-Topic-journal)

Ожидает совпадение в журнале до тайм-аута. Начальная временная граница фиксируется при вызове и не сдвигается во время опроса. Системная форма дополнительно фильтрует системные записи. Для дальнейшего чтения используйте результат найденной строки и проверяйте, что ожидание завершилось совпадением.
