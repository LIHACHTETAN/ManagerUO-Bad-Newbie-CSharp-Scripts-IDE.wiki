[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# Runtime API — Чтение журнала

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](RU-UO-Topic-journal#uo-addtojournal)

[Journal](RU-UO-Topic-journal)

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.


<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](RU-UO-Topic-journal#uo-addtosystemjournal)

[Journal](RU-UO-Topic-journal)

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.


<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](RU-UO-Topic-journal#uo-addtosystemjournalex)

[Journal](RU-UO-Topic-journal)

Выводит локальную строку в игровое окно и журнал с приближённым отображением заданного оформления. Полезно для различимых диагностических сообщений скрипта.


<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](RU-UO-Topic-journal#uo-changejournallength)

[Journal](RU-UO-Topic-journal)

Меняет предел сохраняемой истории журналов клиента.


<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](RU-UO-Topic-journal#uo-clearjournal)

[Journal](RU-UO-Topic-journal)

Удаляет строки из общего локального журнала.


<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](RU-UO-Topic-journal#uo-clearsystemjournal)

[Journal](RU-UO-Topic-journal)

Удаляет строки с именем автора System.


<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](RU-UO-Topic-client-ui#uo-clientprint)

[Client UI](RU-UO-Topic-client-ui)

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.


<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](RU-UO-Topic-client-ui#uo-colorprint)

[Client UI](RU-UO-Topic-client-ui)

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.


<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](RU-UO-Topic-client-ui#uo-consoleprint)

[Client UI](RU-UO-Topic-client-ui)

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.


<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](RU-UO-Topic-journal#uo-deletejournal)

[Journal](RU-UO-Topic-journal)

Удаляет строки из общего локального журнала.


<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](RU-UO-Topic-gumps#uo-getgumptextlines)

[Окна Gump](RU-UO-Topic-gumps)

Возвращает непустые тексты меток, HTML, полей ввода и подписей переключателей серверного гампа.


<a id="api-uo-getjournal"></a>
### [UO.GetJournal](RU-UO-Topic-journal#uo-getjournal)

[Journal](RU-UO-Topic-journal)

Читает текст строки по текущему индексу и выбирает эту запись для GetFoundedText/Line*.


<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](RU-UO-Topic-journal#uo-getjournalcolor)

[Journal](RU-UO-Topic-journal)

Читает поле hue строки по текущему индексу, не меняя выбранную запись.


<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](RU-UO-Topic-journal#uo-getjournalserial)

[Journal](RU-UO-Topic-journal)

Читает поле serial строки по текущему индексу, не меняя выбранную запись.


<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](RU-UO-Topic-speech-chat#uo-globalchatactivechannel)

[Речь и чат](RU-UO-Topic-speech-chat)

Читает ChatManager.CurrentChannelName.


<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](RU-UO-Topic-speech-chat#uo-globalchatchannelslist)

[Речь и чат](RU-UO-Topic-speech-chat)

Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).


