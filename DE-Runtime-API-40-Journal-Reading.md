[Українська](Runtime-API-40-Journal-Reading) · [Русский](RU-Runtime-API-40-Journal-Reading) · [English](EN-Runtime-API-40-Journal-Reading) · [Deutsch](DE-Runtime-API-40-Journal-Reading) · [Français](FR-Runtime-API-40-Journal-Reading) · [Italiano](IT-Runtime-API-40-Journal-Reading) · [Español](ES-Runtime-API-40-Journal-Reading) · [繁體中文](ZH-TW-Runtime-API-40-Journal-Reading) · [日本語](JA-Runtime-API-40-Journal-Reading) · [한국어](KO-Runtime-API-40-Journal-Reading)

# Laufzeit API – Protokoll lesen

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-addtojournal"></a>
### [UO.AddToJournal](DE-UO-Topic-journal#uo-addtojournal)

[Journal](DE-UO-Topic-journal)

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.


<a id="api-uo-addtosystemjournal"></a>
### [UO.AddToSystemJournal](DE-UO-Topic-journal#uo-addtosystemjournal)

[Journal](DE-UO-Topic-journal)

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.


<a id="api-uo-addtosystemjournalex"></a>
### [UO.AddToSystemJournalEx](DE-UO-Topic-journal#uo-addtosystemjournalex)

[Journal](DE-UO-Topic-journal)

Gibt eine lokale Zeile an das Spielfenster und Protokoll mit einer ungefähren Anzeige des angegebenen Designs aus. Nützlich für unterscheidbare Skriptdiagnosemeldungen.


<a id="api-uo-changejournallength"></a>
### [UO.ChangeJournalLength](DE-UO-Topic-journal#uo-changejournallength)

[Journal](DE-UO-Topic-journal)

Ändert den Grenzwert für den Client-Protokollverlauf, der beibehalten wird.


<a id="api-uo-clearjournal"></a>
### [UO.ClearJournal](DE-UO-Topic-journal#uo-clearjournal)

[Journal](DE-UO-Topic-journal)

Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll.


<a id="api-uo-clearsystemjournal"></a>
### [UO.ClearSystemJournal](DE-UO-Topic-journal#uo-clearsystemjournal)

[Journal](DE-UO-Topic-journal)

Entfernt Zeilen mit dem Autorennamen System.


<a id="api-uo-clientprint"></a>
### [UO.ClientPrint](DE-UO-Topic-client-ui#uo-clientprint)

[Client UI](DE-UO-Topic-client-ui)

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.


<a id="api-uo-colorprint"></a>
### [UO.ColorPrint](DE-UO-Topic-client-ui#uo-colorprint)

[Client UI](DE-UO-Topic-client-ui)

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.


<a id="api-uo-consoleprint"></a>
### [UO.ConsolePrint](DE-UO-Topic-client-ui#uo-consoleprint)

[Client UI](DE-UO-Topic-client-ui)

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.


<a id="api-uo-deletejournal"></a>
### [UO.DeleteJournal](DE-UO-Topic-journal#uo-deletejournal)

[Journal](DE-UO-Topic-journal)

Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll.


<a id="api-uo-getgumptextlines"></a>
### [UO.GetGumpTextLines](DE-UO-Topic-gumps#uo-getgumptextlines)

[Gump-Fenster](DE-UO-Topic-gumps)

Gibt nicht leere Texte von Beschriftungen, HTML, Eingabefeldern und Beschriftungen von Server-Gump-Schaltern zurück.


<a id="api-uo-getjournal"></a>
### [UO.GetJournal](DE-UO-Topic-journal#uo-getjournal)

[Journal](DE-UO-Topic-journal)

Liest den Text einer Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Zeile* aus.


<a id="api-uo-getjournalcolor"></a>
### [UO.GetJournalColor](DE-UO-Topic-journal#uo-getjournalcolor)

