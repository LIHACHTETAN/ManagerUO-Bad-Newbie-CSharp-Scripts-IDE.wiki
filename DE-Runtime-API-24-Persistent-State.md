[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Laufzeit API – Persistenter Zustand

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-adddir"></a>
### [UO.AddDir](DE-UO-Topic-movement#uoadddir)

[Bewegung](DE-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-addfigure"></a>
### [UO.AddFigure](DE-UO-Topic-client-ui#uoaddfigure)

[Client UI](DE-UO-Topic-client-ui)

Fügt der ClassicUO-Weltkarte eine lokale Figur hinzu und gibt ihre ID zurück. Die Zahl wird clientseitig gespeichert, der Spielserver wird nicht benachrichtigt.


<a id="api-uo-addgate"></a>
### [UO.AddGate](DE-UO-Topic-magic#uoaddgate)

[Magie](DE-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-alarm"></a>
### [UO.Alarm](DE-UO-Topic-sound-visual-environment#uoalarm)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Gibt das Wort Alarm im lokalen ClassicUO-Syslog aus. Wird als Hinweis zum Eintreten einer Bedingung im Skript verwendet.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](DE-UO-Topic-movement#uoalwaysrun)

[Bewegung](DE-UO-Topic-movement)

Liest oder ändert die konstante Laufeinstellung des aktuellen ClassicUO-Profils.


<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](DE-UO-Topic-diagnostics-introspection#uoapinameexists-1)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Überprüft die Registrierung des Namens der aufgerufenen nativen Funktion.


<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](DE-UO-Topic-diagnostics-introspection#uoapiparameterexists)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Prüft, ob ein Laufzeitwert oder ein benanntes Objekt registriert ist.


<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](DE-UO-Topic-diagnostics-introspection#uoapisignatureexists)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Testet die Registrierung eines Namens mit der angegebenen Anzahl von Argumenten.


<a id="api-uo-arm"></a>
### [UO.Arm](DE-UO-Topic-character#uoarm)

[Charakter](DE-UO-Topic-character)

Stellt einen zuvor gespeicherten, benannten Satz Waffen und Schilde wieder her.


<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](DE-UO-Topic-shops-vendors#uoautobuy)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Erstellt, aktualisiert oder löscht eine automatische Kaufregel in der Hauptstandardliste des aktuellen Bad Newbie-Profils. Der Befehl konfiguriert die zukünftige Verarbeitung des Angebots des NPC-Verkäufers; sagt nicht „Kaufen/Verkaufen“, eröffnet kein Geschäft und bestätigt die Transaktion nicht. Vollständiger Vorgang: [Einträge speichern](DE-Shop-Lists).


<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](DE-UO-Topic-shops-vendors#uoautobuyex)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Erstellt, aktualisiert oder löscht eine automatische Kaufregel in der Hauptstandardliste des aktuellen Bad Newbie-Profils. Der Befehl konfiguriert die zukünftige Verarbeitung des Angebots des NPC-Verkäufers; sagt nicht „Kaufen/Verkaufen“, eröffnet kein Geschäft und bestätigt die Transaktion nicht. Vollständiger Vorgang: [Einträge speichern](DE-Shop-Lists).


<a id="api-uo-autosell"></a>
### [UO.AutoSell](DE-UO-Topic-shops-vendors#uoautosell)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Erstellt, aktualisiert oder löscht eine automatische Verkaufsregel in der Hauptstandardliste des aktuellen Bad Newbie-Profils. Der Befehl konfiguriert die zukünftige Verarbeitung des Angebots des NPC-Verkäufers; sagt nicht „Kaufen/Verkaufen“, eröffnet kein Geschäft und bestätigt die Transaktion nicht. Vollständiger Vorgang: [Einträge speichern](DE-Shop-Lists).


<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](DE-UO-Topic-combat#uobandageself)

[Kampf](DE-UO-Topic-combat)

Platziert den Charakter als UO.Wait-Ziel und verwendet einen aus dem Rucksack ausgewählten Verband vom Typ `0x0E21`. Der Vorgang wird vom Client gesendet und vom Server asynchron ausgeführt.


<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](DE-UO-Topic-books#uobooksetheader)

[Bücher](DE-UO-Topic-books)

Gibt den Titel und den Autor des geöffneten bearbeitbaren Buchs an.


<a id="api-uo-bow"></a>
### [UO.Bow](DE-UO-Topic-speech-chat#uobow)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Sendet die Aktion des Bogencharakters über GameActions.EmoteAction.


<a id="api-uo-buy"></a>
### [UO.Buy](DE-UO-Topic-shops-vendors#uobuy)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Erstellt, aktualisiert oder löscht eine automatische Kaufregel in der Hauptstandardliste des aktuellen Bad Newbie-Profils. Der Befehl konfiguriert die zukünftige Verarbeitung des Angebots des NPC-Verkäufers; sagt nicht „Kaufen/Verkaufen“, eröffnet kein Geschäft und bestätigt die Transaktion nicht. Vollständiger Vorgang: [Einträge speichern](DE-Shop-Lists).


<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](DE-UO-Topic-mobiles#uocanchangename)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Überprüft das bekannte Zeichen des Clients für die Fähigkeit, mobile umzubenennen.


<a id="api-uo-checklag"></a>
### [UO.CheckLag](DE-UO-Topic-client-connection#uochecklag)

[Client & Verbindung](DE-UO-Topic-client-connection)

Überprüft, ob innerhalb der vorgegebenen Zeit eine neue Antwort vom Spieleserver empfangen wurde. Praktisch, bevor das Skript nach einer Netzwerkverzögerung fortgesetzt wird.


<a id="api-uo-checklos"></a>
### [UO.CheckLOS](DE-UO-Topic-world-geometry#uochecklos)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Überprüft die lokale Passierbarkeit einer Linie zwischen zwei Kartenpunkten über CheckPortableLineOfSight.


<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](DE-UO-Topic-client-ui#uocircletrans)

[Client UI](DE-UO-Topic-client-ui)

Liest oder ändert die Transparenzkreiseinstellung des aktiven Profils.


<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](DE-UO-Topic-client-ui#uoclearfigures)

[Client UI](DE-UO-Topic-client-ui)

Löscht alle benutzerdefinierten Kartenformen und ihre Laufzeiteinträge.


<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](DE-UO-Topic-client-ui#uoclearinfowindow)

[Client UI](DE-UO-Topic-client-ui)

Löscht die Zeilen des Client-Textfensters.


<a id="api-uo-closeuo"></a>
### [UO.CloseUO](DE-UO-Topic-client-connection#uocloseuo)

[Client & Verbindung](DE-UO-Topic-client-connection)

Fordert die aktuelle Clientanwendung zum Beenden über Client.Game.Exit auf.


<a id="api-uo-concolor"></a>
### [UO.ConColor](DE-UO-Topic-client-ui#uoconcolor)

[Client UI](DE-UO-Topic-client-ui)

Setzt UO hue für nachfolgende Systemmeldungen dieser Skriptlaufzeit.


<a id="api-uo-connect"></a>
### [UO.Connect](DE-UO-Topic-client-connection#uoconnect)

[Client & Verbindung](DE-UO-Topic-client-connection)

Fordert eine Verbindung oder erneute Verbindung der aktuellen Clientsitzung an.


<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](DE-UO-Topic-menus-context-menus#uoconsoleentryreply)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Antwortet mit Text auf die Eingabeaufforderung des aktiven Servers über MessageManager.SendServerPromptResponse.


<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](DE-UO-Topic-menus-context-menus#uoconsoleentryunicodereply)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Antwortet mit Text auf die Eingabeaufforderung des aktiven Servers über MessageManager.SendServerPromptResponse.


<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](DE-UO-Topic-world-geometry#uoconvertintegertoflags)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Analysiert eine numerische Maske von Kachelflags in ein Array von Aufzählungsnamen TileFlag.


<a id="api-uo-disarm"></a>
### [UO.Disarm](DE-UO-Topic-character#uodisarm)

[Charakter](DE-UO-Topic-character)

Entfernt Waffen und Schilde von den Händen: Ebenen 1 und 2. Beeinträchtigt die Kleidung nicht.


<a id="api-uo-disconnect"></a>
### [UO.Disconnect](DE-UO-Topic-client-connection#uodisconnect)

[Client & Verbindung](DE-UO-Topic-client-connection)

Trennt den aktuellen oder installierten Client-Transport und bereitet Skripts für die erneute Verbindung vor.


<a id="api-uo-dismount"></a>
### [UO.Dismount](DE-UO-Topic-character#uodismount)

[Charakter](DE-UO-Topic-character)

Steigen Sie vom Pferd und stecken Sie einen „Sattel“ in Ihren Rucksack – einen Gegenstand, der mit dem Pferd verbunden ist.

<a id="api-uo-dist"></a>
### [UO.Dist](DE-UO-Topic-world-geometry#uodist)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Berechnet den Abstand in Zellen zwischen zwei Weltpunkten: der größte der absoluten Unterschiede zwischen X und Y.


<a id="api-uo-drag"></a>
### [UO.Drag](DE-UO-Topic-items#uodrag)

[Gegenstände](DE-UO-Topic-items)

Bringt ein bestimmtes Element zum Cursor; Ein separates Formular mit vier Argumenten zieht die Maus in einem Windows-Fenster.


<a id="api-uo-dump"></a>
### [UO.Dump](DE-UO-Topic-diagnostics-introspection#uodump)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Druckt einen Diagnose-Snapshot eines dem Client bekannten Objekts.


<a id="api-uo-dye"></a>
### [UO.Dye](DE-UO-Topic-items#uodye)

[Gegenstände](DE-UO-Topic-items)

Verwendet den übertragenen Farbgegenstand; Das zweite Argument gibt das Objekt UO.Wait-target vor.


<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](DE-UO-Topic-speech-chat#uoemoteaction)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Sendet den Namen der Zeichenaktion/Animationszeichenfolge an GameActions.EmoteAction.


<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](DE-UO-Topic-conversion-compatibility#uoeuo2id-1)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Dekodiert die EasyUO-Literalnotation in Basis 26 mit A=0.


<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](DE-UO-Topic-conversion-compatibility#uoeuo2inj)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Dekodiert die EasyUO-Literalnotation in Basis 26 mit A=0.


<a id="api-uo-exists"></a>
### [UO.Exists](DE-UO-Topic-items#uoexists)

[Gegenstände](DE-UO-Topic-items)

Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.


<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](DE-UO-Topic-diagnostics-introspection#uoextendedinfo)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Gibt vier Felder der aktuellen Clientverbindungskonfiguration zurück.


<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](DE-UO-Topic-client-ui#uofillinfowindow-1)

[Client UI](DE-UO-Topic-client-ui)

Fügt einem Textfenster eine Zeile hinzu und zeigt sie an.


<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](DE-UO-Topic-client-ui#uofillnewwindow)

[Client UI](DE-UO-Topic-client-ui)

Löscht das Textfenster, fügt eine Zeile hinzu und zeigt sie an.


<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](DE-UO-Topic-speech-chat#uofilterspeech)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Aktiviert oder deaktiviert den Client-Sprachfilter.


<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](DE-UO-Topic-sound-visual-environment#uofilterweather)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Aktiviert oder deaktiviert den Client-Wetterfilter.


<a id="api-uo-flying"></a>
### [UO.Flying](DE-UO-Topic-character#uoflying)

[Charakter](DE-UO-Topic-character)

Überprüft, ob der Charakter gerade fliegt. Dies wird normalerweise für Gargoyle benötigt: zum Beispiel vor dem Starten einer Route oder vor der Anforderung, einen Flug zu ermöglichen. Beantwortet die Frage „Fliegt mein Charakter jetzt?“ ohne Argument. Der Befehl liest nur den Status: Er ermöglicht weder das Fliegen, Landen noch das Bewegen des Charakters.


<a id="api-uo-fontcolor"></a>
### [UO.FontColor](DE-UO-Topic-client-ui#uofontcolor)

[Client UI](DE-UO-Topic-client-ui)

Setzt hue auf das nachfolgende lokale UO.UOAMessage dieses Skripts. Ändert nicht die Sprachfarbe des Charakters, das normale UO.Print-, InfoFindList- oder IDE-Thema.


<a id="api-uo-forget"></a>
### [UO.Forget](DE-UO-Topic-items#uoforget)

[Gegenstände](DE-UO-Topic-items)

Entfernt ohne Meldung den gespeicherten Namen aus Laufzeitobjekten.


<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](DE-UO-Topic-journal#uofoundedparamid)

[Journal](DE-UO-Topic-journal)

Gibt die Nummer der passenden Suchmusteralternative zurück.


<a id="api-uo-frozen"></a>
### [UO.Frozen](DE-UO-Topic-character#uofrozen)

[Charakter](DE-UO-Topic-character)

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.


<a id="api-uo-funrunning"></a>
### [UO.FunRunning](DE-UO-Topic-scripts-runtime#uofunrunning)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Prüft, ob der registrierte C#-Callback mit dem angegebenen Namen ausgeführt wird. Ergebnis 1 ermöglicht manuelle Pause; Eine abgeschlossene oder abgebrochene Aufgabe ergibt 0.


<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](DE-UO-Topic-client-connection#uogameserveripstring-1)

[Client & Verbindung](DE-UO-Topic-client-connection)

Liest die konfigurierte Serveradresse aus den globalen Einstellungen des Clients.


<a id="api-uo-getaltname"></a>
### [UO.GetAltName](DE-UO-Topic-items#uogetaltname)

[Gegenstände](DE-UO-Topic-items)

Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.


<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](DE-UO-Topic-shops-vendors#uogetautobuydelay)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Liest die aktuelle automatische Kaufverzögerung aus dem Kundenprofil.


<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](DE-UO-Topic-shops-vendors#uogetautoselldelay)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Liest die aktuelle automatische Verkaufsverzögerung aus dem Kundenprofil.


<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](DE-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

[Buffs & Effekte](DE-UO-Topic-buffs-effects)

Gibt einen Schnappschuss der Buff-Symbole des aktuellen Charakters zurück.


<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](DE-UO-Topic-localization#uogetcliloc-1)

[Lokalisierung](DE-UO-Topic-localization)

Liest den fertigen Objekteigenschaftentext aus OPL. GetTooltip und GetCliloc sind Synonyme.


<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](DE-UO-Topic-localization#uogetclilocbyid-1)

[Lokalisierung](DE-UO-Topic-localization)

Übersetzt die Cliloc-Vorlage aus Spieldateien und ersetzt die übergebenen Parameter.


<a id="api-uo-getcolor"></a>
### [UO.GetColor](DE-UO-Topic-items#uogetcolor)

[Gegenstände](DE-UO-Topic-items)

Liest das hue-Objekt und formatiert es als hexadezimale Zeichenfolge.


<a id="api-uo-getcontent"></a>
### [UO.GetContent](DE-UO-Topic-containers#uogetcontent)

[Container](DE-UO-Topic-containers)

Liest den direkten Inhalt eines Containers oder geladener Gegenstände am Boden.


<a id="api-uo-getdex"></a>
### [UO.GetDex](DE-UO-Topic-character#uogetdex)

[Charakter](DE-UO-Topic-character)

Liest die aktuelle Beweglichkeit (Dexterity, DEX) des Charakters.


<a id="api-uo-getdir"></a>
### [UO.GetDir](DE-UO-Topic-movement#uogetdir)

[Bewegung](DE-UO-Topic-movement)

Liest die Zeichenrichtung aus dem Clientmodell.


<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](DE-UO-Topic-profiles-configuration#uogeteasyuo)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Liest eine Zeichenfolge aus der Windows-Registrierung des Benutzers EasyUO.


<a id="api-uo-getflags"></a>
### [UO.GetFlags](DE-UO-Topic-items#uogetflags)

[Gegenstände](DE-UO-Topic-items)

Liest die Entity.Flags-Bitmaske aus einem lokal bekannten Objekt.


<a id="api-uo-getflying"></a>
### [UO.GetFlying](DE-UO-Topic-character-Part-2#uogetflying)

[Charakter](DE-UO-Topic-character)

Überprüft, ob der Charakter gerade fliegt. Dies wird normalerweise für Gargoyle benötigt: zum Beispiel vor dem Starten einer Route oder vor der Anforderung, einen Flug zu ermöglichen. Beantwortet die Frage „Fliegt mein Charakter jetzt?“ ohne Argument. Der Befehl liest nur den Status: Er ermöglicht weder das Fliegen, Landen noch das Bewegen des Charakters.


<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](DE-UO-Topic-character-Part-2#uogetfrozen)

[Charakter](DE-UO-Topic-character)

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.


<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](DE-UO-Topic-items#uogetgraphic)

[Gegenstände](DE-UO-Topic-items)

Liest den graphic eines Elements oder den body eines Zeichens und gibt ihn in hexadezimalem Text zurück.


<a id="api-uo-getinfo"></a>
### [UO.GetInfo](DE-UO-Topic-diagnostics-introspection#uogetinfo)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Gibt den Zeichennamen nur für die genaue Zeichenauswahl zurück.


<a id="api-uo-getint"></a>
### [UO.GetInt](DE-UO-Topic-character-Part-2#uogetint)

[Charakter](DE-UO-Topic-character)

Liest die aktuelle Intelligenz (Intelligence, INT) des Charakters.


<a id="api-uo-getlocked"></a>
### [UO.GetLocked](DE-UO-Topic-items#uogetlocked)

[Gegenstände](DE-UO-Topic-items)

Überprüft mobile Lähmung.


<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](DE-UO-Topic-world-geometry#uogetmapcell)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Liest graphic, Höhe und Landflaggen in einem Kartenquadrat.


<a id="api-uo-getmobile"></a>
### [UO.GetMobile](DE-UO-Topic-mobiles#uogetmobile)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Erfasst nacheinander einen kompakten Datensatz der Eigenschaften ID.


<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](DE-UO-Topic-mobiles#uogetmobiles-1)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Ruft ein Array ID passender geladener Zeichen/NPC ab. Dies wird benötigt, wenn das Skript vor einer Aktion mehrere Ziele prüfen, ein eigenes Ziel auswählen, die Umgebung berechnen oder eine eigene Bedingung hinzufügen muss.


<a id="api-uo-getname"></a>
### [UO.GetName](DE-UO-Topic-items#uogetname)

[Gegenstände](DE-UO-Topic-items)

Liest den Namen eines dem Client bekannten Gegenstands oder Charakters.


<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](DE-UO-Topic-character-Part-2#uogetparalisa)

[Charakter](DE-UO-Topic-character)

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.


<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](DE-UO-Topic-character-Part-2#uogetparalysed)

[Charakter](DE-UO-Topic-character)

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.


<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](DE-UO-Topic-character-Part-2#uogetparalyzed)

[Charakter](DE-UO-Topic-character)

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.


<a id="api-uo-getparent"></a>
### [UO.GetParent](DE-UO-Topic-containers#uogetparent)

[Container](DE-UO-Topic-containers)

Liest das unmittelbare übergeordnete Element des Elements.


<a id="api-uo-getprice"></a>
### [UO.GetPrice](DE-UO-Topic-shops-vendors#uogetprice)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Liest den Item.Price, der dem Kunden für den serial-Artikel bekannt ist.


<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](DE-UO-Topic-items#uogetquantity)

[Gegenstände](DE-UO-Topic-items)

Liest die Anzahl der Einheiten in einem Artikelstapel.


<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](DE-UO-Topic-quests-virtues#uogetquestarrow-1)

[Quests & Tugenden](DE-UO-Topic-quests-virtues)

Liest die Position des Server-Task-Pfeils. Ermöglicht dem Skript zu wissen, wohin der vom Server empfangene Pfeil zeigt; Sie liest den Track-Befehl nicht.


<a id="api-uo-getresist"></a>
### [UO.GetResist](DE-UO-Topic-character-Part-2#uogetresist)

[Charakter](DE-UO-Topic-character)

Liest einen der Widerstände Ihres Charakters mithilfe eines numerischen oder String-Selektors.


<a id="api-uo-getrun"></a>
### [UO.GetRun](DE-UO-Topic-movement#uogetrun)

[Bewegung](DE-UO-Topic-movement)

Überprüft die Laufflagge in der letzten bekannten Richtung mobile.


<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](DE-UO-Topic-character-Part-3#uogetstatlockstate)

[Charakter](DE-UO-Topic-character)

Liest den lokalen Merkmalsänderungsmodus.


<a id="api-uo-getstr"></a>
### [UO.GetStr](DE-UO-Topic-character-Part-3#uogetstr)

[Charakter](DE-UO-Topic-character)

Liest die aktuelle Leistung (Strength, Konvert.ToString) des Zeichens.


<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](DE-UO-Topic-world-geometry#uogetsurfacez)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Liest die durchschnittliche Höhe der Bodenoberfläche in einer Zelle.


<a id="api-uo-gettitle"></a>
### [UO.GetTitle](DE-UO-Topic-character-Part-3#uogettitle)

[Charakter](DE-UO-Topic-character)

Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.


<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](DE-UO-Topic-items#uogettooltip)

[Gegenstände](DE-UO-Topic-items)

Liest den fertigen Objekteigenschaftentext aus OPL. GetTooltip und GetCliloc sind Synonyme.


<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](DE-UO-Topic-items#uogettooltiprec)

[Gegenstände](DE-UO-Topic-items)

Liest strukturierte Eigenschaften: Cliloc ID und Parameter jedes Eintrags OPL.


<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](DE-UO-Topic-localization#uogetusercodepage)

[Lokalisierung](DE-UO-Topic-localization)

Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.


<a id="api-uo-getword"></a>
### [UO.GetWord](DE-UO-Topic-files-json-data#uogetword-1)

[Dateien / JSON / Daten](DE-UO-Topic-files-json-data)

Ruft ein einzelnes Wort oder Feld aus Text ab. Nützlich zum Parsen von Koordinaten, einer Prioritätenliste oder gespeicherten Skripteinstellungen.


<a id="api-uo-ground"></a>
### [UO.Ground](DE-UO-Topic-containers#uoground)

[Container](DE-UO-Topic-containers)

Gibt einen speziellen Landbezeichner für den Suchcontainerparameter oder das Übertragungsziel zurück.


<a id="api-uo-help"></a>
### [UO.Help](DE-UO-Topic-diagnostics-introspection#uohelp)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](DE-UO-Topic-client-ui#uohelprequest)

[Client UI](DE-UO-Topic-client-ui)

Fordert das Server-Hilfemenü an.


<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](DE-UO-Topic-conversion-compatibility#uohex2int)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Konvertiert einen numerischen Wert oder numerischen Text in int.


<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](DE-UO-Topic-http#uohttp_body-1)

[HTTP](DE-UO-Topic-http)

Liest den Text der letzten HTTP-Antwort dieses Skripts. Nach HTTP_Get können Sie beispielsweise JSON mit Einstellungen analysieren oder die Antwort Ihres Dienstes mit der erwarteten Zeichenfolge vergleichen. Die Lesung selbst geht nicht ins Netzwerk.


<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](DE-UO-Topic-http#uohttp_get-1)

[HTTP](DE-UO-Topic-http)

Lädt Daten auf HTTP/HTTPS. Geeignet zum Lesen von Einstellungen aus Ihrem Dienst oder zum Empfangen einer Datei; verwaltet die Spielverbindung nicht und führt den heruntergeladenen Code nicht aus.


<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](DE-UO-Topic-http#uohttp_header)

[HTTP](DE-UO-Topic-http)

Liest die Header der letzten HTTP-Antwort dieses Skripts: zum Beispiel Content-Type, um das deklarierte Datenformat herauszufinden. Dabei handelt es sich nicht um den Antworttext, die Anforderungsheader oder den numerischen Code HTTP.


<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](DE-UO-Topic-http#uohttp_post)

[HTTP](DE-UO-Topic-http)

Sendet mit der Methode POST einen Text an seinen HTTP-Dienst und gibt den Antworttext zurück. Beispielsweise kann ein Skript einen Routenstopp melden. Dies ist kein vorgefertigter Telegram-/Discord-Befehl: Ihr Protokoll, ihre Autorisierung und ihr Anfrageformat erfordern separate Unterstützung.


<a id="api-uo-info"></a>
### [UO.Info](DE-UO-Topic-diagnostics-introspection#uoinfo)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Ermöglicht ohne Argument die lokale Ausrichtung zur Auswahl eines geladenen Gegenstands oder Charakters. Nach der Auswahl öffnet sich das Fenster C# Objektinformationen und zeigt die Informationen im Protokoll an. Das Info(serial)-Formular zeigt sofort Text über das angegebene Objekt im Protokoll an und öffnet den Inspektor nicht. Wenn keine interaktive Auswahl verfügbar ist, verwendet das Formular ohne Argument lasttarget. Für Land- und statische Kacheln verwenden Sie InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](DE-UO-Topic-diagnostics-introspection#uoinfocolor)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Protokolliert die Farbe des Objekts im Hexadezimalformat 0xHHHH. Ohne Argument wird lasttarget verwendet; Es gibt keinen Rückgabewert.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](DE-UO-Topic-conversion-compatibility#uoinj2euo)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Kodiert die 32-Bit-Zahl serial mit den Buchstaben A..Z für EasyUO.


<a id="api-uo-inparty"></a>
### [UO.InParty](DE-UO-Topic-party#uoinparty)

[Gruppe](DE-UO-Topic-party)

Überprüft das Vorhandensein einer aktuellen Gruppe basierend auf dem Party-Status des Clients.


<a id="api-uo-int"></a>
### [UO.Int](DE-UO-Topic-character-Part-3#uoint)

[Charakter](DE-UO-Topic-character)

Liest die aktuelle Intelligenz (Intelligence, INT) des Charakters.


<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](DE-UO-Topic-conversion-compatibility#uoint2hex-1)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Formatiert int als hexadezimale serial-Zeichenfolge.


<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](DE-UO-Topic-party#uoinvitetoparty)

[Gruppe](DE-UO-Topic-party)

Fordert eine Einladung für einen Charakter an, der Gruppe beizutreten.


<a id="api-uo-isfemale"></a>
### [UO.IsFemale](DE-UO-Topic-character-Part-3#uoisfemale)

[Charakter](DE-UO-Topic-character)

Überprüft das weibliche Geschlechtsattribut mobile.


<a id="api-uo-isflying"></a>
### [UO.IsFlying](DE-UO-Topic-character-Part-3#uoisflying)

[Charakter](DE-UO-Topic-character)

Überprüft, ob der Charakter gerade fliegt. Dies wird normalerweise für Gargoyle benötigt: zum Beispiel vor dem Starten einer Route oder vor der Anforderung, einen Flug zu ermöglichen. Beantwortet die Frage „Fliegt mein Charakter jetzt?“ ohne Argument. Der Befehl liest nur den Status: Er ermöglicht weder das Fliegen, Landen noch das Bewegen des Charakters.


<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](DE-UO-Topic-character-Part-3#uoisfrozen)

[Charakter](DE-UO-Topic-character)

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.


<a id="api-uo-ishouse"></a>
### [UO.IsHouse](DE-UO-Topic-multis-houses#uoishouse)

[Multis & Häuser](DE-UO-Topic-multis-houses)

Überprüft das Multi-Flag für ein geladenes Objekt: ein Haus, ein Schiff oder eine andere Struktur mit mehreren Kacheln.


<a id="api-uo-ismovable"></a>
### [UO.IsMovable](DE-UO-Topic-items#uoismovable)

[Gegenstände](DE-UO-Topic-items)

Überprüft lokale Anzeichen der Tragbarkeit eines bekannten Artikels mithilfe der klassischen UO-Auswahlregeln.


<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](DE-UO-Topic-character-Part-3#uoisparalysed)

[Charakter](DE-UO-Topic-character)

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.


<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](DE-UO-Topic-character-Part-3#uoisparalyzed)

[Charakter](DE-UO-Topic-character)

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.


<a id="api-uo-isrunning"></a>
### [UO.IsRunning](DE-UO-Topic-movement#uoisrunning)

[Bewegung](DE-UO-Topic-movement)

Überprüft die Laufflagge in der letzten bekannten Richtung mobile.


<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](DE-UO-Topic-character-Part-3#uoisyellowhits)

[Charakter](DE-UO-Topic-character)

Überprüft die gelbe Gesundheitsbalkenflagge mobile.


<a id="api-uo-keypress"></a>
### [UO.KeyPress](DE-UO-Topic-mouse-keyboard#uokeypress-1)

[Maus und Tastatur](DE-UO-Topic-mouse-keyboard)

Synthetisiert einen oder mehrere virtuelle Tastendrücke.


<a id="api-uo-launch"></a>
### [UO.Launch](DE-UO-Topic-scripts-runtime#uolaunch)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-light"></a>
### [UO.Light](DE-UO-Topic-sound-visual-environment#uolight-1)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Legt lokal die Gesamtbeleuchtung des Clients fest.


<a id="api-uo-lineid"></a>
### [UO.LineID](DE-UO-Topic-journal#uolineid)

[Journal](DE-UO-Topic-journal)

Gibt den numerischen serial des Autors des ausgewählten Journaleintrags zurück.


<a id="api-uo-lineindex"></a>
### [UO.LineIndex](DE-UO-Topic-journal#uolineindex)

[Journal](DE-UO-Topic-journal)

Gibt den aktuellen Index des ausgewählten Eintrags zurück, sofern dieser noch im Protokoll gespeichert ist.


<a id="api-uo-linename"></a>
### [UO.LineName](DE-UO-Topic-journal#uolinename)

[Journal](DE-UO-Topic-journal)

Gibt den Autorennamen des ausgewählten Journaleintrags zurück.


<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](DE-UO-Topic-world-geometry-Part-2#uolosoptions)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Liest oder speichert die lokale Parametermaske LOS Laufzeit.


<a id="api-uo-mfgi"></a>
### [UO.MFGI](DE-UO-Topic-search-Part-2#uomfgi)

[Suchen](DE-UO-Topic-search)

Druckt die aktuelle Liste der Suchergebnisse.


<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](DE-UO-Topic-mobiles#uomobilecanberenamed)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Überprüft das bekannte Zeichen des Clients für die Fähigkeit, mobile umzubenennen.


<a id="api-uo-morph"></a>
### [UO.Morph](DE-UO-Topic-client-ui#uomorph)

[Client UI](DE-UO-Topic-client-ui)

Ändert lokal den graphic des aktuellen Zeichens.


<a id="api-uo-msg"></a>
### [UO.Msg](DE-UO-Topic-speech-chat#uomsg)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.


<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](DE-UO-Topic-movement-Part-2#uoopendoor)

[Bewegung](DE-UO-Topic-movement)

Fordert an, dass die Tür für den Charakter geöffnet wird.


<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](DE-UO-Topic-character-Part-4#uoparalyzed)

[Charakter](DE-UO-Topic-character)

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.


<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](DE-UO-Topic-party#uopartyacceptinvite)

[Gruppe](DE-UO-Topic-party)

Akzeptiert die gespeicherte Einladung zur Gruppe.


<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](DE-UO-Topic-party#uopartycanlootme)

[Gruppe](DE-UO-Topic-party)

Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.


<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](DE-UO-Topic-party#uopartydeclineinvite)

[Gruppe](DE-UO-Topic-party)

Lehnt eine gespeicherte Gruppeneinladung ab.


<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](DE-UO-Topic-party#uopartyleave)

[Gruppe](DE-UO-Topic-party)

Fordert den aktuellen Charakter auf, die Gruppe zu verlassen.


<a id="api-uo-picking"></a>
### [UO.Picking](DE-UO-Topic-items-Part-2#uopicking)

[Gegenstände](DE-UO-Topic-items)

Überprüft, ob der Cursor des Kunden mit einem abgeholten Artikel belegt ist.


<a id="api-uo-playwav"></a>
### [UO.PlayWav](DE-UO-Topic-sound-visual-environment#uoplaywav-1)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Spielt eine lokale Audiodatei ab.


<a id="api-uo-predictedx"></a>
### [UO.PredictedX](DE-UO-Topic-movement-Part-2#uopredictedx)

[Bewegung](DE-UO-Topic-movement)

Liest die vorhergesagte X-Koordinate nach den bereits in der Warteschlange befindlichen Schritten des Charakters.


<a id="api-uo-predictedy"></a>
### [UO.PredictedY](DE-UO-Topic-movement-Part-2#uopredictedy)

[Bewegung](DE-UO-Topic-movement)

Liest die vorhergesagte Y-Koordinate nach den bereits in der Warteschlange befindlichen Schritten des Charakters.


<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](DE-UO-Topic-movement-Part-2#uopredictedz)

[Bewegung](DE-UO-Topic-movement)

Liest die vorhergesagte Z-Höhe nach den bereits in der Warteschlange befindlichen Schritten des Charakters.


<a id="api-uo-press"></a>
### [UO.Press](DE-UO-Topic-mouse-keyboard#uopress)

[Maus und Tastatur](DE-UO-Topic-mouse-keyboard)

Synthetisiert einen oder mehrere virtuelle Tastendrücke.


<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](DE-UO-Topic-proxy#uoproxyip-1)

[Proxy](DE-UO-Topic-proxy)

Liest die Proxy-Adresse des aktuellen Profils, um die ausgewählte Route vor der Verbindung zu überprüfen.


<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](DE-UO-Topic-proxy#uoproxyport-1)

[Proxy](DE-UO-Topic-proxy)

Liest den Proxy-Port des aktuellen Profils, um das Adresse/Port-Paar zu überprüfen.


<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](DE-UO-Topic-quests-virtues#uoquestrequest)

[Quests & Tugenden](DE-UO-Topic-quests-virtues)

Fordert das Server-Task-Menü an.


<a id="api-uo-random"></a>
### [UO.Random](DE-UO-Topic-files-json-data#uorandom)

[Dateien / JSON / Daten](DE-UO-Topic-files-json-data)

Gibt eine zufällige Ganzzahl zurück. Die neue Form UO.Random(min, max) wählt die Zahl VON min BIS max. einschließlich aus. Die bisherige Form UO.Random(max) bleibt erhalten: Es wird von 0 bis max−1 ausgewählt. Das Ergebnis kann in einer Variablen gespeichert und als Verzögerung, Koordinate, Index oder Bedingung verwendet werden.


<a id="api-uo-rename"></a>
### [UO.Rename](DE-UO-Topic-mobiles#uorename)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Fordert eine Änderung des Charakter-/Haustiernamens an.


<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](DE-UO-Topic-mobiles#uorenamemobile)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Fordert eine Änderung des Charakter-/Haustiernamens an.


<a id="api-uo-requeststats"></a>
### [UO.RequestStats](DE-UO-Topic-character-Part-4#uorequeststats)

[Charakter](DE-UO-Topic-character)

Fordert den Status des Charakters mit serial an.


<a id="api-uo-resend"></a>
### [UO.Resend](DE-UO-Topic-client-connection#uoresend)

[Client & Verbindung](DE-UO-Topic-client-connection)

Sendet eine Anfrage zur Neusynchronisierung der Welt.


<a id="api-uo-salute"></a>
### [UO.Salute](DE-UO-Topic-speech-chat#uosalute)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Fordert eine Begrüßungsanimation an.


<a id="api-uo-scanint"></a>
### [UO.ScanInt](DE-UO-Topic-conversion-compatibility#uoscanint)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Sucht die erste vorzeichenbehaftete double/Hex-Zahl in der Zeichenfolge, beginnend an der Position.


<a id="api-uo-set"></a>
### [UO.Set](DE-UO-Topic-profiles-configuration#uoset)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Ändert eine von drei Legacy-Einstellungen.


<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](DE-UO-Topic-character-Part-4#uosetarextparams)

[Charakter](DE-UO-Topic-character)

Gibt einen Server aus der Liste der Shards und ein Zeichen für die spätere Anmeldung an. Nützlich, wenn das Skript von einem bestimmten Charakter desselben Kontos erneut verbunden werden muss.


<a id="api-uo-setarm"></a>
### [UO.SetArm](DE-UO-Topic-character-Part-4#uosetarm)

[Charakter](DE-UO-Topic-character)

Merkt sich die aktuelle Waffe und den aktuellen Schild in einem benannten Set.


<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](DE-UO-Topic-shops-vendors#uosetautobuydelay)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Legt die automatische Kaufverzögerung fest und speichert das aktuelle Profil.


<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](DE-UO-Topic-shops-vendors#uosetautoselldelay)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Legt die automatische Verkaufsverzögerung fest und speichert das aktuelle Profil.


<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](DE-UO-Topic-search-Part-2#uosetbadlocation)

[Suchen](DE-UO-Topic-search)

Fügt X/Y zur Liste der verbotenen Zellen für die folgenden Routen MoveXY, NewMoveXY, MoveXYZ, PMove hinzu und fordert GetPathArray/GetPathArray3D an.


<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](DE-UO-Topic-containers#uosetcatchbag)

[Container](DE-UO-Topic-containers)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-setdefault"></a>
### [UO.SetDefault](DE-UO-Topic-profiles-configuration#uosetdefault)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Speichert den benannten Alias ​​serial im Laufzeitzustand.


<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](DE-UO-Topic-profiles-configuration#uoseteasyuo)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Schreibt einen Zeichenfolgenwert in die Windows-Registrierung EasyUO.


<a id="api-uo-setevent"></a>
### [UO.SetEvent](DE-UO-Topic-scripts-runtime#uosetevent)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Aktiviert oder deaktiviert die Überwachung von Änderungen im Zustand des Charakters und ermöglicht Ihnen die Auswahl einer einmaligen oder sich wiederholenden Reaktion. Sie können beispielsweise das verbleibende Ziel einmalig nach dem Tod abbrechen oder Warnungen vor geringer Ausdauer erhalten. Der Handler wird getrennt von der Bedingung angegeben; Das Hauptskript sollte weiterhin UO.Wait ausführen.


<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](DE-UO-Topic-scripts-runtime#uoseteventproc)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Bezeichnet eine Prozedur, die der Client ausführt, wenn sich ein beobachteter Zustand ändert: zum Beispiel wenn Gesundheit verloren geht, Mana sich ändert oder ein neues mobile erscheint. Ermöglicht die Trennung der Reaktion vom Hauptzyklus. Die Registrierung selbst führt nichts aus: Das Hauptskript muss aktiv bleiben; C#-Kontrollpunkte, WaitAsync und UO.Wait verarbeiten Ereignisse.


<a id="api-uo-setrec"></a>
### [UO.SetRec](DE-UO-Topic-record-playback#uosetrec-1)

[Aufnahme / Wiedergabe](DE-UO-Topic-record-playback)

Bereitet die Aufzeichnung des nächsten Legacy-Befehls UO vor.


<a id="api-uo-setseason"></a>
### [UO.SetSeason](DE-UO-Topic-sound-visual-environment#uosetseason)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Ändert lokal die angezeigte Jahreszeit.


<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](DE-UO-Topic-client-ui#uosetshowz)

[Client UI](DE-UO-Topic-client-ui)

Ändert das lokale Flag showZ zur Laufzeit.


<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](DE-UO-Topic-client-ui#uosetsilentmode)

[Client UI](DE-UO-Topic-client-ui)

Ändert das lokale Flag SilentMode zur Laufzeit.


<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](DE-UO-Topic-character-Part-4#uosetstatlockstate)

[Charakter](DE-UO-Topic-character)

Fordert eine Änderung des charakteristischen Modus an.


<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](DE-UO-Topic-character-Part-4#uosetstatstate)

[Charakter](DE-UO-Topic-character)

Fordert eine Änderung des charakteristischen Modus an.


<a id="api-uo-shardname"></a>
### [UO.ShardName](DE-UO-Topic-client-connection#uoshardname)

[Client & Verbindung](DE-UO-Topic-client-connection)

Liest den Shard-Namen.


<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](DE-UO-Topic-conversion-compatibility#uoshutdownwindows)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Lehnt immer den Versuch ab, Windows über ein Skript herunterzufahren.


<a id="api-uo-snap"></a>
### [UO.Snap](DE-UO-Topic-client-ui#uosnap)

[Client UI](DE-UO-Topic-client-ui)

Speichert einen Schnappschuss des Grafikfensters des Clients.


<a id="api-uo-snoop"></a>
### [UO.Snoop](DE-UO-Topic-skills#uosnoop)

[Fähigkeiten](DE-UO-Topic-skills)

Verwendet einen Container/ein Objekt und fordert normalerweise dessen Öffnen an.


<a id="api-uo-sound"></a>
### [UO.Sound](DE-UO-Topic-sound-visual-environment#uosound)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Spielt Ton auf ID von Client-Ressourcen ab.


<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](DE-UO-Topic-skills#uostealthcnt)

[Fähigkeiten](DE-UO-Topic-skills)

Liest den lokalen Stealth-Offset-Zähler des Charakters.


<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](DE-UO-Topic-diagnostics-introspection#uoclientinfo)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Liest kurze Informationen über den laufenden Client.


<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](DE-UO-Topic-sound-visual-environment#uoticksanim)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Liest die gespeicherte Marke TicksAnim.


<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](DE-UO-Topic-items-Part-2#uoticksuse)

[Gegenstände](DE-UO-Topic-items)

Liest die gespeicherte Marke TicksUse.


<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](DE-UO-Topic-character-Part-4#uotogglefly)

[Charakter](DE-UO-Topic-character)

Fordert den Wechsel des Fluges Ihres eigenen Gargoyle auf: vom Boden zum Flug, vom Flug zum Boden. Dies ist eine Aktion und UO.Flying() prüft nur den Status. Der Befehl ist vor einer Route nützlich, die einen bestimmten Modus erfordert.


<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](DE-UO-Topic-character-Part-5#uounsetarm)

[Charakter](DE-UO-Topic-character)

Entfernt einen Eintrag für ein benanntes Waffenset, ohne den Charakter zu entwaffnen.


<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](DE-UO-Topic-containers#uounsetcatchbag)

[Container](DE-UO-Topic-containers)

Löscht den Empfangscontainer für Grab.


<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](DE-UO-Topic-items-Part-2#uousefromground)

[Gegenstände](DE-UO-Topic-items)

Sucht nach einem Objekt des gegebenen graphic am Boden/in der Welt und ruft sofort dessen Anwendung auf. Wird normalerweise für in der Nähe befindliche Objekte verwendet, z. B. zum Öffnen eines Rucksacks. Ein wichtiges Merkmal dieser Laufzeit: Die Suche basiert auf FindType und kann auch mobile mit demselben body finden; Hierbei handelt es sich nicht unbedingt um eine reine Artikelauswahl. Für Elemente mit explizitem Radius und engster Auswahl verwenden Sie UseType(..., ground, ...).


<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](DE-UO-Topic-character-Part-5#uouseotherpaperdollscroll)

[Charakter](DE-UO-Topic-character)

Verwendet das angegebene serial via Bridge.UseObject und öffnet normalerweise die Paperdoll des Charakters.


<a id="api-uo-useproxy"></a>
### [UO.UseProxy](DE-UO-Topic-proxy#uouseproxy)

[Proxy](DE-UO-Topic-proxy)

Überprüft, ob diese Sitzung für die Verbindung über einen Proxy konfiguriert ist.


<a id="api-uo-userec"></a>
### [UO.UseRec](DE-UO-Topic-record-playback#uouserec-1)

[Aufnahme / Wiedergabe](DE-UO-Topic-record-playback)

Wiederholt den gespeicherten Legacy-Befehl UO.


<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](DE-UO-Topic-character-Part-5#uouseselfpaperdollscroll)

[Charakter](DE-UO-Topic-character)

Verwendet den aktuellen Charakter und öffnet normalerweise eine Paperdoll.


<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](DE-UO-Topic-quests-virtues#uousevirtue-1)

[Quests & Tugenden](DE-UO-Topic-quests-virtues)

Fordert die Anwendung der Tugend.


<a id="api-uo-version"></a>
### [UO.Version](DE-UO-Topic-diagnostics-introspection#uoversion)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Druckt den Namen und die Laufzeitversion des Produkts.
<!-- EXECUTION-OWNERSHIP -->

## Ausführungszustand und Spieleinstellungen

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Das grafische Kontrollkästchen C# IDE steuert den Editor und nicht die Engine-Ausführung. Die ausdrückliche Modulfreigabe einer Manager-Sitzung ist davon getrennt.

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)
