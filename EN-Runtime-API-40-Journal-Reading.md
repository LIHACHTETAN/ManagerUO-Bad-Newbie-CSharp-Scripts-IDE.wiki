[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# Runtime API - Read log

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](EN-UO-Topic-journal#uo-addtojournal)

[Journal](EN-UO-Topic-journal)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](EN-UO-Topic-journal#uo-addtosystemjournal)

[Journal](EN-UO-Topic-journal)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](EN-UO-Topic-journal#uo-addtosystemjournalex)

[Journal](EN-UO-Topic-journal)

Outputs a local line to the game window and log with an approximate display of the specified design. Useful for distinguishable script diagnostic messages.


<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](EN-UO-Topic-journal#uo-changejournallength)

[Journal](EN-UO-Topic-journal)

Changes the client log history limit that is retained.


<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](EN-UO-Topic-journal#uo-clearjournal)

[Journal](EN-UO-Topic-journal)

Removes lines from the shared local log.


<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](EN-UO-Topic-journal#uo-clearsystemjournal)

[Journal](EN-UO-Topic-journal)

Removes lines with author name System.


<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](EN-UO-Topic-client-ui#uo-clientprint)

[Client UI](EN-UO-Topic-client-ui)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](EN-UO-Topic-client-ui#uo-colorprint)

[Client UI](EN-UO-Topic-client-ui)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](EN-UO-Topic-client-ui#uo-consoleprint)

[Client UI](EN-UO-Topic-client-ui)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](EN-UO-Topic-journal#uo-deletejournal)

[Journal](EN-UO-Topic-journal)

Removes lines from the shared local log.


<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](EN-UO-Topic-gumps#uo-getgumptextlines)

[Gump windows](EN-UO-Topic-gumps)

Returns non-empty texts of labels, HTML, input fields and labels of server gump switches.


<a id="api-uo-getjournal"></a>
### [UO.GetJournal](EN-UO-Topic-journal#uo-getjournal)

[Journal](EN-UO-Topic-journal)

Reads the text of a line at the current index and selects that entry for GetFoundedText/Line*.


<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](EN-UO-Topic-journal#uo-getjournalcolor)

[Journal](EN-UO-Topic-journal)

Reads the hue field of a row at the current index without changing the selected entry.


<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](EN-UO-Topic-journal#uo-getjournalserial)

[Journal](EN-UO-Topic-journal)

Reads the serial field of a row at the current index without changing the selected entry.


<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](EN-UO-Topic-speech-chat#uo-globalchatactivechannel)

[Speech & Chat](EN-UO-Topic-speech-chat)

Reads ChatManager.CurrentChannelName.


<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](EN-UO-Topic-speech-chat#uo-globalchatchannelslist)

[Speech & Chat](EN-UO-Topic-speech-chat)

Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).


<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](EN-UO-Topic-speech-chat#uo-globalchatjoinchannel)

[Speech & Chat](EN-UO-Topic-speech-chat)

Requests entry into the global chat channel.


<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](EN-UO-Topic-speech-chat#uo-globalchatleavechannel)

[Speech & Chat](EN-UO-Topic-speech-chat)

Requests to leave the global chat channel.


<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](EN-UO-Topic-speech-chat#uo-globalchatsendmsg)

[Speech & Chat](EN-UO-Topic-speech-chat)

Sends a message to the global chat.


<a id="api-uo-highjournal"></a>
### [UO.HighJournal](EN-UO-Topic-journal#uo-highjournal)

[Journal](EN-UO-Topic-journal)

Returns the maximum available log index.


<a id="api-uo-injournal"></a>
### [UO.InJournal](EN-UO-Topic-journal#uo-injournal)

[Journal](EN-UO-Topic-journal)

Searches for a message in the local log and saves the found record with its fields.


<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](EN-UO-Topic-journal#uo-injournalbetweentimes)

[Journal](EN-UO-Topic-journal)

Searches for a string between two execution timestamps and stores the newest matching entry.


<a id="api-uo-journal"></a>
### [UO.Journal](EN-UO-Topic-journal#uo-journal)

[Journal](EN-UO-Topic-journal)

Reads the text of a line at the current index and selects that entry for GetFoundedText/Line*.


<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](EN-UO-Topic-journal#uo-journalcolor)

[Journal](EN-UO-Topic-journal)

Reads the hue field of a row at the current index without changing the selected entry.


<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](EN-UO-Topic-journal#uo-journalserial)

[Journal](EN-UO-Topic-journal)

Reads the serial field of a row at the current index without changing the selected entry.


<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](EN-UO-Topic-journal#uo-journaltimer)

[Journal](EN-UO-Topic-journal)

Reads the timestamp field of a row at the current index without changing the selected entry.


<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](EN-UO-Topic-journal#uo-lastjournalmessage)

[Journal](EN-UO-Topic-journal)

Reads the text of the newest local log entry.


<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](EN-UO-Topic-journal#uo-lastmessage)

[Journal](EN-UO-Topic-journal)

Reads the text of the newest local log entry.


<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](EN-UO-Topic-journal#uo-linetextcolor)

[Journal](EN-UO-Topic-journal)

Returns the numeric color of the selected log entry.


<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](EN-UO-Topic-journal#uo-linetextfont)

[Journal](EN-UO-Topic-journal)

Returns the font of the selected log entry.


<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](EN-UO-Topic-journal#uo-lowjournal)

[Journal](EN-UO-Topic-journal)

Returns the minimum available log index.


<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](EN-UO-Topic-party#uo-partyprivatemessageto)

[Party](EN-UO-Topic-party)

Sends a private message to a group member.


<a id="api-uo-print"></a>
### [UO.Print](EN-UO-Topic-client-ui#uo-print)

[Client UI](EN-UO-Topic-client-ui)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-sayu"></a>
### [UO.SayU](EN-UO-Topic-speech-chat#uo-sayu)

[Speech & Chat](EN-UO-Topic-speech-chat)

Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.


<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](EN-UO-Topic-client-ui#uo-serverprint)

[Client UI](EN-UO-Topic-client-ui)

Shows a local message about script progress or stopping condition. You see it, not other players.


<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](EN-UO-Topic-journal#uo-setjournalline)

[Journal](EN-UO-Topic-journal)

Changes the text of a line; a separate one-argument form specifies the lower bound of the search.


<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](EN-UO-Topic-client-ui#uo-showjournal)

[Client UI](EN-UO-Topic-client-ui)

Opens a local client log window.


<a id="api-uo-textprint"></a>
### [UO.TextPrint](EN-UO-Topic-client-ui#uo-textprint)

[Client UI](EN-UO-Topic-client-ui)

Adds a line to a local text window and opens it.


<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](EN-UO-Topic-speech-chat#uo-uoamessage)

[Speech & Chat](EN-UO-Topic-speech-chat)

Prints a local message in ClassicUO with hue set to UO.FontColor. Suitable for script notifications about inventory, route status or stage completion.


<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](EN-UO-Topic-speech-chat#uo-uosaycolor)

[Speech & Chat](EN-UO-Topic-speech-chat)

Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.


<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](EN-UO-Topic-journal-Part-2#uo-waitingforjournaltext)

[Journal](EN-UO-Topic-journal)

Expects text with additional comparison modes and optional skill/item launch.


<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](EN-UO-Topic-journal-Part-2#uo-waitjournalline)

[Journal](EN-UO-Topic-journal)

Waits for a suitable message in the local log.


<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](EN-UO-Topic-journal-Part-2#uo-waitjournallinesystem)

[Journal](EN-UO-Topic-journal)

Waits for a suitable message with the name of the author System.