[Journal](DE-UO-Topic-journal)

Liest das hue-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.


<a id="api-uo-getjournalserial"></a>
### [UO.GetJournalSerial](DE-UO-Topic-journal#uo-getjournalserial)

[Journal](DE-UO-Topic-journal)

Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.


<a id="api-uo-globalchatactivechannel"></a>
### [UO.GlobalChatActiveChannel](DE-UO-Topic-speech-chat#uo-globalchatactivechannel)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Liest ChatManager.CurrentChannelName.


<a id="api-uo-globalchatchannelslist"></a>
### [UO.GlobalChatChannelsList](DE-UO-Topic-speech-chat#uo-globalchatchannelslist)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück.


<a id="api-uo-globalchatjoinchannel"></a>
### [UO.GlobalChatJoinChannel](DE-UO-Topic-speech-chat#uo-globalchatjoinchannel)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Fordert den Zugang zum globalen Chat-Kanal an.


<a id="api-uo-globalchatleavechannel"></a>
### [UO.GlobalChatLeaveChannel](DE-UO-Topic-speech-chat#uo-globalchatleavechannel)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Anfragen zum Verlassen des globalen Chat-Kanals.


<a id="api-uo-globalchatsendmsg"></a>
### [UO.GlobalChatSendMsg](DE-UO-Topic-speech-chat#uo-globalchatsendmsg)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Sendet eine Nachricht an den globalen Chat.


<a id="api-uo-highjournal"></a>
### [UO.HighJournal](DE-UO-Topic-journal#uo-highjournal)

[Journal](DE-UO-Topic-journal)

Gibt den maximal verfügbaren Protokollindex zurück.


<a id="api-uo-injournal"></a>
### [UO.InJournal](DE-UO-Topic-journal#uo-injournal)

[Journal](DE-UO-Topic-journal)

Sucht im lokalen Protokoll nach einer Nachricht und speichert den gefundenen Datensatz mit seinen Feldern.


<a id="api-uo-injournalbetweentimes"></a>
### [UO.InJournalBetweenTimes](DE-UO-Topic-journal#uo-injournalbetweentimes)

[Journal](DE-UO-Topic-journal)

Sucht nach einer Zeichenfolge zwischen zwei Ausführungszeitstempeln und speichert den neuesten übereinstimmenden Eintrag.


<a id="api-uo-journal"></a>
### [UO.Journal](DE-UO-Topic-journal#uo-journal)

[Journal](DE-UO-Topic-journal)

Liest den Text einer Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Zeile* aus.


<a id="api-uo-journalcolor"></a>
### [UO.JournalColor](DE-UO-Topic-journal#uo-journalcolor)

[Journal](DE-UO-Topic-journal)

Liest das hue-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.


<a id="api-uo-journalserial"></a>
### [UO.JournalSerial](DE-UO-Topic-journal#uo-journalserial)

[Journal](DE-UO-Topic-journal)

Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.


<a id="api-uo-journaltimer"></a>
### [UO.JournalTimer](DE-UO-Topic-journal#uo-journaltimer)

[Journal](DE-UO-Topic-journal)

Liest das Zeitstempelfeld einer Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.


<a id="api-uo-lastjournalmessage"></a>
### [UO.LastJournalMessage](DE-UO-Topic-journal#uo-lastjournalmessage)

[Journal](DE-UO-Topic-journal)

Liest den Text des neuesten lokalen Protokolleintrags.


<a id="api-uo-lastmessage"></a>
### [UO.LastMessage](DE-UO-Topic-journal#uo-lastmessage)

[Journal](DE-UO-Topic-journal)

Liest den Text des neuesten lokalen Protokolleintrags.


<a id="api-uo-linetextcolor"></a>
### [UO.LineTextColor](DE-UO-Topic-journal#uo-linetextcolor)

[Journal](DE-UO-Topic-journal)

Gibt die numerische Farbe des ausgewählten Protokolleintrags zurück.


