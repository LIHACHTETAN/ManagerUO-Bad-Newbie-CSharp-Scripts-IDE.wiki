[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# Runtime API — Читання журналу

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](UO-Topic-journal#uo-addtojournal)

[Journal](UO-Topic-journal)

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.


<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](UO-Topic-journal#uo-addtosystemjournal)

[Journal](UO-Topic-journal)

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.


<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](UO-Topic-journal#uo-addtosystemjournalex)

[Journal](UO-Topic-journal)

Виводить локальний рядок у ігрове вікно та журнал із наближеним відображенням заданого оформлення. Корисно для помітних діагностичних повідомлень скрипта.


<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](UO-Topic-journal#uo-changejournallength)

[Journal](UO-Topic-journal)

Змінює межу історії журналів клієнта, що зберігається.


<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](UO-Topic-journal#uo-clearjournal)

[Journal](UO-Topic-journal)

Видаляє рядки із загального локального журналу.


<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](UO-Topic-journal#uo-clearsystemjournal)

[Journal](UO-Topic-journal)

Видаляє рядки з іменем автора System.


<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](UO-Topic-client-ui#uo-clientprint)

[Client UI](UO-Topic-client-ui)

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.


<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](UO-Topic-client-ui#uo-colorprint)

[Client UI](UO-Topic-client-ui)

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.


<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](UO-Topic-client-ui#uo-consoleprint)

[Client UI](UO-Topic-client-ui)

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.


<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](UO-Topic-journal#uo-deletejournal)

[Journal](UO-Topic-journal)

Видаляє рядки із загального локального журналу.


<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](UO-Topic-gumps#uo-getgumptextlines)

[Вікна Gump](UO-Topic-gumps)

Повертає непусті тексти міток, HTML, полів введення та підписів перемикачів серверного гампа.


<a id="api-uo-getjournal"></a>
### [UO.GetJournal](UO-Topic-journal#uo-getjournal)

[Journal](UO-Topic-journal)

Читає текст рядка за поточним індексом та вибирає цей запис для GetFoundedText/Line*.


<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](UO-Topic-journal#uo-getjournalcolor)

[Journal](UO-Topic-journal)

Читає поле hue рядка за поточним індексом, не змінюючи вибраний запис.


<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](UO-Topic-journal#uo-getjournalserial)

[Journal](UO-Topic-journal)

Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.


<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](UO-Topic-speech-chat#uo-globalchatactivechannel)

[Мова та чат](UO-Topic-speech-chat)

Читає ChatManager.CurrentChannelName.


<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](UO-Topic-speech-chat#uo-globalchatchannelslist)

[Мова та чат](UO-Topic-speech-chat)

Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).


<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](UO-Topic-speech-chat#uo-globalchatjoinchannel)

[Мова та чат](UO-Topic-speech-chat)

Запитує вхід до каналу глобального чату.


<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](UO-Topic-speech-chat#uo-globalchatleavechannel)

[Мова та чат](UO-Topic-speech-chat)

Запитує вихід із каналу глобального чату.


<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](UO-Topic-speech-chat#uo-globalchatsendmsg)

[Мова та чат](UO-Topic-speech-chat)

Надсилає повідомлення до глобального чату.


<a id="api-uo-highjournal"></a>
### [UO.HighJournal](UO-Topic-journal#uo-highjournal)

[Journal](UO-Topic-journal)

Повертає максимальний доступний індекс журналу.


<a id="api-uo-injournal"></a>
### [UO.InJournal](UO-Topic-journal#uo-injournal)

[Journal](UO-Topic-journal)

Шукає повідомлення у локальному журналі та зберігає знайдений запис із її полями.


<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](UO-Topic-journal#uo-injournalbetweentimes)

[Journal](UO-Topic-journal)

Шукає рядок між двома мітками часу виконання та зберігає найновіший відповідний запис.


<a id="api-uo-journal"></a>
### [UO.Journal](UO-Topic-journal#uo-journal)

[Journal](UO-Topic-journal)

Читає текст рядка за поточним індексом та вибирає цей запис для GetFoundedText/Line*.


<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](UO-Topic-journal#uo-journalcolor)

[Journal](UO-Topic-journal)

Читає поле hue рядка за поточним індексом, не змінюючи вибраний запис.


<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](UO-Topic-journal#uo-journalserial)

[Journal](UO-Topic-journal)

Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.


<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](UO-Topic-journal#uo-journaltimer)

[Journal](UO-Topic-journal)

Читає поле timestamp рядка за поточним індексом, не змінюючи вибраний запис.


<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](UO-Topic-journal#uo-lastjournalmessage)

[Journal](UO-Topic-journal)

Читає текст нового запису локального журналу.


<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](UO-Topic-journal#uo-lastmessage)

[Journal](UO-Topic-journal)

Читає текст нового запису локального журналу.


<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](UO-Topic-journal#uo-linetextcolor)

[Journal](UO-Topic-journal)

Повертає числовий колір вибраного запису журналу.


<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](UO-Topic-journal#uo-linetextfont)

[Journal](UO-Topic-journal)

Повертає шрифт вибраного запису журналу.


<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](UO-Topic-journal#uo-lowjournal)

[Journal](UO-Topic-journal)

Повертає доступний мінімальний індекс журналу.


<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](UO-Topic-party#uo-partyprivatemessageto)

[Група](UO-Topic-party)

Надсилає приватне повідомлення учаснику групи.


<a id="api-uo-print"></a>
### [UO.Print](UO-Topic-client-ui#uo-print)

[Client UI](UO-Topic-client-ui)

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.


<a id="api-uo-sayu"></a>
### [UO.SayU](UO-Topic-speech-chat#uo-sayu)

[Мова та чат](UO-Topic-speech-chat)

Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.


<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](UO-Topic-client-ui#uo-serverprint)

[Client UI](UO-Topic-client-ui)

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.


<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](UO-Topic-journal#uo-setjournalline)

[Journal](UO-Topic-journal)

Змінює текст рядка; окрема одноаргументна форма задає нижню межу пошуку.


<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](UO-Topic-client-ui#uo-showjournal)

[Client UI](UO-Topic-client-ui)

Відкриває локальне вікно журналу клієнта.


<a id="api-uo-textprint"></a>
### [UO.TextPrint](UO-Topic-client-ui#uo-textprint)

[Client UI](UO-Topic-client-ui)

Додає рядок до локального текстового вікна та відкриває його.


<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](UO-Topic-speech-chat#uo-uoamessage)

[Мова та чат](UO-Topic-speech-chat)

Друкує локальне повідомлення ClassicUO з ​​hue, встановленим UO.FontColor. Підходить для повідомлень скрипту про запаси, стан маршруту або завершення етапу.


<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](UO-Topic-speech-chat#uo-uosaycolor)

[Мова та чат](UO-Topic-speech-chat)

Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.


<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](UO-Topic-journal-Part-2#uo-waitingforjournaltext)

[Journal](UO-Topic-journal)

Очікує текст із додатковими режимами порівняння та необов'язковим запуском навички/предмету.


<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](UO-Topic-journal-Part-2#uo-waitjournalline)

[Journal](UO-Topic-journal)

Очікує відповідне повідомлення у локальному журналі.


<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](UO-Topic-journal-Part-2#uo-waitjournallinesystem)

[Journal](UO-Topic-journal)

Очікує відповідне повідомлення з ім'ям автора System.
