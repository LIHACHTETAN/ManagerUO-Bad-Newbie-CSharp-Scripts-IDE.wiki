[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# 런타임 API - 로그 읽기

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](KO-UO-Topic-journal#uo-addtojournal)

[Journal](KO-UO-Topic-journal)

SystemMessage/client 브리지를 통해 전송된 텍스트를 인쇄합니다. ClassicUO에 나열된 명령은 하나의 클라이언트 로그를 사용합니다.

<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](KO-UO-Topic-journal#uo-addtosystemjournal)

[Journal](KO-UO-Topic-journal)

SystemMessage/client 브리지를 통해 전송된 텍스트를 인쇄합니다. ClassicUO에 나열된 명령은 하나의 클라이언트 로그를 사용합니다.

<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](KO-UO-Topic-journal#uo-addtosystemjournalex)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](KO-UO-Topic-journal#uo-changejournallength)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](KO-UO-Topic-journal#uo-clearjournal)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](KO-UO-Topic-journal#uo-clearsystemjournal)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](KO-UO-Topic-client-ui#uo-clientprint)

[Client UI](KO-UO-Topic-client-ui)

SystemMessage/client 브리지를 통해 전송된 텍스트를 인쇄합니다. ClassicUO에 나열된 명령은 하나의 클라이언트 로그를 사용합니다.

<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](KO-UO-Topic-client-ui#uo-colorprint)

[Client UI](KO-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](KO-UO-Topic-client-ui#uo-consoleprint)

[Client UI](KO-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](KO-UO-Topic-journal#uo-deletejournal)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](KO-UO-Topic-gumps#uo-getgumptextlines)

[Gump 창](KO-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getjournal"></a>
### [UO.GetJournal](KO-UO-Topic-journal#uo-getjournal)

[Journal](KO-UO-Topic-journal)

저장된 로그 라인의 텍스트를 반환합니다. 색인 0 - 최신 줄, 그 다음에는 과거 줄입니다. 인덱스를 사용할 수 없는 경우 빈 문자열을 반환합니다.

<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](KO-UO-Topic-journal#uo-getjournalcolor)

[Journal](KO-UO-Topic-journal)

저장된 로그 줄의 색상을 인덱스별로 반환합니다. 0는 최신 라인입니다. GetJournal 및 GetJournalSerial와 함께 사용하세요.

<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](KO-UO-Topic-journal#uo-getjournalserial)

[Journal](KO-UO-Topic-journal)

serial 로그 라인 소스를 인덱스별로 반환합니다. 0는 최신 라인입니다. 이는 메시지 색인이 아닌 보낸 사람의 serial입니다.

<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](KO-UO-Topic-speech-chat#uo-globalchatactivechannel)

[스피치&채팅](KO-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](KO-UO-Topic-speech-chat#uo-globalchatchannelslist)

[스피치&채팅](KO-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](KO-UO-Topic-speech-chat#uo-globalchatjoinchannel)

[스피치&채팅](KO-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](KO-UO-Topic-speech-chat#uo-globalchatleavechannel)

[스피치&채팅](KO-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](KO-UO-Topic-speech-chat#uo-globalchatsendmsg)

[스피치&채팅](KO-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-highjournal"></a>
### [UO.HighJournal](KO-UO-Topic-journal#uo-highjournal)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-injournal"></a>
### [UO.InJournal](KO-UO-Topic-journal#uo-injournal)

[Journal](KO-UO-Topic-journal)

런타임에 설정된 저널 커서를 고려하여 현재 주입 저널을 최신 라인부터 오래된 라인까지 검색합니다. 기본적으로 하위 문자열 일치는 **대소문자를 구분**합니다. 성공하면 런타임은 일치하는 저널 라인과 `GetFoundedText*`, `FoundedParamId` 및 `Line*` 접근자에 대한 0 기반 일치 대안 ID을 저장합니다.

<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](KO-UO-Topic-journal#uo-injournalbetweentimes)

[Journal](KO-UO-Topic-journal)

Converts the absolute `Now()` timestamps to the current journal time window and searches only entries in that interval. The order of `startTime` and `endTime` is normalized by the bridge. On success the matched line and matched pipe-alternative index are stored for `GetFoundedText*`, `FoundedParamId` and `Line*`.

<a id="api-uo-journal"></a>
### [UO.Journal](KO-UO-Topic-journal#uo-journal)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](KO-UO-Topic-journal#uo-journalcolor)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](KO-UO-Topic-journal#uo-journalserial)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](KO-UO-Topic-journal#uo-journaltimer)

[Journal](KO-UO-Topic-journal)

Returns the timestamp captured for the journal entry, converted to the same millisecond epoch used by global `Now()`. It does **not** return the age of the message.

<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](KO-UO-Topic-journal#uo-lastjournalmessage)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](KO-UO-Topic-journal#uo-lastmessage)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](KO-UO-Topic-journal#uo-linetextcolor)

[Journal](KO-UO-Topic-journal)

마지막으로 발견된 로그 항목의 텍스트 색상(음영)을 반환합니다.

<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](KO-UO-Topic-journal#uo-linetextfont)

[Journal](KO-UO-Topic-journal)

발견된 마지막 로그 항목의 ID 글꼴을 반환합니다.

<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](KO-UO-Topic-journal#uo-lowjournal)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](KO-UO-Topic-party#uo-partyprivatemessageto)

[파티](KO-UO-Topic-party)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-print"></a>
### [UO.Print](KO-UO-Topic-client-ui#uo-print)

[Client UI](KO-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-sayu"></a>
### [UO.SayU](KO-UO-Topic-speech-chat#uo-sayu)

[스피치&채팅](KO-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](KO-UO-Topic-client-ui#uo-serverprint)

[Client UI](KO-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](KO-UO-Topic-journal#uo-setjournalline)

[Journal](KO-UO-Topic-journal)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](KO-UO-Topic-client-ui#uo-showjournal)

[Client UI](KO-UO-Topic-client-ui)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-textprint"></a>
### [UO.TextPrint](KO-UO-Topic-client-ui#uo-textprint)

[Client UI](KO-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](KO-UO-Topic-speech-chat#uo-uoamessage)

[스피치&채팅](KO-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](KO-UO-Topic-speech-chat#uo-uosaycolor)

[스피치&채팅](KO-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](KO-UO-Topic-journal-Part-2#uo-waitingforjournaltext)

[Journal](KO-UO-Topic-journal)

Scans retained journal entries whose `JournalTimer(index)` timestamp is at or after `startTime`, newest first, and waits up to `maxDelay` for a match. Pipe-separated alternatives are checked in order. A successful match stores both the journal line index and the zero-based alternative ID used by `GetFoundedText*`/`FoundedParamId`.

<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](KO-UO-Topic-journal-Part-2#uo-waitjournalline)

[Journal](KO-UO-Topic-journal)

시간 초과가 발생할 때까지 로그에서 일치하는 항목을 기다립니다. 통화 중에는 초기 시간 제한이 고정되어 있으며 폴링 중에는 이동하지 않습니다. 시스템 양식은 시스템 기록을 추가로 필터링합니다. 더 자세히 읽으려면 찾은 문자열의 결과를 사용하여 대기가 일치로 끝나는지 확인하세요.

<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](KO-UO-Topic-journal-Part-2#uo-waitjournallinesystem)

[Journal](KO-UO-Topic-journal)

시간 초과가 발생할 때까지 로그에서 일치하는 항목을 기다립니다. 통화 중에는 초기 시간 제한이 고정되어 있으며 폴링 중에는 이동하지 않습니다. 시스템 양식은 시스템 기록을 추가로 필터링합니다. 더 자세히 읽으려면 찾은 문자열의 결과를 사용하여 대기가 일치로 끝나는지 확인하세요.
