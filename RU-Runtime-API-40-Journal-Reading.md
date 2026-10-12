[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# Runtime API — Чтение журнала

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](RU-UO-Topic-journal#uo-addtojournal)

[Journal](RU-UO-Topic-journal)

Печатает переданный текст через SystemMessage/клиентский bridge. В ClassicUO перечисленные команды используют один клиентский журнал.

<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](RU-UO-Topic-journal#uo-addtosystemjournal)

[Journal](RU-UO-Topic-journal)

Печатает переданный текст через SystemMessage/клиентский bridge. В ClassicUO перечисленные команды используют один клиентский журнал.

<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](RU-UO-Topic-journal#uo-addtosystemjournalex)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](RU-UO-Topic-journal#uo-changejournallength)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](RU-UO-Topic-journal#uo-clearjournal)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](RU-UO-Topic-journal#uo-clearsystemjournal)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](RU-UO-Topic-client-ui#uo-clientprint)

[Client UI](RU-UO-Topic-client-ui)

Печатает переданный текст через SystemMessage/клиентский bridge. В ClassicUO перечисленные команды используют один клиентский журнал.

<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](RU-UO-Topic-client-ui#uo-colorprint)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](RU-UO-Topic-client-ui#uo-consoleprint)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](RU-UO-Topic-journal#uo-deletejournal)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](RU-UO-Topic-gumps#uo-getgumptextlines)

[Окна Gump](RU-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getjournal"></a>
### [UO.GetJournal](RU-UO-Topic-journal#uo-getjournal)

[Journal](RU-UO-Topic-journal)

Возвращает текст сохранённой строки журнала. Индекс 0 — самая новая строка, далее в прошлое. Если индекс недоступен, возвращает пустую строку.

<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](RU-UO-Topic-journal#uo-getjournalcolor)

[Journal](RU-UO-Topic-journal)

Возвращает цвет сохранённой строки журнала по индексу; 0 — самая новая строка. Используйте вместе с GetJournal и GetJournalSerial.

<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](RU-UO-Topic-journal#uo-getjournalserial)

[Journal](RU-UO-Topic-journal)

Возвращает serial источника строки журнала по индексу; 0 — самая новая строка. Это serial отправителя, а не индекс сообщения.

<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](RU-UO-Topic-speech-chat#uo-globalchatactivechannel)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](RU-UO-Topic-speech-chat#uo-globalchatchannelslist)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](RU-UO-Topic-speech-chat#uo-globalchatjoinchannel)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](RU-UO-Topic-speech-chat#uo-globalchatleavechannel)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](RU-UO-Topic-speech-chat#uo-globalchatsendmsg)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-highjournal"></a>
### [UO.HighJournal](RU-UO-Topic-journal#uo-highjournal)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-injournal"></a>
### [UO.InJournal](RU-UO-Topic-journal#uo-injournal)

[Journal](RU-UO-Topic-journal)

Осуществляет поиск в текущем журнале внедрения от самых новых к более старым сохраненным строкам с учетом курсора журнала, установленного средой выполнения. По умолчанию сопоставление подстрок **с учетом регистра**. В случае успеха среда выполнения сохраняет совпадающую строку журнала и сопоставленную альтернативу ID с отсчетом от нуля для средств доступа `GetFoundedText*`, `FoundedParamId` и `Line*`.

<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](RU-UO-Topic-journal#uo-injournalbetweentimes)

[Journal](RU-UO-Topic-journal)

Converts the absolute `Now()` timestamps to the current journal time window and searches only entries in that interval. The order of `startTime` and `endTime` is normalized by the bridge. On success the matched line and matched pipe-alternative index are stored for `GetFoundedText*`, `FoundedParamId` and `Line*`.

<a id="api-uo-journal"></a>
### [UO.Journal](RU-UO-Topic-journal#uo-journal)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](RU-UO-Topic-journal#uo-journalcolor)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](RU-UO-Topic-journal#uo-journalserial)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](RU-UO-Topic-journal#uo-journaltimer)

[Journal](RU-UO-Topic-journal)

Returns the timestamp captured for the journal entry, converted to the same millisecond epoch used by global `Now()`. It does **not** return the age of the message.

<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](RU-UO-Topic-journal#uo-lastjournalmessage)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](RU-UO-Topic-journal#uo-lastmessage)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](RU-UO-Topic-journal#uo-linetextcolor)

[Journal](RU-UO-Topic-journal)

Возвращает цвет текста (оттенок) последней найденной записи журнала.

<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](RU-UO-Topic-journal#uo-linetextfont)

[Journal](RU-UO-Topic-journal)

Возвращает ID шрифта последней найденной записи журнала.

<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](RU-UO-Topic-journal#uo-lowjournal)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](RU-UO-Topic-party#uo-partyprivatemessageto)

[Группа](RU-UO-Topic-party)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-print"></a>
### [UO.Print](RU-UO-Topic-client-ui#uo-print)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-sayu"></a>
### [UO.SayU](RU-UO-Topic-speech-chat#uo-sayu)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](RU-UO-Topic-client-ui#uo-serverprint)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](RU-UO-Topic-journal#uo-setjournalline)

[Journal](RU-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](RU-UO-Topic-client-ui#uo-showjournal)

[Client UI](RU-UO-Topic-client-ui)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-textprint"></a>
### [UO.TextPrint](RU-UO-Topic-client-ui#uo-textprint)

[Client UI](RU-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](RU-UO-Topic-speech-chat#uo-uoamessage)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](RU-UO-Topic-speech-chat#uo-uosaycolor)

[Речь и чат](RU-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](RU-UO-Topic-journal-Part-2#uo-waitingforjournaltext)

[Journal](RU-UO-Topic-journal)

Scans retained journal entries whose `JournalTimer(index)` timestamp is at or after `startTime`, newest first, and waits up to `maxDelay` for a match. Pipe-separated alternatives are checked in order. A successful match stores both the journal line index and the zero-based alternative ID used by `GetFoundedText*`/`FoundedParamId`.

<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](RU-UO-Topic-journal-Part-2#uo-waitjournalline)

[Journal](RU-UO-Topic-journal)

Ожидает совпадение в журнале до тайм-аута. Начальная временная граница фиксируется при вызове и не сдвигается во время опроса. Системная форма дополнительно фильтрует системные записи. Для дальнейшего чтения используйте результат найденной строки и проверяйте, что ожидание завершилось совпадением.

<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](RU-UO-Topic-journal-Part-2#uo-waitjournallinesystem)

[Journal](RU-UO-Topic-journal)

Ожидает совпадение в журнале до тайм-аута. Начальная временная граница фиксируется при вызове и не сдвигается во время опроса. Системная форма дополнительно фильтрует системные записи. Для дальнейшего чтения используйте результат найденной строки и проверяйте, что ожидание завершилось совпадением.
