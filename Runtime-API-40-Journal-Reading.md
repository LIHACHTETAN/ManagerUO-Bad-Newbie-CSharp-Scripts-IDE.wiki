[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# Runtime API — Читання журналу

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](UO-Topic-journal#uo-addtojournal)

[Journal](UO-Topic-journal)

Друкує надісланий текст через SystemMessage/клієнтський bridge. У ClassicUO ці команди використовують один клієнтський журнал.

<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](UO-Topic-journal#uo-addtosystemjournal)

[Journal](UO-Topic-journal)

Друкує надісланий текст через SystemMessage/клієнтський bridge. У ClassicUO ці команди використовують один клієнтський журнал.

<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](UO-Topic-journal#uo-addtosystemjournalex)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](UO-Topic-journal#uo-changejournallength)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](UO-Topic-journal#uo-clearjournal)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](UO-Topic-journal#uo-clearsystemjournal)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](UO-Topic-client-ui#uo-clientprint)

[Client UI](UO-Topic-client-ui)

Друкує надісланий текст через SystemMessage/клієнтський bridge. У ClassicUO ці команди використовують один клієнтський журнал.

<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](UO-Topic-client-ui#uo-colorprint)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](UO-Topic-client-ui#uo-consoleprint)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](UO-Topic-journal#uo-deletejournal)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](UO-Topic-gumps#uo-getgumptextlines)

[Вікна Gump](UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getjournal"></a>
### [UO.GetJournal](UO-Topic-journal#uo-getjournal)

[Journal](UO-Topic-journal)

Повертає текст збереженого рядка журналу. Індекс 0 - найновіший рядок, далі в минуле. Якщо індекс недоступний, повертає пустий рядок.

<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](UO-Topic-journal#uo-getjournalcolor)

[Journal](UO-Topic-journal)

Повертає колір збереженого рядка журналу за індексом; 0 — найновіший рядок. Використовуйте разом з GetJournal та GetJournalSerial.

<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](UO-Topic-journal#uo-getjournalserial)

[Journal](UO-Topic-journal)

Повертає serial джерела рядка журналу за індексом; 0 — найновіший рядок. Це serial відправника, а не індекс повідомлення.

<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](UO-Topic-speech-chat#uo-globalchatactivechannel)

[Мова та чат](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](UO-Topic-speech-chat#uo-globalchatchannelslist)

[Мова та чат](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](UO-Topic-speech-chat#uo-globalchatjoinchannel)

[Мова та чат](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](UO-Topic-speech-chat#uo-globalchatleavechannel)

[Мова та чат](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](UO-Topic-speech-chat#uo-globalchatsendmsg)

[Мова та чат](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-highjournal"></a>
### [UO.HighJournal](UO-Topic-journal#uo-highjournal)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-injournal"></a>
### [UO.InJournal](UO-Topic-journal#uo-injournal)

[Journal](UO-Topic-journal)

Пошук у поточному журналі ін’єкцій від найновіших до старіших збережених рядків, дотримуючись курсору журналу, встановленого середовищем виконання. За умовчанням відповідність підрядка **з урахуванням регістру**. У разі успіху середовище виконання зберігає відповідний рядок журналу та відповідну альтернативу ID від нуля для засобів доступу `GetFoundedText*`, `FoundedParamId` та `Line*`.

<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](UO-Topic-journal#uo-injournalbetweentimes)

[Journal](UO-Topic-journal)

Converts the absolute `Now()` timestamps to the current journal time window and searches only entries in that interval. The order of `startTime` and `endTime` is normalized by the bridge. On success the matched line and matched pipe-alternative index are stored for `GetFoundedText*`, `FoundedParamId` and `Line*`.

<a id="api-uo-journal"></a>
### [UO.Journal](UO-Topic-journal#uo-journal)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](UO-Topic-journal#uo-journalcolor)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](UO-Topic-journal#uo-journalserial)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](UO-Topic-journal#uo-journaltimer)

[Journal](UO-Topic-journal)

Returns the timestamp captured for the journal entry, converted to the same millisecond epoch used by global `Now()`. It does **not** return the age of the message.

<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](UO-Topic-journal#uo-lastjournalmessage)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](UO-Topic-journal#uo-lastmessage)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](UO-Topic-journal#uo-linetextcolor)

[Journal](UO-Topic-journal)

Повертає колір тексту (відтінок) останнього запису журналу.

<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](UO-Topic-journal#uo-linetextfont)

[Journal](UO-Topic-journal)

Повертає ID шрифту останнього знайденого запису журналу.

<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](UO-Topic-journal#uo-lowjournal)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](UO-Topic-party#uo-partyprivatemessageto)

[Група](UO-Topic-party)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-print"></a>
### [UO.Print](UO-Topic-client-ui#uo-print)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-sayu"></a>
### [UO.SayU](UO-Topic-speech-chat#uo-sayu)

[Мова та чат](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](UO-Topic-client-ui#uo-serverprint)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](UO-Topic-journal#uo-setjournalline)

[Journal](UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](UO-Topic-client-ui#uo-showjournal)

[Client UI](UO-Topic-client-ui)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-textprint"></a>
### [UO.TextPrint](UO-Topic-client-ui#uo-textprint)

[Client UI](UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](UO-Topic-speech-chat#uo-uoamessage)

[Мова та чат](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](UO-Topic-speech-chat#uo-uosaycolor)

[Мова та чат](UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](UO-Topic-journal-Part-2#uo-waitingforjournaltext)

[Journal](UO-Topic-journal)

Scans retained journal entries whose `JournalTimer(index)` timestamp is at or after `startTime`, newest first, and waits up to `maxDelay` for a match. Pipe-separated alternatives are checked in order. A successful match stores both the journal line index and the zero-based alternative ID used by `GetFoundedText*`/`FoundedParamId`.

<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](UO-Topic-journal-Part-2#uo-waitjournalline)

[Journal](UO-Topic-journal)

Очікує збіг у журналі до тайм-ауту. Початковий тимчасовий кордон фіксується під час виклику і не зсувається під час опитування. Системна форма додатково фільтрує системні записи. Для подальшого читання використовуйте результат знайденого рядка та перевіряйте, чи очікування завершилося збігом.

<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](UO-Topic-journal-Part-2#uo-waitjournallinesystem)

[Journal](UO-Topic-journal)

Очікує збіг у журналі до тайм-ауту. Початковий тимчасовий кордон фіксується під час виклику і не зсувається під час опитування. Системна форма додатково фільтрує системні записи. Для подальшого читання використовуйте результат знайденого рядка та перевіряйте, чи очікування завершилося збігом.
