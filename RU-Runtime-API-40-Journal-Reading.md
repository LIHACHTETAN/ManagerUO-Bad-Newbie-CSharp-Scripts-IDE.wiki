[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# Runtime API — Чтение журнала

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](RU-API-UO-AddToJournal)

[Journal](RU-UO-Topic-journal)

Печатает переданный текст через SystemMessage/клиентский bridge. В ClassicUO перечисленные команды используют один клиентский журнал.

<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](RU-API-UO-AddToSystemJournal)

[Journal](RU-UO-Topic-journal)

Печатает переданный текст через SystemMessage/клиентский bridge. В ClassicUO перечисленные команды используют один клиентский журнал.

<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](RU-API-UO-AddToSystemJournalEx)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](RU-API-UO-ChangeJournalLength)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](RU-API-UO-ClearJournal)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](RU-API-UO-ClearSystemJournal)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](RU-API-UO-ClientPrint)

[Client UI](RU-UO-Topic-client-ui)

Печатает переданный текст через SystemMessage/клиентский bridge. В ClassicUO перечисленные команды используют один клиентский журнал.

<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](RU-API-UO-ColorPrint)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](RU-API-UO-ConsolePrint)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](RU-API-UO-DeleteJournal)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](RU-API-UO-GetGumpTextLines)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getjournal"></a>
### [UO.GetJournal](RU-API-UO-GetJournal)

[Journal](RU-UO-Topic-journal)

Возвращает текст сохранённой строки журнала. Индекс 0 — самая новая строка, далее в прошлое. Если индекс недоступен, возвращает пустую строку.

<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](RU-API-UO-GetJournalColor)

[Journal](RU-UO-Topic-journal)

Возвращает цвет сохранённой строки журнала по индексу; 0 — самая новая строка. Используйте вместе с GetJournal и GetJournalSerial.

<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](RU-API-UO-GetJournalSerial)

[Journal](RU-UO-Topic-journal)

Возвращает serial источника строки журнала по индексу; 0 — самая новая строка. Это serial отправителя, а не индекс сообщения.

<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](RU-API-UO-GlobalChatActiveChannel)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](RU-API-UO-GlobalChatChannelsList)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](RU-API-UO-GlobalChatJoinChannel)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](RU-API-UO-GlobalChatLeaveChannel)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](RU-API-UO-GlobalChatSendMsg)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-highjournal"></a>
### [UO.HighJournal](RU-API-UO-HighJournal)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-injournal"></a>
### [UO.InJournal](RU-API-UO-InJournal)

[Journal](RU-UO-Topic-journal)

Осуществляет поиск в текущем журнале внедрения от самых новых к более старым сохраненным строкам с учетом курсора журнала, установленного средой выполнения. По умолчанию сопоставление подстрок **с учетом регистра**. В случае успеха среда выполнения сохраняет совпадающую строку журнала и сопоставленную альтернативу ID с отсчетом от нуля для средств доступа `GetFoundedText*`, `FoundedParamId` и `Line*`.

<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](RU-API-UO-InJournalBetweenTimes)

[Journal](RU-UO-Topic-journal)

Converts the absolute `Now()` timestamps to the current journal time window and searches only entries in that interval. The order of `startTime` and `endTime` is normalized by the bridge. On success the matched line and matched pipe-alternative index are stored for `GetFoundedText*`, `FoundedParamId` and `Line*`.

<a id="api-uo-journal"></a>
### [UO.Journal](RU-API-UO-Journal)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](RU-API-UO-JournalColor)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](RU-API-UO-JournalSerial)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](RU-API-UO-JournalTimer)

[Journal](RU-UO-Topic-journal)

Returns the timestamp captured for the journal entry, converted to the same millisecond epoch used by global `Now()`. It does **not** return the age of the message.

<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](RU-API-UO-LastJournalMessage)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](RU-API-UO-LastMessage)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](RU-API-UO-LineTextColor)

[Journal](RU-UO-Topic-journal)

Возвращает цвет текста (оттенок) последней найденной записи журнала.

<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](RU-API-UO-LineTextFont)

[Journal](RU-UO-Topic-journal)

Возвращает ID шрифта последней найденной записи журнала.

<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](RU-API-UO-LowJournal)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](RU-API-UO-PartyPrivateMessageTo)

[Группа](RU-UO-Topic-party)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-print"></a>
### [UO.Print](RU-API-UO-Print)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-sayu"></a>
### [UO.SayU](RU-API-UO-SayU)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](RU-API-UO-ServerPrint)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](RU-API-UO-SetJournalLine)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](RU-API-UO-ShowJournal)

[Client UI](RU-UO-Topic-client-ui)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-textprint"></a>
### [UO.TextPrint](RU-API-UO-TextPrint)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](RU-API-UO-UOAMessage)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](RU-API-UO-UOSayColor)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](RU-API-UO-WaitingForJournalText)

[Journal](RU-UO-Topic-journal)

Scans retained journal entries whose `JournalTimer(index)` timestamp is at or after `startTime`, newest first, and waits up to `maxDelay` for a match. Pipe-separated alternatives are checked in order. A successful match stores both the journal line index and the zero-based alternative ID used by `GetFoundedText*`/`FoundedParamId`.

<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](RU-API-UO-WaitJournalLine)

[Journal](RU-UO-Topic-journal)

Ожидает совпадение в журнале до тайм-аута. Начальная временная граница фиксируется при вызове и не сдвигается во время опроса. Системная форма дополнительно фильтрует системные записи. Для дальнейшего чтения используйте результат найденной строки и проверяйте, что ожидание завершилось совпадением.

<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](RU-API-UO-WaitJournalLineSystem)

[Journal](RU-UO-Topic-journal)

Ожидает совпадение в журнале до тайм-аута. Начальная временная граница фиксируется при вызове и не сдвигается во время опроса. Системная форма дополнительно фильтрует системные записи. Для дальнейшего чтения используйте результат найденной строки и проверяйте, что ожидание завершилось совпадением.