<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](RU-UO-Topic-speech-chat#uo-globalchatjoinchannel)

[Речь и чат](RU-UO-Topic-speech-chat)

Запрашивает вход в канал глобального чата.


<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](RU-UO-Topic-speech-chat#uo-globalchatleavechannel)

[Речь и чат](RU-UO-Topic-speech-chat)

Запрашивает выход из канала глобального чата.


<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](RU-UO-Topic-speech-chat#uo-globalchatsendmsg)

[Речь и чат](RU-UO-Topic-speech-chat)

Отправляет сообщение в глобальный чат.


<a id="api-uo-highjournal"></a>
### [UO.HighJournal](RU-UO-Topic-journal#uo-highjournal)

[Journal](RU-UO-Topic-journal)

Возвращает максимальный доступный индекс журнала.


<a id="api-uo-injournal"></a>
### [UO.InJournal](RU-UO-Topic-journal#uo-injournal)

[Journal](RU-UO-Topic-journal)

Ищет сообщение в локальном журнале и сохраняет найденную запись с её полями.


<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](RU-UO-Topic-journal#uo-injournalbetweentimes)

[Journal](RU-UO-Topic-journal)

Ищет строку между двумя метками времени выполнения и сохраняет самую новую подходящую запись.


<a id="api-uo-journal"></a>
### [UO.Journal](RU-UO-Topic-journal#uo-journal)

[Journal](RU-UO-Topic-journal)

Читает текст строки по текущему индексу и выбирает эту запись для GetFoundedText/Line*.


<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](RU-UO-Topic-journal#uo-journalcolor)

[Journal](RU-UO-Topic-journal)

Читает поле hue строки по текущему индексу, не меняя выбранную запись.


<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](RU-UO-Topic-journal#uo-journalserial)

[Journal](RU-UO-Topic-journal)

Читает поле serial строки по текущему индексу, не меняя выбранную запись.


<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](RU-UO-Topic-journal#uo-journaltimer)

[Journal](RU-UO-Topic-journal)

Читает поле timestamp строки по текущему индексу, не меняя выбранную запись.


<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](RU-UO-Topic-journal#uo-lastjournalmessage)

[Journal](RU-UO-Topic-journal)

Читает текст самой новой записи локального журнала.


<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](RU-UO-Topic-journal#uo-lastmessage)

[Journal](RU-UO-Topic-journal)

Читает текст самой новой записи локального журнала.


<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](RU-UO-Topic-journal#uo-linetextcolor)

[Journal](RU-UO-Topic-journal)

Возвращает числовой цвет выбранной записи журнала.


<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](RU-UO-Topic-journal#uo-linetextfont)

[Journal](RU-UO-Topic-journal)

Возвращает шрифт выбранной записи журнала.


<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](RU-UO-Topic-journal#uo-lowjournal)

[Journal](RU-UO-Topic-journal)

Возвращает минимальный доступный индекс журнала.


<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](RU-UO-Topic-party#uo-partyprivatemessageto)

[Группа](RU-UO-Topic-party)

Отправляет приватное сообщение участнику группы.


<a id="api-uo-print"></a>
### [UO.Print](RU-UO-Topic-client-ui#uo-print)

[Client UI](RU-UO-Topic-client-ui)

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.


<a id="api-uo-sayu"></a>
### [UO.SayU](RU-UO-Topic-speech-chat#uo-sayu)

[Речь и чат](RU-UO-Topic-speech-chat)

Отправляет обычную речь персонажа серверу: например, обращение к банкиру или команду питомцу.


<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](RU-UO-Topic-client-ui#uo-serverprint)

[Client UI](RU-UO-Topic-client-ui)

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.


<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](RU-UO-Topic-journal#uo-setjournalline)

[Journal](RU-UO-Topic-journal)

Изменяет текст строки; отдельная одноаргументная форма задаёт нижнюю границу поиска.


<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](RU-UO-Topic-client-ui#uo-showjournal)

[Client UI](RU-UO-Topic-client-ui)

Открывает локальное окно журнала клиента.


<a id="api-uo-textprint"></a>
### [UO.TextPrint](RU-UO-Topic-client-ui#uo-textprint)

[Client UI](RU-UO-Topic-client-ui)

Добавляет строку в локальное текстовое окно и открывает его.


<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](RU-UO-Topic-speech-chat#uo-uoamessage)

[Речь и чат](RU-UO-Topic-speech-chat)

Печатает локальное сообщение в ClassicUO с hue, установленным UO.FontColor. Подходит для уведомлений скрипта о запасах, состоянии маршрута или завершении этапа.


<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](RU-UO-Topic-speech-chat#uo-uosaycolor)

[Речь и чат](RU-UO-Topic-speech-chat)

Отправляет обычную речь персонажа серверу: например, обращение к банкиру или команду питомцу.


<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](RU-UO-Topic-journal-Part-2#uo-waitingforjournaltext)

[Journal](RU-UO-Topic-journal)

Ожидает текст с дополнительными режимами сравнения и необязательным запуском навыка/предмета.


<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](RU-UO-Topic-journal-Part-2#uo-waitjournalline)

[Journal](RU-UO-Topic-journal)

Ожидает подходящее сообщение в локальном журнале.


<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](RU-UO-Topic-journal-Part-2#uo-waitjournallinesystem)

[Journal](RU-UO-Topic-journal)

Ожидает подходящее сообщение с именем автора System.