<a id="api-uo-linetextfont"></a>
### [UO.LineTextFont](DE-UO-Topic-journal#uo-linetextfont)

[Journal](DE-UO-Topic-journal)

Gibt die Schriftart des ausgewählten Protokolleintrags zurück.


<a id="api-uo-lowjournal"></a>
### [UO.LowJournal](DE-UO-Topic-journal#uo-lowjournal)

[Journal](DE-UO-Topic-journal)

Gibt den minimal verfügbaren Protokollindex zurück.


<a id="api-uo-partyprivatemessageto"></a>
### [UO.PartyPrivateMessageTo](DE-UO-Topic-party#uo-partyprivatemessageto)

[Gruppe](DE-UO-Topic-party)

Sendet eine private Nachricht an ein Gruppenmitglied.


<a id="api-uo-print"></a>
### [UO.Print](DE-UO-Topic-client-ui#uo-print)

[Client UI](DE-UO-Topic-client-ui)

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.


<a id="api-uo-sayu"></a>
### [UO.SayU](DE-UO-Topic-speech-chat#uo-sayu)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Sendet die normale Sprache des Charakters an den Server: zum Beispiel eine Adresse an einen Bankier oder einen Befehl an ein Haustier.


<a id="api-uo-serverprint"></a>
### [UO.ServerPrint](DE-UO-Topic-client-ui#uo-serverprint)

[Client UI](DE-UO-Topic-client-ui)

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.


<a id="api-uo-setjournalline"></a>
### [UO.SetJournalLine](DE-UO-Topic-journal#uo-setjournalline)

[Journal](DE-UO-Topic-journal)

Ändert den Text einer Zeile; Ein separates Formular mit einem Argument gibt die Untergrenze der Suche an.


<a id="api-uo-showjournal"></a>
### [UO.ShowJournal](DE-UO-Topic-client-ui#uo-showjournal)

[Client UI](DE-UO-Topic-client-ui)

Öffnet ein lokales Client-Protokollfenster.


<a id="api-uo-textprint"></a>
### [UO.TextPrint](DE-UO-Topic-client-ui#uo-textprint)

[Client UI](DE-UO-Topic-client-ui)

Fügt eine Zeile zu einem lokalen Textfenster hinzu und öffnet es.


<a id="api-uo-uoamessage"></a>
### [UO.UOAMessage](DE-UO-Topic-speech-chat#uo-uoamessage)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Druckt eine lokale Nachricht bei ClassicUO, wobei hue auf UO.FontColor gesetzt ist. Geeignet für Skriptbenachrichtigungen über Inventar, Routenstatus oder Etappenabschluss.


<a id="api-uo-uosaycolor"></a>
### [UO.UOSayColor](DE-UO-Topic-speech-chat#uo-uosaycolor)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Sendet die normale Sprache des Charakters an den Server: zum Beispiel eine Adresse an einen Bankier oder einen Befehl an ein Haustier.


<a id="api-uo-waitingforjournaltext"></a>
### [UO.WaitingForJournalText](DE-UO-Topic-journal-Part-2#uo-waitingforjournaltext)

[Journal](DE-UO-Topic-journal)

Erwartet Text mit zusätzlichen Vergleichsmodi und optionalem Fertigkeits-/Gegenstandsstart.


<a id="api-uo-waitjournalline"></a>
### [UO.WaitJournalLine](DE-UO-Topic-journal-Part-2#uo-waitjournalline)

[Journal](DE-UO-Topic-journal)

Wartet auf eine passende Meldung im lokalen Protokoll.


<a id="api-uo-waitjournallinesystem"></a>
### [UO.WaitJournalLineSystem](DE-UO-Topic-journal-Part-2#uo-waitjournallinesystem)

[Journal](DE-UO-Topic-journal)

Wartet auf eine passende Nachricht mit dem Namen des Autors System.
