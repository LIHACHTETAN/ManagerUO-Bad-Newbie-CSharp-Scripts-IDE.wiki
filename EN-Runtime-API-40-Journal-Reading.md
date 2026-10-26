[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# Runtime API - Read log

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](EN-UO-Topic-journal#uoaddtojournal)

[Journal](EN-UO-Topic-journal)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](EN-UO-Topic-journal#uoaddtosystemjournal)

[Journal](EN-UO-Topic-journal)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](EN-UO-Topic-journal#uoaddtosystemjournalex)

[Journal](EN-UO-Topic-journal)

Outputs a local line to the game window and log with an approximate display of the specified design. Useful for distinguishable script diagnostic messages.


<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](EN-UO-Topic-journal#uochangejournallength)

[Journal](EN-UO-Topic-journal)

Changes the client log history limit that is retained.


<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](EN-UO-Topic-journal#uoclearjournal)

[Journal](EN-UO-Topic-journal)

Removes lines from the shared local log.


<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](EN-UO-Topic-journal#uoclearsystemjournal)

[Journal](EN-UO-Topic-journal)

Removes lines with author name System.


<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](EN-UO-Topic-client-ui#uoclientprint)

[Client UI](EN-UO-Topic-client-ui)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](EN-UO-Topic-client-ui#uocolorprint)

[Client UI](EN-UO-Topic-client-ui)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](EN-UO-Topic-client-ui#uoconsoleprint)

[Client UI](EN-UO-Topic-client-ui)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](EN-UO-Topic-journal#uodeletejournal)

[Journal](EN-UO-Topic-journal)

Removes lines from the shared local log.


<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](EN-UO-Topic-gumps#uogetgumptextlines)

[Gump windows](EN-UO-Topic-gumps)

Returns non-empty texts of labels, HTML, input fields and labels of server gump switches.


<a id="api-uo-getjournal"></a>
### [UO.GetJournal](EN-UO-Topic-journal#uogetjournal)

[Journal](EN-UO-Topic-journal)

Reads the text of a line at the current index and selects that entry for GetFoundedText/Line*.


<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](EN-UO-Topic-journal#uogetjournalcolor)

[Journal](EN-UO-Topic-journal)

Reads the hue field of a row at the current index without changing the selected entry.


<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](EN-UO-Topic-journal#uogetjournalserial)

[Journal](EN-UO-Topic-journal)

Reads the serial field of a row at the current index without changing the selected entry.


<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](EN-UO-Topic-speech-chat#uoglobalchatactivechannel)

[Speech & Chat](EN-UO-Topic-speech-chat)

Reads ChatManager.CurrentChannelName.


<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](EN-UO-Topic-speech-chat#uoglobalchatchannelslist)

[Speech & Chat](EN-UO-Topic-speech-chat)

Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).


<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](EN-UO-Topic-speech-chat#uoglobalchatjoinchannel)

[Speech & Chat](EN-UO-Topic-speech-chat)

Requests entry into the global chat channel.


<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](EN-UO-Topic-speech-chat#uoglobalchatleavechannel)

[Speech & Chat](EN-UO-Topic-speech-chat)

Requests to leave the global chat channel.


<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](EN-UO-Topic-speech-chat#uoglobalchatsendmsg-1)

[Speech & Chat](EN-UO-Topic-speech-chat)

Sends a message to the global chat.


<a id="api-uo-highjournal"></a>
### [UO.HighJournal](EN-UO-Topic-journal#uohighjournal)

[Journal](EN-UO-Topic-journal)

Returns the maximum available log index.


<a id="api-uo-injournal"></a>
### [UO.InJournal](EN-UO-Topic-journal#uoinjournal-1)

[Journal](EN-UO-Topic-journal)

Searches for a message in the local log and saves the found record with its fields.


<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](EN-UO-Topic-journal#uoinjournalbetweentimes)

[Journal](EN-UO-Topic-journal)

Searches for a string between two execution timestamps and stores the newest matching entry.


<a id="api-uo-journal"></a>
### [UO.Journal](EN-UO-Topic-journal#uojournal)

[Journal](EN-UO-Topic-journal)

Reads the text of a line at the current index and selects that entry for GetFoundedText/Line*.


<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](EN-UO-Topic-journal#uojournalcolor)

[Journal](EN-UO-Topic-journal)

Reads the hue field of a row at the current index without changing the selected entry.


<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](EN-UO-Topic-journal#uojournalserial)

[Journal](EN-UO-Topic-journal)

Reads the serial field of a row at the current index without changing the selected entry.


<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](EN-UO-Topic-journal#uojournaltimer)

[Journal](EN-UO-Topic-journal)

Reads the timestamp field of a row at the current index without changing the selected entry.


<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](EN-UO-Topic-journal#uolastjournalmessage)

[Journal](EN-UO-Topic-journal)

Reads the text of the newest local log entry.


<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](EN-UO-Topic-journal#uolastmessage)

[Journal](EN-UO-Topic-journal)

Reads the text of the newest local log entry.


<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](EN-UO-Topic-journal#uolinetextcolor)

[Journal](EN-UO-Topic-journal)

Returns the numeric color of the selected log entry.


<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](EN-UO-Topic-journal#uolinetextfont)

[Journal](EN-UO-Topic-journal)

Returns the font of the selected log entry.


<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](EN-UO-Topic-journal#uolowjournal)

[Journal](EN-UO-Topic-journal)

Returns the minimum available log index.


<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](EN-UO-Topic-party#uopartyprivatemessageto)

[Party](EN-UO-Topic-party)

Sends a private message to a group member.


<a id="api-uo-print"></a>
### [UO.Print](EN-UO-Topic-client-ui#uoprint-1)

[Client UI](EN-UO-Topic-client-ui)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-sayu"></a>
### [UO.SayU](EN-UO-Topic-speech-chat#uosayu)

[Speech & Chat](EN-UO-Topic-speech-chat)

Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.


<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](EN-UO-Topic-client-ui#uoserverprint)

[Client UI](EN-UO-Topic-client-ui)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](EN-UO-Topic-journal#uosetjournalline)

[Journal](EN-UO-Topic-journal)

Changes the text of a line; a separate one-argument form specifies the lower bound of the search.


<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](EN-UO-Topic-client-ui#uoshowjournal)

[Client UI](EN-UO-Topic-client-ui)

Opens a local client log window.


<a id="api-uo-textprint"></a>
### [UO.TextPrint](EN-UO-Topic-client-ui#uotextprint)

[Client UI](EN-UO-Topic-client-ui)

Adds a line to a local text window and opens it.


<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](EN-UO-Topic-speech-chat#uouoamessage)

[Speech & Chat](EN-UO-Topic-speech-chat)

Prints a local message in ClassicUO with hue set to UO.FontColor. Suitable for script notifications about inventory, route status or stage completion.


<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](EN-UO-Topic-speech-chat#uouosaycolor)

[Speech & Chat](EN-UO-Topic-speech-chat)

Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.


<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](EN-UO-Topic-journal-Part-2#uowaitingforjournaltext)

[Journal](EN-UO-Topic-journal)

Expects text with additional comparison modes and optional skill/item launch.


<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](EN-UO-Topic-journal-Part-2#uowaitjournalline)

[Journal](EN-UO-Topic-journal)

Waits for a suitable message in the local log.


<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](EN-UO-Topic-journal-Part-2#uowaitjournallinesystem)

[Journal](EN-UO-Topic-journal)

Waits for a suitable message with the name of the author System.
