[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# Spiel API UO: alphabetischer Index

[Ereignisse des Spielclients](DE-CSharp-Events#uo-client-events)



[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Alle registrierten C#-Namen werden auf separaten Karten dargestellt. Die Groß-/Kleinschreibung des Namens in C# ist von Bedeutung; die Unterschrift und akzeptable Werte sind auf der Karte angegeben.

[Wann UO-Befehle sinnvoll sind](DE-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](DE-Runtime-API-Alphabetical-Index#uo-letter-a) · [B](DE-Runtime-API-Alphabetical-Index#uo-letter-b) · [C](DE-Runtime-API-Alphabetical-Index#uo-letter-c) · [D](DE-Runtime-API-Alphabetical-Index#uo-letter-d) · [E](DE-Runtime-API-Alphabetical-Index#uo-letter-e) · [F](DE-Runtime-API-Alphabetical-Index#uo-letter-f) · [G](DE-Runtime-API-Alphabetical-Index#uo-letter-g) · [H](DE-Runtime-API-Alphabetical-Index#uo-letter-h) · [I](DE-Runtime-API-Alphabetical-Index#uo-letter-i) · [J](DE-Runtime-API-Alphabetical-Index#uo-letter-j) · [K](DE-Runtime-API-Alphabetical-Index#uo-letter-k) · [L](DE-Runtime-API-Alphabetical-Index#uo-letter-l) · [M](DE-Runtime-API-Alphabetical-Index#uo-letter-m) · [N](DE-Runtime-API-Alphabetical-Index#uo-letter-n) · [O](DE-Runtime-API-Alphabetical-Index#uo-letter-o) · [P](DE-Runtime-API-Alphabetical-Index#uo-letter-p) · [Q](DE-Runtime-API-Alphabetical-Index#uo-letter-q) · [R](DE-Runtime-API-Alphabetical-Index#uo-letter-r) · [S](DE-Runtime-API-Alphabetical-Index#uo-letter-s) · [T](DE-Runtime-API-Alphabetical-Index#uo-letter-t) · [U](DE-Runtime-API-Alphabetical-Index#uo-letter-u) · [V](DE-Runtime-API-Alphabetical-Index#uo-letter-v) · [W](DE-Runtime-API-Alphabetical-Index#uo-letter-w) · [X](DE-Runtime-API-Alphabetical-Index#uo-letter-x) · [Y](DE-Runtime-API-Alphabetical-Index#uo-letter-y) · [Z](DE-Runtime-API-Alphabetical-Index#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](DE-UO-Commands-01#entry-api-uo-activatehandle) — Fordert Windows/SDL auf, das aktuelle Clientfenster in den Vordergrund zu bringen.
- [UO.AddChatUserIgnore](DE-UO-Commands-01#entry-api-uo-addchatuserignore) — Fügt den Namen des Absenders zur Filterliste für lokale Protokollnachrichten hinzu. Der Filter arbeitet auf diesem Client und sendet keine Anfrage an den Server.
- [UO.AddDir](DE-UO-Commands-01#entry-api-uo-adddir) — Der Wert wird zur Liste `AddDir` des aktuellen Laufzeitstatus hinzugefügt.
- [UO.AddFigure](DE-UO-Commands-01#entry-api-uo-addfigure) — Fügt der ClassicUO-Weltkarte eine lokale Figur hinzu und gibt ihre ID zurück. Die Zahl wird clientseitig gespeichert, der Spielserver wird nicht benachrichtigt.
- [UO.AddFindList](DE-UO-Commands-01#entry-api-uo-addfindlist) — Fügt die Regel type/hue zum benannten Satz für UO.FindList hinzu.
- [UO.AddGate](DE-UO-Commands-01#entry-api-uo-addgate) — Der Wert wird zur Liste `AddGate` des aktuellen Laufzeitstatus hinzugefügt.
- [UO.AddGumpIgnoreByID](DE-UO-Commands-01#entry-api-uo-addgumpignorebyid) — Fügt den numerischen ID-Gump zur lokalen Ausnahmeliste hinzu, die von `UO.GetGumpInfo` verwendet wird.
- [UO.AddGumpIgnoreBySerial](DE-UO-Commands-01#entry-api-uo-addgumpignorebyserial) — Fügt serial gump zur lokalen Ausnahmeliste hinzu, die von `UO.GetGumpInfo` verwendet wird.
- [UO.AddIgnoreList](DE-UO-Commands-01#entry-api-uo-addignorelist) — Bereitet einen benannten Satz von Dingen vor, die bei der Suche übersprungen werden sollten: Wählen Sie beispielsweise kein Gold oder keine Dinge einer bestimmten Farbe aus.
- [UO.AddJournalIgnore](DE-UO-Commands-01#entry-api-uo-addjournalignore) — Fügt einen lokalen Textfilter für ClassicUO-Spielprotokolleinträge hinzu.
- [UO.AddObject](DE-UO-Commands-01#entry-api-uo-addobject) — Speichert ein benanntes serial-Objekt zur späteren Verwendung durch Skripte.
- [UO.AddRecall](DE-UO-Commands-01#entry-api-uo-addrecall) — Der Wert wird zur Liste `AddRecall` des aktuellen Laufzeitstatus hinzugefügt.
- [UO.AddStep](DE-UO-Commands-01#entry-api-uo-addstep) — Jeder Aufruf fügt eine Zeichenfolgendarstellung des Arguments zur Liste `AddStep` des aktuellen Laufzeitstatus hinzu.
- [UO.AddToJournal](DE-UO-Commands-01#entry-api-uo-addtojournal) — Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.
- [UO.AddToSystemJournal](DE-UO-Commands-01#entry-api-uo-addtosystemjournal) — Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.
- [UO.AddToSystemJournalEx](DE-UO-Commands-01#entry-api-uo-addtosystemjournalex) — Gibt eine lokale Zeile an das Spielfenster und Protokoll mit einer ungefähren Anzeige des angegebenen Designs aus. Nützlich für unterscheidbare Skriptdiagnosemeldungen.
- [UO.AddType](DE-UO-Commands-01#entry-api-uo-addtype) — Speichert einen Anzeigenamen für den Element- oder Körpergrafiktyp mobile.
- [UO.AddUserStatic](DE-UO-Commands-01#entry-api-uo-adduserstatic) — Fügt einen benutzerdefinierten statischen Eintrag zum lokalen Skriptstatus hinzu.
- [UO.Alarm](DE-UO-Commands-01#entry-api-uo-alarm) — Gibt das Wort Alarm im lokalen ClassicUO-Syslog aus. Wird als Hinweis zum Eintreten einer Bedingung im Skript verwendet.
- [UO.Alive](DE-UO-Commands-01#entry-api-uo-alive) — Überprüft das Vorhandensein eines Objekts ohne Todeszeichen.
- [UO.AllPrice](DE-UO-Commands-01#entry-api-uo-allprice) — Ermöglicht die automatische Preiseingabe, nachdem ein Artikel in den Bestand Ihres Lieferanten aufgenommen wurde.
- [UO.AlwaysRun](DE-UO-Commands-01#entry-api-uo-alwaysrun) — ständiges Laufen dieser Ausführung.
- [UO.ApiNameExists](DE-UO-Commands-01#entry-api-uo-apinameexists) — Überprüft die Registrierung des Namens der aufgerufenen nativen Funktion.
- [UO.ApiParameterExists](DE-UO-Commands-01#entry-api-uo-apiparameterexists) — Prüft, ob ein Laufzeitwert oder ein benanntes Objekt registriert ist.
- [UO.ApiSignatureExists](DE-UO-Commands-01#entry-api-uo-apisignatureexists) — Testet die Registrierung eines Namens mit der angegebenen Anzahl von Argumenten.
- [UO.Arm](DE-UO-Commands-01#entry-api-uo-arm) — Stellt einen zuvor gespeicherten, benannten Satz Waffen und Schilde wieder her.
- [UO.Armor](DE-UO-Commands-01#entry-api-uo-armor) — Liest das Widerstandsfeld des aktuellen Charakters: physische Rüstung/Widerstand.
- [UO.Attack](DE-UO-Commands-01#entry-api-uo-attack) — Leitet eine Angriffsanforderung an einen bestimmten serial.
- [UO.AttackNearest](DE-UO-Commands-02#entry-api-uo-attacknearest) — Wählt ein geeignetes Kampfziel aus und übergibt es an den Angriffsführer.
- [UO.AutoBuy](DE-UO-Commands-02#entry-api-uo-autobuy) — Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung.
- [UO.AutoBuyDelay](DE-UO-Commands-02#entry-api-uo-autobuydelay) — Ohne Argument lesen; mit einem Argument ändern — Verzögerung automatischer Käufe.
- [UO.AutoBuyEnabled](DE-UO-Commands-02#entry-api-uo-autobuyenabled) — Ohne Argument lesen; mit einem Argument ändern — automatisches Kaufen.
- [UO.AutoBuyEx](DE-UO-Commands-02#entry-api-uo-autobuyex) — Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung.
- [UO.AutoBuyLists](DE-UO-Commands-02#entry-api-uo-autobuylists) — Ohne Argument lesen; mit einem Argument ändern — Listen mit Kaufregeln.
- [UO.AutoBuyRules](DE-UO-Commands-02#entry-api-uo-autobuyrules) — Ohne Argument lesen; mit einem Argument ändern — Kaufregeln.
- [UO.AutoCloseDoorDelayMs](DE-UO-Commands-02#entry-api-uo-autoclosedoordelayms) — Ohne Argument lesen; mit einem Argument ändern — Verzögerung beim Türschließen.
- [UO.AutoCloseDoors](DE-UO-Commands-02#entry-api-uo-autoclosedoors) — Ohne Argument lesen; mit einem Argument ändern — Türen hinter dem Spieler schließen.
- [UO.AutoloadFile](DE-UO-Commands-02#entry-api-uo-autoloadfile) — Ohne Argument lesen; mit einem Argument ändern — Auswahl der Startdatei.
- [UO.AutoLootBagSerial](DE-UO-Commands-02#entry-api-uo-autolootbagserial) — Ohne Argument lesen; mit einem Argument ändern — Zieltasche für Beute.
- [UO.AutoLootDelay](DE-UO-Commands-02#entry-api-uo-autolootdelay) — Ohne Argument lesen; mit einem Argument ändern — Verzögerung beim Beutesammeln.
- [UO.AutoLootEnabled](DE-UO-Commands-02#entry-api-uo-autolootenabled) — Ohne Argument lesen; mit einem Argument ändern — automatisches Beutesammeln.
- [UO.AutoLootFromGround](DE-UO-Commands-02#entry-api-uo-autolootfromground) — Ohne Argument lesen; mit einem Argument ändern — Beute vom Boden aufnehmen.
- [UO.AutoLootLists](DE-UO-Commands-02#entry-api-uo-autolootlists) — Ohne Argument lesen; mit einem Argument ändern — Listen mit Beuteregeln.
- [UO.AutoLootRange](DE-UO-Commands-02#entry-api-uo-autolootrange) — Ohne Argument lesen; mit einem Argument ändern — Suchradius für Beute.
- [UO.AutoLootRules](DE-UO-Commands-02#entry-api-uo-autolootrules) — Ohne Argument lesen; mit einem Argument ändern — Beuteregeln.
- [UO.AutoMenu](DE-UO-Commands-02#entry-api-uo-automenu) — Bei der Aktualisierung sucht der Client ein offenes Menü mit `prompt` im Titel und einen Eintrag mit `choice`, ohne Beachtung der Großschreibung.
- [UO.AutoNavigateAroundObstacles](DE-UO-Commands-02#entry-api-uo-autonavigatearoundobstacles) — Ohne Argument lesen; mit einem Argument ändern — Hindernisse bei Step-Befehlen umgehen.
- [UO.AutoSell](DE-UO-Commands-02#entry-api-uo-autosell) — Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung.
- [UO.AutoSellDelay](DE-UO-Commands-02#entry-api-uo-autoselldelay) — Ohne Argument lesen; mit einem Argument ändern — Verzögerung automatischer Verkäufe.
- [UO.AutoSellEnabled](DE-UO-Commands-02#entry-api-uo-autosellenabled) — Ohne Argument lesen; mit einem Argument ändern — automatisches Verkaufen.
- [UO.AutoSellLists](DE-UO-Commands-02#entry-api-uo-autoselllists) — Ohne Argument lesen; mit einem Argument ändern — Listen mit Verkaufsregeln.
- [UO.AutoSellRules](DE-UO-Commands-02#entry-api-uo-autosellrules) — Ohne Argument lesen; mit einem Argument ändern — Verkaufsregeln.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](DE-UO-Commands-02#entry-api-uo-backpack) — Gibt den ID des ausgerüsteten Rucksacks des aktuellen Charakters zurück.
- [UO.BandageSelf](DE-UO-Commands-02#entry-api-uo-bandageself) — Platziert den Charakter als UO.Wait-Ziel und verwendet einen aus dem Rucksack ausgewählten Verband vom Typ `0x0E21`. Der Vorgang wird vom Client gesendet und vom Server asynchron ausgeführt.
- [UO.BookClearText](DE-UO-Commands-02#entry-api-uo-bookcleartext) — Entfernt Text von allen Seiten eines geöffneten, bearbeitbaren Buchs und behält dabei Titel und Autor bei.
- [UO.BookGetPageText](DE-UO-Commands-02#entry-api-uo-bookgetpagetext) — Liest den Text einer Seite des zuletzt geöffneten Buches.
- [UO.BookSetHeader](DE-UO-Commands-02#entry-api-uo-booksetheader) — Gibt den Titel und den Autor des geöffneten bearbeitbaren Buchs an.
- [UO.BookSetPageText](DE-UO-Commands-02#entry-api-uo-booksetpagetext) — Ersetzt den Text einer Seite eines geöffneten, bearbeitbaren Buchs.
- [UO.BookSetText](DE-UO-Commands-02#entry-api-uo-booksettext) — Schreibt Text von der ersten Seite eines geöffneten, bearbeitbaren Buches.
- [UO.Bow](DE-UO-Commands-02#entry-api-uo-bow) — Sendet die Aktion des Bogencharakters über GameActions.EmoteAction.
- [UO.Buy](DE-UO-Commands-02#entry-api-uo-buy) — Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](DE-UO-Commands-02#entry-api-uo-calcdir) — Berechnet die Richtung von einem Weltpunkt zum anderen. Der Charakter bewegt sich nicht.
- [UO.CallSub](DE-UO-Commands-03#entry-api-uo-callsub) — Startet den C#-Delegaten, der zuvor in der aktuellen Ausführung über RegisterRoutine(Name, Handler) registriert wurde.
- [UO.CancelAllMenuHooks](DE-UO-Commands-03#entry-api-uo-cancelallmenuhooks) — Entfernt alle registrierten automatischen Hooks aus alten Client-Server-Menüs.
- [UO.CancelGump](DE-API-UO-CancelGump) — Schließt den ausgewählten Server-Gump über einen kompatiblen Resolver CloseSimpleGump.
- [UO.CancelMenu](DE-API-UO-CancelMenu) — Entfernt alle registrierten automatischen Hooks aus alten Client-Server-Menüs.
- [UO.CancelMove](DE-UO-Commands-03#entry-api-uo-cancelmove) — Deaktiviert die weitere Bewegung durch das Skript über MoveOff.
- [UO.CancelTarget](DE-API-UO-CancelTarget) — Bricht den aktiven Cursor ab und löscht vorbereitete Fadenkreuzantworten.
- [UO.CancelTrade](DE-UO-Commands-03#entry-api-uo-canceltrade) — Bricht den ausgewählten Austausch ab und schließt sein Fenster.
- [UO.CancelWaitTarget](DE-UO-Commands-03#entry-api-uo-cancelwaittarget) — Löscht vorbereitete Fadenkreuzantworten.
- [UO.CanChangeName](DE-UO-Commands-03#entry-api-uo-canchangename) — Überprüft das bekannte Zeichen des Clients für die Fähigkeit, mobile umzubenennen.
- [UO.Cast](DE-UO-Commands-03#entry-api-uo-cast) — Fordert die Verwendung eines Zauberspruchs mit Namen an.
- [UO.CastAbility](DE-UO-Commands-03#entry-api-uo-castability) — Schaltet die aktuell ausgewählte Fähigkeit der aktuellen Waffe über UseAbility um: Durch erneutes Aufrufen einer bereits ausgewählten Fähigkeit wird diese deaktiviert.
- [UO.CastToObject](DE-UO-Commands-03#entry-api-uo-casttoobject) — Platziert ein wartendes Objekt als Ziel und sendet einen Zauber mit Namen oder Nummer ID.
- [UO.ChangeJournalLength](DE-UO-Commands-03#entry-api-uo-changejournallength) — Ändert den Grenzwert für den Client-Protokollverlauf, der beibehalten wird.
- [UO.ChangeProfile](DE-UO-Commands-03#entry-api-uo-changeprofile) — Ändert das ausgewählte Profil für die nächste Self-Client-Verbindung, wenn die Sitzung getrennt wird.
- [UO.CharacterTitle](DE-UO-Commands-03#entry-api-uo-charactertitle) — Liest den Titel des Charakters.
- [UO.CharName](DE-UO-Commands-03#entry-api-uo-charname) — Liest den Namen des Charakters.
- [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) — Erstellt eine nur für Sie sichtbare Inschrift über dem geladenen Objekt: zum Beispiel eine Markierung des ausgewählten Ziels oder eine Warnung über Ihrem Charakter.
- [UO.CharTitle](DE-UO-Commands-03#entry-api-uo-chartitle) — Liest den Titel des Charakters.
- [UO.CheckLag](DE-UO-Commands-03#entry-api-uo-checklag) — Überprüft, ob innerhalb der vorgegebenen Zeit eine neue Antwort vom Spieleserver empfangen wurde. Praktisch, bevor das Skript nach einer Netzwerkverzögerung fortgesetzt wird.
- [UO.CheckLOS](DE-UO-Commands-03#entry-api-uo-checklos) — Überprüft die lokale Passierbarkeit einer Linie zwischen zwei Kartenpunkten über CheckPortableLineOfSight.
- [UO.CircleTrans](DE-UO-Commands-03#entry-api-uo-circletrans) — Liest oder ändert die Transparenzkreiseinstellung des aktiven Profils.
- [UO.ClearBadLocationList](DE-UO-Commands-03#entry-api-uo-clearbadlocationlist) — Löscht alle von SetBadLocation gespeicherten Paare.
- [UO.ClearBadObjectList](DE-UO-Commands-03#entry-api-uo-clearbadobjectlist) — Entfernt alle type/hue/Radiusregeln, die von SetBadObject in der aktuellen Laufzeit hinzugefügt wurden.
- [UO.ClearChatUserIgnore](DE-UO-Commands-03#entry-api-uo-clearchatuserignore) — Entfernt alle Filter für Absendernamen, bei denen die Groß-/Kleinschreibung nicht berücksichtigt wird JournalManager.
- [UO.ClearClassMask](DE-UO-Commands-03#entry-api-uo-clearclassmask) — Entfernt eine benutzerdefinierte Geräteregel oder alle Regeln der aktuellen Skriptlaufzeit. Nützlich vor dem Neukonfigurieren von Sätzen oder dem Deaktivieren der temporären Priorität.
- [UO.ClearContextMenu](DE-UO-Commands-03#entry-api-uo-clearcontextmenu) — Entfernt das aktuelle lokale Kontextmenümodell.
- [UO.ClearFigures](DE-UO-Commands-03#entry-api-uo-clearfigures) — Löscht alle benutzerdefinierten Kartenformen und ihre Laufzeiteinträge.
- [UO.ClearFindList](DE-UO-Commands-03#entry-api-uo-clearfindlist) — Entfernt die Definitionen eines benannten Suchsatzes oder aller Sätze AddFindList der aktuellen Laufzeit.
- [UO.ClearGumpsIgnore](DE-UO-Commands-03#entry-api-uo-cleargumpsignore) — Löscht beide Sätze der ignorierten Laufzeit von Gump ID und Gump serial.
- [UO.ClearIgnoreList](DE-UO-Commands-03#entry-api-uo-clearignorelist) — Setzt Suchausnahmen zurück. Mit einem Namen – nur ein Satz type/hue.
- [UO.ClearInfoWindow](DE-UO-Commands-03#entry-api-uo-clearinfowindow) — Löscht die Zeilen des Client-Textfensters.
- [UO.ClearJournal](DE-UO-Commands-03#entry-api-uo-clearjournal) — Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll.
- [UO.ClearJournalIgnore](DE-UO-Commands-03#entry-api-uo-clearjournalignore) — Entfernt alle Textfilter JournalManager.
- [UO.ClearShopList](DE-UO-Commands-03#entry-api-uo-clearshoplist) — Leert Kauf-/Verkaufsregeln dieses Besitzers und deaktiviert beide Automatiken. Listendefinitionen und Beuteregeln bleiben erhalten. Bereits gesendete Serveranfragen werden nicht zurückgenommen.
- [UO.ClearSystemJournal](DE-UO-Commands-03#entry-api-uo-clearsystemjournal) — Entfernt Zeilen mit dem Autorennamen System.
- [UO.ClearUserStatics](DE-UO-Commands-03#entry-api-uo-clearuserstatics) — Entfernt alle statischen Benutzerlaufzeiteinträge und lokalen statischen Managerobjekte.
- [UO.Click](DE-UO-Commands-04#entry-api-uo-click) — Sendet einen einzelnen Klick auf ein Objekt über GameActions.SingleClick.
- [UO.ClickOnObject](DE-UO-Commands-04#entry-api-uo-clickonobject) — Sendet einen einzelnen Klick auf ein Objekt über GameActions.SingleClick.
- [UO.ClientHide](DE-UO-Commands-04#entry-api-uo-clienthide) — Versteckt serial einen geladenen Gegenstand oder einen anderen Charakter nur in der ClassicUO-Anzeige, einschließlich Containern, Papierpuppen und ausgerüsteten Gegenständen.
- [UO.ClientInfo](DE-UO-Commands-04#entry-api-uo-clientinfo) — Liest kurze Informationen über den laufenden Client.
- [UO.ClientMarkChar](DE-UO-Commands-04#entry-api-uo-clientmarkchar) — Aktualisiert die Client-Beschriftungen LastTarget und/oder LastAttack.
- [UO.ClientPath](DE-UO-Commands-04#entry-api-uo-clientpath) — Gibt das Installations-/ausführbare Verzeichnis des Clients zurück.
- [UO.ClientPrint](DE-UO-Commands-04#entry-api-uo-clientprint) — Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.
- [UO.ClientPrintEx](DE-UO-Commands-04#entry-api-uo-clientprintex) — Erstellt eine nur für Sie sichtbare Inschrift über dem geladenen Objekt: zum Beispiel eine Markierung des ausgewählten Ziels oder eine Warnung über Ihrem Charakter.
- [UO.ClientProfilePath](DE-UO-Commands-04#entry-api-uo-clientprofilepath) — Gibt das aktuelle Clientprofilverzeichnis zurück.
- [UO.ClientRequestObjectTarget](DE-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) — Öffnet ein lokales Fadenkreuz zur manuellen Auswahl eines Gegenstands oder Charakters.
- [UO.ClientRequestTileTarget](DE-UO-Commands-04#entry-api-uo-clientrequesttiletarget) — Öffnet ein lokales Fadenkreuz zur manuellen Auswahl eines Punktes/einer Kachel oder eines Objekts.
- [UO.ClientTargetResponse](DE-UO-Commands-04#entry-api-uo-clienttargetresponse) — Kopiert das Ergebnis des letzten lokalen ClientRequest* in ein Array.
- [UO.ClientTargetResponsePresent](DE-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) — Überprüft, ob eine Antwort auf die letzte lokale Auswahlanforderung empfangen wurde.
- [UO.CloseClientGump](DE-UO-Commands-04#entry-api-uo-closeclientgump) — Entfernt lokale Server-Gumps, deren ServerSerial mit dem übergebenen ID übereinstimmt.
- [UO.CloseClientUIWindow](DE-UO-Commands-04#entry-api-uo-closeclientuiwindow) — Schließt das lokale Clientfenster des angegebenen Typs für ein bestimmtes Objekt.
- [UO.CloseHandle](DE-UO-Commands-04#entry-api-uo-closehandle) — Fordert die aktuelle Clientanwendung zum Beenden über Client.Game.Exit auf.
- [UO.CloseMenu](DE-UO-Commands-04#entry-api-uo-closemenu) — Bricht alle aktiven alten Servermenüs über CancelForBadNewbie ab.
- [UO.CloseSimpleGump](DE-UO-Commands-04#entry-api-uo-closesimplegump) — Schließt lokal einen Server-Gump, der durch einen strikten Index geschlossen werden darf.
- [UO.CloseUO](DE-UO-Commands-04#entry-api-uo-closeuo) — Fordert die aktuelle Clientanwendung zum Beenden über Client.Game.Exit auf.
- [UO.ColdResist](DE-UO-Commands-04#entry-api-uo-coldresist) — Liest das Widerstandsfeld des aktuellen Charakters: kalt.
- [UO.ColorPrint](DE-UO-Commands-04#entry-api-uo-colorprint) — Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.
- [UO.CommandPrefix](DE-UO-Commands-04#entry-api-uo-commandprefix) — Ohne Argument lesen; mit einem Argument ändern — Präfix für Chatbefehle.
- [UO.ConColor](DE-UO-Commands-04#entry-api-uo-concolor) — Setzt UO hue für nachfolgende Systemmeldungen dieser Skriptlaufzeit.
- [UO.ConfirmTrade](DE-UO-Commands-04#entry-api-uo-confirmtrade) — Setzt das benutzerdefinierte Zustimmungsflag für die ausgewählte Börse.
- [UO.Connect](DE-API-UO-Connect) — Fordert eine Verbindung oder erneute Verbindung der aktuellen Clientsitzung an.
- [UO.Connected](DE-API-UO-Connected) — Überprüft, ob sich die aktuelle Sitzung in der Spielwelt befindet und ob ihre Spielverbindung geöffnet ist. Verwenden Sie es vor einer Charakteraktion oder während Sie auf den Eintritt warten.
- [UO.ConnectedTime](DE-UO-Commands-04#entry-api-uo-connectedtime) — Gibt den Kalenderstempel des letzten erfolgreichen Eintritts des Charakters in die Welt zurück.
- [UO.ConsoleEntryReply](DE-UO-Commands-04#entry-api-uo-consoleentryreply) — Antwortet mit Text auf die Eingabeaufforderung des aktiven Servers über MessageManager.SendServerPromptResponse.
- [UO.ConsoleEntryUnicodeReply](DE-UO-Commands-04#entry-api-uo-consoleentryunicodereply) — Antwortet mit Text auf die Eingabeaufforderung des aktiven Servers über MessageManager.SendServerPromptResponse.
- [UO.ConsolePrint](DE-UO-Commands-04#entry-api-uo-consoleprint) — Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.
- [UO.ContainerOf](DE-UO-Commands-04#entry-api-uo-containerof) — Liest das unmittelbare übergeordnete Element des Elements.
- [UO.ContainerOff](DE-UO-Commands-04#entry-api-uo-containeroff) — Setzt den angegebenen empfangenden Laufzeitcontainer zurück.
- [UO.ConvertIntegerToFlags](DE-UO-Commands-04#entry-api-uo-convertintegertoflags) — Analysiert eine numerische Maske von Kachelflags in ein Array von Aufzählungsnamen TileFlag.
- [UO.Count](DE-UO-Commands-04#entry-api-uo-count) — Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.
- [UO.CountEx](DE-API-UO-CountEx) — Zählt Gegenstandseinheiten direkt im Behälter, ohne verschachtelte Taschen zu durchsuchen.
- [UO.CountGround](DE-UO-Commands-04#entry-api-uo-countground) — Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.

<a name="uo-letter-d"></a>

## D

- [UO.Date](DE-UO-Commands-05#entry-api-uo-date) — Liest das lokale Kalenderdatum des Computers mit der Nummer YYMMDD. Nützlich zum Benennen einer täglichen Aktivitätsreihe oder zum Erkennen von Datumsänderungen.
- [UO.Dead](DE-UO-Commands-05#entry-api-uo-dead) — Überprüft den Tod eines Charakters.
- [UO.DeleteFindList](DE-UO-Commands-05#entry-api-uo-deletefindlist) — Entfernt alle Definitionen, die mit dem angegebenen Listen-, list/type- oder list/type/color-Präfix übereinstimmen.
- [UO.DeleteIgnoreList](DE-UO-Commands-05#entry-api-uo-deleteignorelist) — Entfernt den gesamten benannten Filter oder ausgewählte Regeln darin.
- [UO.DeleteJournal](DE-UO-Commands-05#entry-api-uo-deletejournal) — Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll.
- [UO.DeleteObject](DE-UO-Commands-05#entry-api-uo-deleteobject) — Entfernt den gespeicherten Objektnamen aus der Laufzeittabelle.
- [UO.Dex](DE-UO-Commands-05#entry-api-uo-dex) — Liest die aktuelle Beweglichkeit (Dexterity, DEX) des Charakters.
- [UO.Dexterity](DE-UO-Commands-05#entry-api-uo-dexterity) — Liest die aktuelle Beweglichkeit (Dexterity, DEX) des Charakters.
- [UO.Dir](DE-UO-Commands-05#entry-api-uo-dir) — Liest die Zeichenrichtung aus dem Clientmodell.
- [UO.Direction](DE-UO-Commands-05#entry-api-uo-direction) — Liest die Zeichenrichtung aus dem Clientmodell.
- [UO.Disarm](DE-UO-Commands-05#entry-api-uo-disarm) — Entfernt Waffen und Schilde von den Händen: Ebenen 1 und 2. Beeinträchtigt die Kleidung nicht.
- [UO.Disconnect](DE-API-UO-Disconnect) — Trennt den aktuellen oder installierten Client-Transport und bereitet Skripts für die erneute Verbindung vor.
- [UO.DisconnectedTime](DE-API-UO-DisconnectedTime) — Gibt den Kalenderstempel des letzten Verbindungsabbruchs zum Spiel zurück.
- [UO.Dismount](DE-API-UO-Dismount) — Mount und Dismount senden die Objektbenutzung ohne manuellen Doppelklick oder Angriff im Kampfmodus. int ist die aktuelle serial des Gegenstands auf Layer Mount, kein Erfolgsflag.
- [UO.Dist](DE-UO-Commands-05#entry-api-uo-dist) — Berechnet den Abstand in Zellen zwischen zwei Weltpunkten: der größte der absoluten Unterschiede zwischen X und Y.
- [UO.Drag](DE-UO-Commands-05#entry-api-uo-drag) — Bringt ein bestimmtes Element zum Cursor; Ein separates Formular mit vier Argumenten zieht die Maus in einem Windows-Fenster.
- [UO.DragItem](DE-UO-Commands-05#entry-api-uo-dragitem) — Nimmt einen bestimmten Gegenstand auf und merkt sich ihn für DropItem dieser Laufzeit.
- [UO.Dress](DE-UO-Commands-05#entry-api-uo-dress) — Stellt ein zuvor gespeichertes benanntes Kleidungsset wieder her.
- [UO.DressSavedSet](DE-UO-Commands-05#entry-api-uo-dresssavedset) — Stellt einen durch den Aufruf von UO.SetDress() ohne Namen gespeicherten Satz Kleidungsstücke wieder her.
- [UO.DressSpeed](DE-UO-Commands-05#entry-api-uo-dressspeed) — Liest oder setzt die Pause zwischen An-/Ausziehvorgängen in der aktuellen Laufzeit. Hilft zu vermeiden, dass eine Reihe von Aktionen für Serverregeln zu schnell gesendet werden.
- [UO.Drop](DE-UO-Commands-05#entry-api-uo-drop) — Führt eine vollständige Übertragung des angegebenen Gegenstands durch, standardmäßig auf den Boden unter dem Charakter.
- [UO.DropCheckCoord](DE-UO-Commands-05#entry-api-uo-dropcheckcoord) — Liest oder ändert die Koordinatenbereichsprüfung, wenn Gegenstände auf den Boden fallen gelassen werden.
- [UO.DropDelay](DE-UO-Commands-05#entry-api-uo-dropdelay) — Liest oder ändert die GrabDelay-Laufzeitverzögerung, die von Elementübertragungen verwendet wird.
- [UO.DropHere](DE-UO-Commands-05#entry-api-uo-drophere) — Überträgt den gesamten angegebenen Gegenstand/Stapel am aktuellen Punkt des Charakters auf den Boden.
- [UO.DropItem](DE-UO-Commands-05#entry-api-uo-dropitem) — Setzt einen zuvor erfolgreich per Drag/DragItem aufgenommenen Gegenstand in derselben Laufzeit zurück.
- [UO.Dump](DE-UO-Commands-05#entry-api-uo-dump) — Druckt einen Diagnose-Snapshot eines dem Client bekannten Objekts.
- [UO.Dye](DE-UO-Commands-05#entry-api-uo-dye) — Verwendet den übertragenen Farbgegenstand; Das zweite Argument gibt das Objekt UO.Wait-target vor.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](DE-UO-Commands-05#entry-api-uo-easyobject) — Speichert den Objektnamen ohne interaktive Zielabfrage.
- [UO.EmoteAction](DE-UO-Commands-06#entry-api-uo-emoteaction) — Sendet den Namen der Zeichenaktion/Animationszeichenfolge an GameActions.EmoteAction.
- [UO.EmptyContainer](DE-UO-Commands-06#entry-api-uo-emptycontainer) — Überträgt den gesamten direkten Inhalt einer Truhe, Tasche oder Leiche in den angegebenen Behälter.
- [UO.EnergyResist](DE-UO-Commands-06#entry-api-uo-energyresist) — Liest das Widerstandsfeld des aktuellen Charakters: Energie.
- [UO.Equip](DE-UO-Commands-06#entry-api-uo-equip) — Rüstet die angegebene Ebene deines Charakters mit dem ausgewählten Gegenstand aus.
- [UO.EquipDressSet](DE-UO-Commands-06#entry-api-uo-equipdressset) — Alternativer Name DressSavedSet: Stellt dasselbe unbenannte Kleidungsstück wieder her.
- [UO.EquipItems](DE-UO-Commands-06#entry-api-uo-equipitems) — Rüste einen Gegenstand oder eine Reihe von Gegenständen aus.
- [UO.EquipLastWeapon](DE-UO-Commands-06#entry-api-uo-equiplastweapon) — Fordert die Neuausrüstung der zuletzt gespeicherten Gegenstände für die rechte und linke Hand an.
- [UO.EquipT](DE-UO-Commands-06#entry-api-uo-equipt) — Sucht einen Gegenstand nach Grafik im Rucksack und fordert das Anlegen am gewählten Platz an.
- [UO.Equipt](DE-UO-Commands-06#entry-api-uo-equipt-integer) — Fordert Ausrüstung nach numerischem Platz und Grafik an. Gibt zurück, ob der Client die Anforderung angenommen hat.
- [UO.EUO2ID](DE-UO-Commands-05#entry-api-uo-euo2id) — Dekodiert die EasyUO-Literalnotation in Basis 26 mit A=0.
- [UO.EUO2Inj](DE-UO-Commands-05#entry-api-uo-euo2inj) — Dekodiert die EasyUO-Literalnotation in Basis 26 mit A=0.
- [UO.EUO2Type](DE-UO-Commands-05#entry-api-uo-euo2type) — Dekodiert die EasyUO-Literalnotation in Basis 26 mit A=0.
- [UO.Exec](DE-UO-Commands-06#entry-api-uo-exec) — Führt einen Textspielbefehl aus oder führt einen registrierten C#-Delegaten oder eine geladene C#-Datei aus.
- [UO.Exists](DE-UO-Commands-06#entry-api-uo-exists) — Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.
- [UO.ExtChangeProfile](DE-UO-Commands-06#entry-api-uo-extchangeprofile) — Ändert das ausgewählte Profil für die nächste Self-Client-Verbindung, wenn die Sitzung getrennt wird.
- [UO.ExtendedInfo](DE-UO-Commands-06#entry-api-uo-extendedinfo) — Gibt vier Felder der aktuellen Clientverbindungskonfiguration zurück.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](DE-UO-Commands-06#entry-api-uo-fillinfowindow) — Fügt einem Textfenster eine Zeile hinzu und zeigt sie an.
- [UO.FillNewWindow](DE-UO-Commands-06#entry-api-uo-fillnewwindow) — Ersetzt den Inhalt des Textfensters im Client durch den übergebenen Text und zeigt das Fenster an.
- [UO.FilterSpeech](DE-UO-Commands-06#entry-api-uo-filterspeech) — Aktiviert oder deaktiviert den Client-Sprachfilter.
- [UO.FilterWeather](DE-UO-Commands-06#entry-api-uo-filterweather) — Aktiviert oder deaktiviert den Client-Wetterfilter.
- [UO.FindAnyType](DE-UO-Commands-06#entry-api-uo-findanytype) — Findet den am nächsten geladenen mobile mit einem der angegebenen graphic-Körper.
- [UO.FindAtCoord](DE-UO-Commands-06#entry-api-uo-findatcoord) — Sucht nach geladenen Weltobjekten auf einer exakten X/Y-Kachel der aktuellen Karte.
- [UO.FindByNotoriety](DE-UO-Commands-07#entry-api-uo-findbynotoriety) — Findet den nächstgelegenen anderen Charakter/NPC mit einem der angegebenen Bekanntheitsstatus.
- [UO.FindCount](DE-UO-Commands-07#entry-api-uo-findcount) — Liest die Anzahl der Einsen im angegebenen Stapel, wenn ID übergeben wird. Die Form ohne Argumente behält eine eigene Bedeutung: die Anzahl der Objekte der letzten Suche.
- [UO.FindDistance](DE-UO-Commands-07#entry-api-uo-finddistance) — Liest oder ändert den standardmäßigen horizontalen Suchradius.
- [UO.FindFullQuantity](DE-UO-Commands-07#entry-api-uo-findfullquantity) — Liest die Gesamtzahl der Einheiten im letzten Such-Snapshot.
- [UO.FindItem](DE-UO-Commands-07#entry-api-uo-finditem) — Liest serial des ersten Ergebnisses der letzten regulären Suche.
- [UO.FindList](DE-UO-Commands-07#entry-api-uo-findlist) — Sucht nach heruntergeladenen Artikeln oder Mobiltelefonen in mehreren type/hue.
- [UO.FindMan](DE-UO-Commands-07#entry-api-uo-findman) — Findet einen serial nach Bekanntheit, Entfernung, Größe, Körper und hue. Wird zur Vorauswahl eines Ziels ohne automatischen Angriff verwendet.
- [UO.FindMobile](DE-UO-Commands-07#entry-api-uo-findmobile) — Findet mithilfe gemeinsamer Zeichenfolgenfilter den nächstgelegenen geladenen Charakter bzw. die geladene Kreatur. Der Spieler selbst ist ausgeschlossen.
- [UO.FindNotoriety](DE-UO-Commands-07#entry-api-uo-findnotoriety) — Sucht nacheinander nach einem anderen mobile body/type und erlaubt Bekanntheit.
- [UO.FindQuantity](DE-UO-Commands-07#entry-api-uo-findquantity) — Liest die aktuelle Menge im ersten Suchergebnis.
- [UO.FindType](DE-UO-Commands-08#entry-api-uo-findtype) — Sucht nach Elementen und Charakteren, die bereits vom Client heruntergeladen wurden.
- [UO.FindTypeEx](DE-UO-Commands-08#entry-api-uo-findtypeex) — Sucht nach einer Grafik und Farbe in einem Behälter oder auf dem Boden und gibt eine gefundene Grafik zurück ID.
- [UO.FindTypesArrayEx](DE-UO-Commands-08#entry-api-uo-findtypesarrayex) — In einem Durchlauf wird nach verschiedenen Grafiken, Farben und Containern gesucht und das gefundene ID zurückgegeben. Die vollständige Liste wird über GetFoundItems gelesen.
- [UO.FindVertical](DE-UO-Commands-08#entry-api-uo-findvertical) — Liest oder ändert den zulässigen Höhenunterschied in der Standardsuche.
- [UO.FireResist](DE-UO-Commands-08#entry-api-uo-fireresist) — Liest das Widerstandsfeld des aktuellen Charakters: Feuer.
- [UO.Flying](DE-UO-Commands-08#entry-api-uo-flying) — Überprüft, ob der Charakter gerade fliegt.
- [UO.Follow](DE-API-UO-Follow) — Ermöglicht die Hintergrundverfolgung des geladenen Zeichens/NPC oder die Bewegung zu den Punkten X, Y, Z.
- [UO.FollowAccuracyZ](DE-API-UO-FollowAccuracyZ) — Liest oder setzt den maximalen Z-Höhenunterschied für `Follow` anhand der ID eines Charakters oder NPCs.
- [UO.Followers](DE-UO-Commands-08#entry-api-uo-followers) — Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat.
- [UO.FollowersMax](DE-UO-Commands-08#entry-api-uo-followersmax) — Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat.
- [UO.FollowState](DE-API-UO-FollowState) — Liest den Status der Follow-Route, die der aktuellen Skriptausführung gehört. Die Abfrage ist schreibgeschützt.
- [UO.FontColor](DE-UO-Commands-08#entry-api-uo-fontcolor) — Setzt hue auf das nachfolgende lokale UO.UOAMessage dieses Skripts. Ändert nicht die Sprachfarbe des Charakters, das normale UO.Print-, InfoFindList- oder IDE-Thema.
- [UO.Forget](DE-UO-Commands-08#entry-api-uo-forget) — Entfernt ohne Meldung den gespeicherten Namen aus Laufzeitobjekten.
- [UO.FoundedParamId](DE-UO-Commands-08#entry-api-uo-foundedparamid) — Gibt die Nummer der passenden Suchmusteralternative zurück.
- [UO.Frozen](DE-UO-Commands-08#entry-api-uo-frozen) — Überprüft die dem Client bekannte Lähmungsflagge des Charakters.
- [UO.FunRunning](DE-UO-Commands-08#entry-api-uo-funrunning) — Prüft, ob der registrierte C#-Callback mit dem angegebenen Namen ausgeführt wird. Ergebnis 1 ermöglicht manuelle Pause; Eine abgeschlossene oder abgebrochene Aufgabe ergibt 0.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](DE-UO-Commands-08#entry-api-uo-gameserveripstring) — Liest die konfigurierte Serveradresse aus den globalen Einstellungen des Clients.
- [UO.GetAbilityID](DE-UO-Commands-08#entry-api-uo-getabilityid) — Löst den Namen oder die Nummer einer Waffenfähigkeit im ID-Client-Verzeichnis auf.
- [UO.GetAbilityName](DE-UO-Commands-08#entry-api-uo-getabilityname) — Gibt den Namen der Fähigkeit einer Waffe aus ihrem ID-Verzeichnis zurück.
- [UO.GetActiveAbility](DE-UO-Commands-08#entry-api-uo-getactiveability) — Liest den Namen der aktivierten Kampffähigkeit Ihres Charakters.
- [UO.GetAlive](DE-UO-Commands-09#entry-api-uo-getalive) — Überprüft das Vorhandensein eines Objekts ohne Todeszeichen.
- [UO.GetAltName](DE-UO-Commands-09#entry-api-uo-getaltname) — Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.
- [UO.GetArmor](DE-UO-Commands-09#entry-api-uo-getarmor) — Liest das Widerstandsfeld des aktuellen Charakters: physische Rüstung/Widerstand.
- [UO.GetArrayLength](DE-UO-Commands-09#entry-api-uo-getarraylength) — Zählt unmittelbare Array-Zellen für begrenzte Iteration und sicheres Lesen des Index.
- [UO.GetARStatus](DE-UO-Commands-08#entry-api-uo-getarstatus) — Liest das Flag für die automatische Wiederverbindung der aktuellen Managersitzung oder des globalen Clients.
- [UO.GetAutoBuyDelay](DE-UO-Commands-09#entry-api-uo-getautobuydelay) — Verzögerung automatischer Käufe.
- [UO.GetAutoSellDelay](DE-UO-Commands-09#entry-api-uo-getautoselldelay) — Verzögerung automatischer Verkäufe.
- [UO.GetBuffBarInfo](DE-UO-Commands-09#entry-api-uo-getbuffbarinfo) — Gibt einen Schnappschuss der Buff-Symbole des aktuellen Charakters zurück.
- [UO.GetCharsListForShard](DE-UO-Commands-09#entry-api-uo-getcharslistforshard) — Gibt die Charakternamen des aktuellen Shards zurück, die dem Client bekannt sind.
- [UO.GetCliloc](DE-UO-Commands-09#entry-api-uo-getcliloc) — Liest den fertigen Objekteigenschaftentext aus OPL. GetTooltip und GetCliloc sind Synonyme.
- [UO.GetClilocByID](DE-UO-Commands-09#entry-api-uo-getclilocbyid) — Übersetzt die Cliloc-Vorlage aus Spieldateien und ersetzt die übergebenen Parameter.
- [UO.GetColdResist](DE-UO-Commands-09#entry-api-uo-getcoldresist) — Liest das Widerstandsfeld des aktuellen Charakters: kalt.
- [UO.GetColor](DE-UO-Commands-09#entry-api-uo-getcolor) — Liest das hue-Objekt und formatiert es als hexadezimale Zeichenfolge.
- [UO.GetContent](DE-UO-Commands-09#entry-api-uo-getcontent) — Liest den direkten Inhalt eines Containers oder geladener Gegenstände am Boden.
- [UO.GetContextMenu](DE-UO-Commands-09#entry-api-uo-getcontextmenu) — Liest die Elementzeichenfolgen des aktuellen Kontextmenümodells.
- [UO.GetDead](DE-UO-Commands-09#entry-api-uo-getdead) — Überprüft den Tod eines Charakters.
- [UO.GetDex](DE-UO-Commands-09#entry-api-uo-getdex) — Liest die aktuelle Beweglichkeit (Dexterity, DEX) des Charakters.
- [UO.GetDexterity](DE-UO-Commands-09#entry-api-uo-getdexterity) — Liest die aktuelle Beweglichkeit (Dexterity, DEX) des Charakters.
- [UO.GetDir](DE-UO-Commands-09#entry-api-uo-getdir) — Liest die Zeichenrichtung aus dem Clientmodell.
- [UO.GetDirection](DE-UO-Commands-09#entry-api-uo-getdirection) — Liest die Zeichenrichtung aus dem Clientmodell.
- [UO.GetDistance](DE-UO-Commands-09#entry-api-uo-getdistance) — Misst den Abstand in Zellen basierend auf den maximalen X/Y-Unterschieden. Dies ist eine geometrische Schätzung ohne Wegfindung.
- [UO.GetEasyUO](DE-UO-Commands-09#entry-api-uo-geteasyuo) — Liest eine Zeichenfolge aus der Windows-Registrierung des Benutzers EasyUO.
- [UO.GetEnergyResist](DE-UO-Commands-09#entry-api-uo-getenergyresist) — Liest das Widerstandsfeld des aktuellen Charakters: Energie.
- [UO.GetEquipment](DE-UO-Commands-09#entry-api-uo-getequipment) — Liest die Liste der Geräte auf Objektebenen ungleich Null.
- [UO.GetFindedList](DE-UO-Commands-09#entry-api-uo-getfindedlist) — Erstellt eine Kopie der Liste ID der letzten normalen Suche.
- [UO.GetFireResist](DE-UO-Commands-09#entry-api-uo-getfireresist) — Liest das Widerstandsfeld des aktuellen Charakters: Feuer.
- [UO.GetFlags](DE-UO-Commands-09#entry-api-uo-getflags) — Liest die Entity.Flags-Bitmaske aus einem lokal bekannten Objekt.
- [UO.GetFlying](DE-UO-Commands-09#entry-api-uo-getflying) — Überprüft, ob der Charakter gerade fliegt.
- [UO.GetFollowers](DE-UO-Commands-10#entry-api-uo-getfollowers) — Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat.
- [UO.GetFollowersMax](DE-UO-Commands-10#entry-api-uo-getfollowersmax) — Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat.
- [UO.GetFoundedText](DE-UO-Commands-10#entry-api-uo-getfoundedtext) — Gibt den Text des ausgewählten Protokolleintrags zurück.
- [UO.GetFoundedTextColor](DE-UO-Commands-10#entry-api-uo-getfoundedtextcolor) — Gibt die Farbe des ausgewählten Protokolleintrags zurück.
- [UO.GetFoundedTextID](DE-UO-Commands-10#entry-api-uo-getfoundedtextid) — Gibt die Nummer der passenden Suchmusteralternative zurück.
- [UO.GetFoundedTextIndex](DE-UO-Commands-10#entry-api-uo-getfoundedtextindex) — Gibt den aktuellen Index des ausgewählten Eintrags zurück, sofern dieser noch im Protokoll gespeichert ist.
- [UO.GetFoundedTextSerial](DE-UO-Commands-10#entry-api-uo-getfoundedtextserial) — Gibt serial den Autor des ausgewählten Journaleintrags zurück.
- [UO.GetFoundedTextTimer](DE-UO-Commands-10#entry-api-uo-getfoundedtexttimer) — Gibt den Millisekunden-Zeitstempel des ausgewählten Protokolleintrags zurück.
- [UO.GetFoundItems](DE-UO-Commands-10#entry-api-uo-getfounditems) — Erstellt eine Kopie der Liste ID der letzten normalen Suche.
- [UO.GetFrozen](DE-UO-Commands-10#entry-api-uo-getfrozen) — Überprüft die dem Client bekannte Lähmungsflagge des Charakters.
- [UO.GetGlobal](DE-API-UO-GetGlobal) — Liest einen Textwert aus dem für Skripte und Profile gemeinsamen Speicher.
- [UO.GetGlobalShared](DE-API-UO-GetGlobalShared) — Liest einen Textwert aus dem für Skripte und Profile gemeinsamen Speicher.
- [UO.GetGold](DE-UO-Commands-10#entry-api-uo-getgold) — Liest die Goldmenge aus dem Status des aktuellen Charakters.
- [UO.GetGraphic](DE-UO-Commands-10#entry-api-uo-getgraphic) — Liest den graphic eines Elements oder den body eines Zeichens und gibt ihn in hexadezimalem Text zurück.
- [UO.GetGump](DE-API-UO-GetGump) — Liest ein Feld des ausgewählten Server-Gumps. Ermöglicht Ihnen, die Fensterauswahl explizit festzulegen.
- [UO.GetGumpButtonsDescription](DE-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) — Gibt Beschreibungen der regulären Server-Gump-Schaltflächen zurück.
- [UO.GetGumpCount](DE-UO-Commands-10#entry-api-uo-getgumpcount) — Kurzfassung GetGumpsCount: Anzahl der aktiven Server-Gumps.
- [UO.GetGumpFullLines](DE-UO-Commands-10#entry-api-uo-getgumpfulllines) — Gibt Beschreibungen aller lebenden Elemente zurück, einschließlich verschachtelter Server-Gumps.
- [UO.GetGumpID](DE-UO-Commands-10#entry-api-uo-getgumpid) — Liest die GumpID-Fenstertyp-ID aus dem Gump-Index des Servers.
- [UO.GetGumpInfo](DE-API-UO-GetGumpInfo) — Gibt eine konsistente Momentaufnahme der Bezeichner und Elemente eines einzelnen Server-Gumps zurück.
- [UO.GetGumpsCount](DE-UO-Commands-10#entry-api-uo-getgumpscount) — Gibt die Anzahl der aktiven Server-Gumps zurück.
- [UO.GetGumpSerial](DE-UO-Commands-10#entry-api-uo-getgumpserial) — Liest serial Instanz-/Fensterbesitzer nach Server-Gump-Index.
- [UO.GetGumpShortLines](DE-UO-Commands-10#entry-api-uo-getgumpshortlines) — Gibt Beschreibungen von Textelementen und Schaltflächen des Server-Gumps zurück.
- [UO.GetGumpTextLines](DE-UO-Commands-10#entry-api-uo-getgumptextlines) — Gibt nicht leere Texte von Beschriftungen, HTML, Eingabefeldern und Beschriftungen von Server-Gump-Schaltern zurück.
- [UO.GetHidden](DE-UO-Commands-10#entry-api-uo-gethidden) — Testet die Tarnung des Charakters.
- [UO.GetHP](DE-UO-Commands-10#entry-api-uo-gethp) — Liest den aktuellen Zustand aus dem lokalen Modell.
- [UO.GetIgnoreList](DE-UO-Commands-10#entry-api-uo-getignorelist) — Zeigt bestimmte ID an, die dem serial-Filter bis Ignore hinzugefügt wurden.
- [UO.GetInfo](DE-UO-Commands-10#entry-api-uo-getinfo) — Gibt den Zeichennamen nur für die genaue Zeichenauswahl zurück.
- [UO.GetInt](DE-UO-Commands-10#entry-api-uo-getint) — Liest die aktuelle Intelligenz (Intelligence, INT) des Charakters.
- [UO.GetIntelligence](DE-UO-Commands-10#entry-api-uo-getintelligence) — Liest die aktuelle Intelligenz (Intelligence, INT) des Charakters.
- [UO.GetJournal](DE-UO-Commands-10#entry-api-uo-getjournal) — Liest den Text einer Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Zeile* aus.
- [UO.GetJournalColor](DE-UO-Commands-10#entry-api-uo-getjournalcolor) — Liest das hue-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
- [UO.GetJournalSerial](DE-UO-Commands-10#entry-api-uo-getjournalserial) — Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
- [UO.GetLandscapeTile](DE-UO-Commands-11#entry-api-uo-getlandscapetile) — Liest das Land einer Zelle der aktuellen Karte.
- [UO.GetLandTileAt](DE-UO-Commands-11#entry-api-uo-getlandtileat) — Gibt den erweiterten Grundbucheintrag der ausgewählten Zelle zurück.
- [UO.GetLandTileData](DE-UO-Commands-11#entry-api-uo-getlandtiledata) — Liest den erweiterten Landreferenzdatensatz aus Tiledata.
- [UO.GetLandTilesArray](DE-UO-Commands-11#entry-api-uo-getlandtilesarray) — Sucht nach Landplättchen bei graphic/type in einem Rechteck.
- [UO.GetLandTilesArrayEx](DE-UO-Commands-11#entry-api-uo-getlandtilesarrayex) — Sucht nach Landplättchen bei graphic/type in einem Rechteck.
- [UO.GetLastMenuItems](DE-UO-Commands-11#entry-api-uo-getlastmenuitems) — Liest die Elemente des bereits geöffneten alten Servermenüs.
- [UO.GetLayer](DE-UO-Commands-11#entry-api-uo-getlayer) — Liest den Namen des Ausrüstungsplatzes eines Gegenstands.
- [UO.GetLayerCount](DE-UO-Commands-11#entry-api-uo-getlayercount) — Zählt Nicht-Erdgeometrie-Datensätze in einer Zelle.
- [UO.GetLife](DE-UO-Commands-11#entry-api-uo-getlife) — Liest den aktuellen Zustand aus dem lokalen Modell.
- [UO.GetLocked](DE-UO-Commands-11#entry-api-uo-getlocked) — Überprüft mobile Lähmung.
- [UO.GetLuck](DE-UO-Commands-11#entry-api-uo-getluck) — Liest den Statuszähler deines Charakters: Glückspunkte.
- [UO.GetMana](DE-UO-Commands-11#entry-api-uo-getmana) — Liest das aktuelle Mana aus dem lokalen Modell.
- [UO.GetMapCell](DE-UO-Commands-11#entry-api-uo-getmapcell) — Liest graphic, Höhe und Landflaggen in einem Kartenquadrat.
- [UO.GetMaxHP](DE-UO-Commands-11#entry-api-uo-getmaxhp) — Liest den maximalen Zustand aus dem lokalen Modell.
- [UO.GetMaxLife](DE-UO-Commands-11#entry-api-uo-getmaxlife) — Liest den maximalen Zustand aus dem lokalen Modell.
- [UO.GetMaxMana](DE-UO-Commands-11#entry-api-uo-getmaxmana) — Liest maximales Mana vom lokalen Modell.
- [UO.GetMaxStam](DE-UO-Commands-11#entry-api-uo-getmaxstam) — Liest die maximale Ausdauer aus dem lokalen Modell.
- [UO.GetMaxStamina](DE-UO-Commands-11#entry-api-uo-getmaxstamina) — Liest die maximale Ausdauer aus dem lokalen Modell.
- [UO.GetMaxWeight](DE-UO-Commands-11#entry-api-uo-getmaxweight) — Liest den Statuszähler deines Charakters: maximales Gewicht in Steinen.
- [UO.GetMenuItems](DE-UO-Commands-11#entry-api-uo-getmenuitems) — Liest die Elemente des bereits geöffneten alten Servermenüs.
- [UO.GetMenuItemsEx](DE-UO-Commands-11#entry-api-uo-getmenuitemsex) — Liest die Elemente des bereits geöffneten alten Servermenüs.
- [UO.GetMobile](DE-UO-Commands-11#entry-api-uo-getmobile) — Erfasst nacheinander einen kompakten Datensatz der Eigenschaften ID.
- [UO.GetMobiles](DE-UO-Commands-11#entry-api-uo-getmobiles) — Ruft ein Array ID passender geladener Zeichen/NPC ab.
- [UO.GetMultiAllParts](DE-UO-Commands-11#entry-api-uo-getmultiallparts) — Liest Aufzeichnungen einer Komponente eines Hauses.
- [UO.GetMultiPartsAtPosition](DE-UO-Commands-11#entry-api-uo-getmultipartsatposition) — Liest die Komponenten von Häusern in der angegebenen Weltzelle.
- [UO.GetMultis](DE-UO-Commands-11#entry-api-uo-getmultis) — Liste der geladenen Objekte, die vom Client als Home/Multi erkannt wurden.
- [UO.GetName](DE-UO-Commands-12#entry-api-uo-getname) — Liest den Namen eines dem Client bekannten Gegenstands oder Charakters.
- [UO.GetNextStepZ](DE-UO-Commands-12#entry-api-uo-getnextstepz) — Berechnet die geschätzte Höhe der nächsten Stufe in der angegebenen Richtung.
- [UO.GetNotoriety](DE-UO-Commands-12#entry-api-uo-getnotoriety) — Liest den Ruf des Charakters aus dem Clientmodell.
- [UO.GetParalisa](DE-UO-Commands-12#entry-api-uo-getparalisa) — Überprüft die dem Client bekannte Lähmungsflagge des Charakters.
- [UO.GetParalysed](DE-UO-Commands-12#entry-api-uo-getparalysed) — Überprüft die dem Client bekannte Lähmungsflagge des Charakters.
- [UO.GetParalyzed](DE-UO-Commands-12#entry-api-uo-getparalyzed) — Überprüft die dem Client bekannte Lähmungsflagge des Charakters.
- [UO.GetParent](DE-UO-Commands-12#entry-api-uo-getparent) — Liest das unmittelbare übergeordnete Element des Elements.
- [UO.GetPathArray](DE-UO-Commands-12#entry-api-uo-getpatharray) — Gibt den Pfad von der aktuellen Position des Charakters zu X/Y zurück, ohne eine Bewegung auszuführen.
- [UO.GetPathArray3D](DE-UO-Commands-12#entry-api-uo-getpatharray3d) — Berechnet ein Array des vollständigen Pfads zwischen zwei Punkten auf der Welt mit Höhenkontrolle und zusätzlichen Filtern.
- [UO.GetPauseScriptOnDisconnectStatus](DE-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus) — Liest die Trennungs-Pausenrichtlinie des aktuellen C#-Ausführungseigentümers.
- [UO.GetPetsCurrent](DE-UO-Commands-12#entry-api-uo-getpetscurrent) — Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat.
- [UO.GetPetsMax](DE-UO-Commands-12#entry-api-uo-getpetsmax) — Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat.
- [UO.GetPhysicalResist](DE-UO-Commands-12#entry-api-uo-getphysicalresist) — Liest das Widerstandsfeld des aktuellen Charakters: physische Rüstung/Widerstand.
- [UO.GetPing](DE-UO-Commands-12#entry-api-uo-getping) — Liest die Antwortverzögerung des Spielservers. Ohne Argument wird die letzte Dimension verwendet; mit einer Zeitüberschreitung fordert eine neue Antwort an.
- [UO.GetPlayerStatusText](DE-UO-Commands-12#entry-api-uo-getplayerstatustext) — Erzeugt einen kurzen Text mit dem Namen und dem Zustand des Objekts.
- [UO.GetPoisoned](DE-UO-Commands-12#entry-api-uo-getpoisoned) — Überprüft die Vergiftung des Charakters.
- [UO.GetPoisonResist](DE-UO-Commands-12#entry-api-uo-getpoisonresist) — Liest das Widerstandsfeld des aktuellen Charakters: Gift.
- [UO.GetPrice](DE-UO-Commands-12#entry-api-uo-getprice) — Liest den Item.Price, der dem Kunden für den serial-Artikel bekannt ist.
- [UO.GetProfile](DE-UO-Commands-12#entry-api-uo-getprofile) — Liest die öffentliche Zeichenbeschreibung, die der Server für das Profilfenster sendet.
- [UO.GetQuantity](DE-UO-Commands-12#entry-api-uo-getquantity) — Liest die Anzahl der Einheiten in einem Artikelstapel.
- [UO.GetQuestArrow](DE-UO-Commands-12#entry-api-uo-getquestarrow) — Liest die Position des Server-Task-Pfeils. Ermöglicht dem Skript zu wissen, wohin der vom Server empfangene Pfeil zeigt; Sie liest den Track-Befehl nicht.
- [UO.GetRace](DE-UO-Commands-12#entry-api-uo-getrace) — Liest die Rasse des Charakters aus dem Clientmodell.
- [UO.GetResist](DE-UO-Commands-12#entry-api-uo-getresist) — Liest einen der Widerstände Ihres Charakters mithilfe eines numerischen oder String-Selektors.
- [UO.GetResistCold](DE-UO-Commands-13#entry-api-uo-getresistcold) — Liest das Widerstandsfeld des aktuellen Charakters: kalt.
- [UO.GetResistEnergy](DE-UO-Commands-13#entry-api-uo-getresistenergy) — Liest das Widerstandsfeld des aktuellen Charakters: Energie.
- [UO.GetResistFire](DE-UO-Commands-13#entry-api-uo-getresistfire) — Liest das Widerstandsfeld des aktuellen Charakters: Feuer.
- [UO.GetResistPhysical](DE-UO-Commands-13#entry-api-uo-getresistphysical) — Liest das Widerstandsfeld des aktuellen Charakters: physische Rüstung/Widerstand.
- [UO.GetResistPoison](DE-UO-Commands-13#entry-api-uo-getresistpoison) — Liest das Widerstandsfeld des aktuellen Charakters: Gift.
- [UO.GetRun](DE-UO-Commands-13#entry-api-uo-getrun) — Überprüft die Laufflagge in der letzten bekannten Richtung mobile.
- [UO.GetRunMountTimer](DE-UO-Commands-13#entry-api-uo-getrunmounttimer) — Zeigt das konfigurierte Intervall eines Pferdelaufschritts in Millisekunden an.
- [UO.GetRunUnMountTimer](DE-UO-Commands-13#entry-api-uo-getrununmounttimer) — Zeigt das konfigurierte Intervall eines Gehschritts in Millisekunden an.
- [UO.GetScriptName](DE-UO-Commands-13#entry-api-uo-getscriptname) — Liest den Anzeigenamen des aktiven Laufs.
- [UO.GetScriptPath](DE-UO-Commands-13#entry-api-uo-getscriptpath) — Liest den Pfad der aktiven Startquelldatei.
- [UO.GetScriptsCount](DE-UO-Commands-13#entry-api-uo-getscriptscount) — Zählt aktive Ausführungen in diesem Client.
- [UO.GetScriptsList](DE-UO-Commands-13#entry-api-uo-getscriptslist) — Gibt die aktuellen numerischen Skriptindizes zurück.
- [UO.GetScriptState](DE-UO-Commands-13#entry-api-uo-getscriptstate) — Liest den Ausführungsstatus nach Index.
- [UO.GetSerial](DE-UO-Commands-13#entry-api-uo-getserial) — Löst den Objektnamen in seinen serial auf und formatiert serial als Hex-String.
- [UO.GetSex](DE-UO-Commands-13#entry-api-uo-getsex) — Liest den Geschlechts- und Rassencode aus dem Clientmodell.
- [UO.GetShopList](DE-UO-Commands-13#entry-api-uo-getshoplist) — Liest die Produkte des letzten aktiven Angebots des NPC-Verkäufers. Ermöglicht die Überprüfung von Art, Menge und Preis vor dem Kauf oder Verkauf.
- [UO.GetSkillCap](DE-UO-Commands-13#entry-api-uo-getskillcap) — Liest das vom Server empfangene Skill-Limit.
- [UO.GetSkillCurrentValue](DE-UO-Commands-13#entry-api-uo-getskillcurrentvalue) — Liest den effektiven Wert der Fertigkeit mit Modifikatoren.
- [UO.GetSkillLockState](DE-UO-Commands-13#entry-api-uo-getskilllockstate) — Liest den lokalen Skill-Änderungsmodus.
- [UO.GetSkillValue](DE-UO-Commands-13#entry-api-uo-getskillvalue) — Liest den Basiswert der Fertigkeit ohne Modifikatoren.
- [UO.GetStam](DE-UO-Commands-13#entry-api-uo-getstam) — Liest die aktuelle Ausdauer aus dem lokalen Modell.
- [UO.GetStamina](DE-UO-Commands-13#entry-api-uo-getstamina) — Liest die aktuelle Ausdauer aus dem lokalen Modell.
- [UO.GetStaticArt](DE-UO-Commands-13#entry-api-uo-getstaticart) — Ruft ein einzelnes Grafikbild aus den installierten Ultima Online-Grafikdateien ab und gibt es im BMP-Format im Speicher zurück.
- [UO.GetStaticTileAt](DE-UO-Commands-13#entry-api-uo-getstatictileat) — Gibt einen erweiterten Datensatz eines Datensatzes über dem Boden der ausgewählten Zelle zurück.
- [UO.GetStaticTileData](DE-UO-Commands-13#entry-api-uo-getstatictiledata) — Liest den statischen erweiterten Referenzeintrag graphic aus Tiledata.
- [UO.GetStaticTiles](DE-UO-Commands-14#entry-api-uo-getstatictiles) — Liest Einträge über dem Boden in einer Zelle der aktuellen Karte.
- [UO.GetStaticTilesArray](DE-UO-Commands-14#entry-api-uo-getstatictilesarray) — Sucht nach statischen/Multi-/Item-Einträgen nach graphic/type in einem Rechteck.
- [UO.GetStaticTilesArrayEx](DE-UO-Commands-14#entry-api-uo-getstatictilesarrayex) — Sucht nach statischen/Multi-/Item-Einträgen nach graphic/type in einem Rechteck.
- [UO.GetStatLockState](DE-UO-Commands-13#entry-api-uo-getstatlockstate) — Liest den lokalen Merkmalsänderungsmodus.
- [UO.GetStatus](DE-UO-Commands-14#entry-api-uo-getstatus) — Sendet eine Serveranfrage für den Status des angegebenen mobile.
- [UO.GetStr](DE-UO-Commands-14#entry-api-uo-getstr) — Liest die aktuelle Leistung (Strength, Konvert.ToString) des Zeichens.
- [UO.GetStrength](DE-UO-Commands-14#entry-api-uo-getstrength) — Liest die aktuelle Leistung (Strength, Konvert.ToString) des Zeichens.
- [UO.GetSurfaceZ](DE-UO-Commands-14#entry-api-uo-getsurfacez) — Liest die durchschnittliche Höhe der Bodenoberfläche in einer Zelle.
- [UO.GetTileFlags](DE-UO-Commands-14#entry-api-uo-gettileflags) — Liest die Eigenschaftsbitmaske graphic aus dem Tiledata-Eintrag.
- [UO.GetTileHeight](DE-UO-Commands-14#entry-api-uo-gettileheight) — Liest die Höhe graphic aus dem Tiledata-Eintrag.
- [UO.GetTileLayer](DE-UO-Commands-14#entry-api-uo-gettilelayer) — Liest die Equipment-Layer-Nummer aus dem Tiledata-Eintrag.
- [UO.GetTileName](DE-UO-Commands-14#entry-api-uo-gettilename) — Liest den Namen graphic aus dem Tiledata-Eintrag.
- [UO.GetTileXYM](DE-UO-Commands-14#entry-api-uo-gettilexym) — Liest das übereinstimmende graphic ID aus der Objektkette der Zelle der aktuell geladenen Spielkarte.
- [UO.GetTitle](DE-UO-Commands-14#entry-api-uo-gettitle) — Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.
- [UO.GetTooltip](DE-UO-Commands-14#entry-api-uo-gettooltip) — Liest den fertigen Objekteigenschaftentext aus OPL. GetTooltip und GetCliloc sind Synonyme.
- [UO.GetTooltipRec](DE-UO-Commands-14#entry-api-uo-gettooltiprec) — Liest strukturierte Eigenschaften: Cliloc ID und Parameter jedes Eintrags OPL.
- [UO.GetTradeContainer](DE-UO-Commands-14#entry-api-uo-gettradecontainer) — Gibt den numerischen serial eines von zwei Austauschcontainern zurück.
- [UO.GetTradeOpponent](DE-UO-Commands-14#entry-api-uo-gettradeopponent) — Gibt den numerischen serial des Partnerzeichens zurück.
- [UO.GetTradeOpponentName](DE-UO-Commands-14#entry-api-uo-gettradeopponentname) — Gibt den zusammen mit dem Austauschfenster erhaltenen Partnernamen zurück.
- [UO.GetType](DE-UO-Commands-14#entry-api-uo-gettype) — Liest den numerischen graphic eines Elements oder body eines Zeichens.
- [UO.GetUserCodepage](DE-UO-Commands-14#entry-api-uo-getusercodepage) — Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.
- [UO.GetUserStatic](DE-UO-Commands-14#entry-api-uo-getuserstatic) — Liest einen gespeicherten statischen Benutzerdatensatz.
- [UO.GetUserStatics](DE-UO-Commands-14#entry-api-uo-getuserstatics) — Liest den Status.UserStatics.
- [UO.GetWalkMountTimer](DE-UO-Commands-14#entry-api-uo-getwalkmounttimer) — Zeigt das konfigurierte Intervall eines Schrittes beim Pferderücken in Millisekunden an.
- [UO.GetWalkUnmountTimer](DE-UO-Commands-14#entry-api-uo-getwalkunmounttimer) — Zeigt das konfigurierte Intervall eines Gehschritts in Millisekunden an.
- [UO.GetWeaponAbilities](DE-UO-Commands-14#entry-api-uo-getweaponabilities) — Bridge liest Player.Abilities, wendet ((byte)Wert & 0x7F an) und speichert positive ID in der ursprünglichen Reihenfolge.
- [UO.GetWeight](DE-UO-Commands-14#entry-api-uo-getweight) — Liest den Statuszähler deines Charakters: aktuelles Gewicht in Steinen.
- [UO.GetWord](DE-UO-Commands-14#entry-api-uo-getword) — Ruft ein einzelnes Wort oder Feld aus Text ab. Nützlich zum Parsen von Koordinaten, einer Prioritätenliste oder gespeicherten Skripteinstellungen.
- [UO.GetWordCount](DE-UO-Commands-14#entry-api-uo-getwordcount) — Zählt nicht leere Textfelder. Ermöglicht Ihnen, die Anzahl der Koordinaten vor dem Parsen zu überprüfen und die Grenzen der Aufzählung der Liste zu bestimmen.
- [UO.GetWorldCell](DE-UO-Commands-15#entry-api-uo-getworldcell) — Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente im ausgewählten Bereich.
- [UO.GetWorldItems](DE-UO-Commands-15#entry-api-uo-getworlditems) — Gibt ein Array ID von Weltelementen oder dem ausgewählten Container zurück.
- [UO.GetWorldNum](DE-UO-Commands-15#entry-api-uo-getworldnum) — Liest die aktuelle Kartennummer vom Client-Modell.
- [UO.GetWorldTilesArray](DE-UO-Commands-15#entry-api-uo-getworldtilesarray) — Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente im ausgewählten Bereich.
- [UO.GetX](DE-UO-Commands-15#entry-api-uo-getx) — Liest das X-Feld des geladenen Objekts oder des aktuellen Zeichens.
- [UO.GetY](DE-UO-Commands-15#entry-api-uo-gety) — Liest das Y-Feld des geladenen Objekts oder des aktuellen Zeichens.
- [UO.GetYellowBar](DE-UO-Commands-15#entry-api-uo-getyellowbar) — Überprüft die gelbe Gesundheitsbalkenflagge mobile.
- [UO.GetZ](DE-UO-Commands-15#entry-api-uo-getz) — Liest das Z-Feld des geladenen Objekts oder des aktuellen Zeichens.
- [UO.GListClear](DE-UO-Commands-08#entry-api-uo-glistclear) — Löscht die gesamte temporäre Liste vor einer neuen Reihe von Aktionen.
- [UO.GListGet](DE-UO-Commands-08#entry-api-uo-glistget) — Liest einen Wert aus einer temporären Liste nach Regel- oder Zählernamen.
- [UO.GListPosName](DE-UO-Commands-08#entry-api-uo-glistposname) — Liest den Datensatznamen anhand seiner Position, um die Regeln aufzuzählen.
- [UO.GListPosValue](DE-UO-Commands-08#entry-api-uo-glistposvalue) — Liest den Wert eines Eintrags nach Position, z. B. graphic, aus einer vorab ausgefüllten Liste.
- [UO.GListSet](DE-UO-Commands-08#entry-api-uo-glistset) — Schreibt einen benannten Wert in eine temporäre Liste: zum Beispiel graphic Beuteregeln oder Zähler für verarbeitete Gegenstände.
- [UO.GListSize](DE-UO-Commands-08#entry-api-uo-glistsize) — Zählt benannte Einträge in einer temporären Liste, um zu prüfen, ob sie leer sind oder Brute-Force einzuschränken.
- [UO.GlobalChatActiveChannel](DE-UO-Commands-15#entry-api-uo-globalchatactivechannel) — Liest ChatManager.CurrentChannelName.
- [UO.GlobalChatChannelsList](DE-UO-Commands-15#entry-api-uo-globalchatchannelslist) — Bridge gibt ChatManager.Channels.Keys.OrderBy(name => name) zurück.
- [UO.GlobalChatJoinChannel](DE-UO-Commands-15#entry-api-uo-globalchatjoinchannel) — Fordert den Zugang zum globalen Chat-Kanal an.
- [UO.GlobalChatLeaveChannel](DE-UO-Commands-15#entry-api-uo-globalchatleavechannel) — Anfragen zum Verlassen des globalen Chat-Kanals.
- [UO.GlobalChatSendMsg](DE-UO-Commands-15#entry-api-uo-globalchatsendmsg) — Sendet eine Nachricht an den globalen Chat.
- [UO.Gold](DE-UO-Commands-15#entry-api-uo-gold) — Liest die Goldmenge aus dem Status des aktuellen Charakters.
- [UO.Grab](DE-UO-Commands-15#entry-api-uo-grab) — Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.
- [UO.Ground](DE-UO-Commands-15#entry-api-uo-ground) — Gibt einen speziellen Landbezeichner für den Suchcontainerparameter oder das Übertragungsziel zurück.
- [UO.GumpAutoCheckBox](DE-UO-Commands-15#entry-api-uo-gumpautocheckbox) — Setzt den Wert des Elements einmal im ersten geeigneten Server-Gump; Wenn das Element noch nicht existiert, wird das Warten erspart.
- [UO.GumpAutoRadiobutton](DE-UO-Commands-15#entry-api-uo-gumpautoradiobutton) — Setzt den Wert des Elements einmal im ersten geeigneten Server-Gump; Wenn das Element noch nicht existiert, wird das Warten erspart.
- [UO.GumpAutoTextEntry](DE-UO-Commands-15#entry-api-uo-gumpautotextentry) — Setzt den Wert des Elements einmal im ersten geeigneten Server-Gump; Wenn das Element noch nicht existiert, wird das Warten erspart.
- [UO.GumpExists](DE-UO-Commands-15#entry-api-uo-gumpexists) — Überprüft das Vorhandensein eines Server-Gump mithilfe eines Selektors oder des genauen Paares serial/GumpID.
- [UO.GumpObject](DE-UO-Commands-15#entry-api-uo-gumpobject) — Wählt einen vorhandenen Server-Gump für nachfolgende Aufrufe aus.

<a name="uo-letter-h"></a>

## H

- [UO.Help](DE-UO-Commands-16#entry-api-uo-help) — Zeigt einen lokalen Hinweis zur C# Scripts IDE.
- [UO.HelpRequest](DE-UO-Commands-16#entry-api-uo-helprequest) — Fordert das Server-Hilfemenü an.
- [UO.Hex2Int](DE-UO-Commands-16#entry-api-uo-hex2int) — Konvertiert einen numerischen Wert oder numerischen Text in int.
- [UO.Hidden](DE-UO-Commands-16#entry-api-uo-hidden) — Testet die Tarnung des Charakters.
- [UO.Hide](DE-API-UO-Hide) — Hide blendet geladene Objekte lokal aus, ohne Hiding zu verwenden.
- [UO.HighJournal](DE-UO-Commands-16#entry-api-uo-highjournal) — Gibt den maximal verfügbaren Protokollindex zurück.
- [UO.HP](DE-UO-Commands-15#entry-api-uo-hp) — Liest den aktuellen Zustand aus dem lokalen Modell.
- [UO.HTTP_Body](DE-UO-Commands-15#entry-api-uo-http_body) — Liest den Text der letzten HTTP-Antwort dieses Skripts.
- [UO.HTTP_Get](DE-UO-Commands-15#entry-api-uo-http_get) — Lädt Daten auf HTTP/HTTPS. Geeignet zum Lesen von Einstellungen aus Ihrem Dienst oder zum Empfangen einer Datei; verwaltet die Spielverbindung nicht und führt den heruntergeladenen Code nicht aus.
- [UO.HTTP_Header](DE-UO-Commands-15#entry-api-uo-http_header) — Liest die Header der letzten HTTP-Antwort dieses Skripts: zum Beispiel Content-Type, um das deklarierte Datenformat herauszufinden.
- [UO.HTTP_Post](DE-UO-Commands-15#entry-api-uo-http_post) — Sendet mit der Methode POST einen Text an seinen HTTP-Dienst und gibt den Antworttext zurück.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](DE-UO-Commands-16#entry-api-uo-ignore) — Fügt serial zur normalen Such-Ignorierungsliste hinzu oder entfernt sie daraus.
- [UO.IgnoreDistanceCheck](DE-UO-Commands-16#entry-api-uo-ignoredistancecheck) — Ohne Argument lesen; mit einem Argument ändern — lokale Entfernungsprüfung überspringen.
- [UO.IgnoreOff](DE-UO-Commands-16#entry-api-uo-ignoreoff) — Entfernt einen serial aus der normalen Ignorierliste.
- [UO.IgnoreReset](DE-UO-Commands-16#entry-api-uo-ignorereset) — Löscht die normale Liste der ignorierten serial.
- [UO.IgnoreStaminaCheck](DE-UO-Commands-16#entry-api-uo-ignorestaminacheck) — Ohne Argument lesen; mit einem Argument ändern — lokale Ausdauerschwelle überspringen.
- [UO.Info](DE-API-UO-Info) — Zeigt Daten eines geladenen Gegenstands oder einer Kreatur. Skripte erhalten den Bericht als Text.
- [UO.InfoColor](DE-API-UO-InfoColor) — Liest die Farbe eines Gegenstands oder einer Figur. Ohne Argumente fragt der Chat nach dem Ziel, das Skript nutzt das letzte Ziel.
- [UO.InfoFindList](DE-API-UO-InfoFindList) — Zeigt Einträge der Suchliste und ihre Anzahl.
- [UO.InfoGump](DE-API-UO-InfoGump) — Liest ein geöffnetes Spielfenster per ID oder Index. Ohne Argumente wird das letzte gewählt.
- [UO.InfoGumps](DE-API-UO-InfoGumps) — Listet geöffnete Spielfenster auf.
- [UO.InfoTile](DE-API-UO-InfoTile) — Liest Eigenschaften eines Kartenfelds. Ohne Argumente liest das Skript das Feld unter der eigenen Figur.
- [UO.Inj2EUO](DE-UO-Commands-16#entry-api-uo-inj2euo) — Kodiert die 32-Bit-Zahl serial mit den Buchstaben A..Z für EasyUO.
- [UO.InJournal](DE-UO-Commands-16#entry-api-uo-injournal) — Sucht im lokalen Protokoll nach einer Nachricht und speichert den gefundenen Datensatz mit seinen Feldern.
- [UO.InJournalBetweenTimes](DE-UO-Commands-16#entry-api-uo-injournalbetweentimes) — Sucht nach einer Zeichenfolge zwischen zwei Ausführungszeitstempeln und speichert den neuesten übereinstimmenden Eintrag.
- [UO.InParty](DE-UO-Commands-16#entry-api-uo-inparty) — Überprüft das Vorhandensein einer aktuellen Gruppe basierend auf dem Party-Status des Clients.
- [UO.Int](DE-UO-Commands-16#entry-api-uo-int) — Liest die aktuelle Intelligenz (Intelligence, INT) des Charakters.
- [UO.Int2Hex](DE-UO-Commands-16#entry-api-uo-int2hex) — Formatiert int als hexadezimale serial-Zeichenfolge.
- [UO.Intelligence](DE-UO-Commands-16#entry-api-uo-intelligence) — Liest die aktuelle Intelligenz (Intelligence, INT) des Charakters.
- [UO.InviteToParty](DE-UO-Commands-16#entry-api-uo-invitetoparty) — Fordert eine Einladung für einen Charakter an, der Gruppe beizutreten.
- [UO.IsActiveSpellAbility](DE-UO-Commands-16#entry-api-uo-isactivespellability) — Überprüft, ob der Server den aktiven Status der ausgewählten Fähigkeit/des ausgewählten Zaubers gemeldet hat.
- [UO.IsAlive](DE-UO-Commands-16#entry-api-uo-isalive) — Überprüft das Vorhandensein eines Objekts ohne Todeszeichen.
- [UO.IsContainer](DE-UO-Commands-16#entry-api-uo-iscontainer) — Überprüft das Container-Flag in den Kacheldaten des Grafiktyps des geladenen Elements.
- [UO.IsDead](DE-UO-Commands-16#entry-api-uo-isdead) — Überprüft den Tod eines Charakters.
- [UO.IsFemale](DE-UO-Commands-16#entry-api-uo-isfemale) — Überprüft das weibliche Geschlechtsattribut mobile.
- [UO.IsFlying](DE-UO-Commands-16#entry-api-uo-isflying) — Überprüft, ob der Charakter gerade fliegt.
- [UO.IsFrozen](DE-UO-Commands-16#entry-api-uo-isfrozen) — Überprüft die dem Client bekannte Lähmungsflagge des Charakters.
- [UO.IsGump](DE-UO-Commands-16#entry-api-uo-isgump) — Überprüft, ob mindestens ein aktiver Server-Gump vorhanden ist.
- [UO.IsGumpCanBeClosed](DE-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) — Überprüft, ob das lokale Schließen des Server-Gumps mit der rechten Maustaste zulässig ist.
- [UO.IsHidden](DE-UO-Commands-16#entry-api-uo-ishidden) — Testet die Tarnung des Charakters.
- [UO.IsHouse](DE-UO-Commands-17#entry-api-uo-ishouse) — Überprüft das Multi-Flag für ein geladenes Objekt: ein Haus, ein Schiff oder eine andere Struktur mit mehreren Kacheln.
- [UO.IsMineTile](DE-UO-Commands-17#entry-api-uo-isminetile) — Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.
- [UO.IsMovable](DE-UO-Commands-17#entry-api-uo-ismovable) — Überprüft lokale Anzeichen der Tragbarkeit eines bekannten Artikels mithilfe der klassischen UO-Auswahlregeln.
- [UO.IsMoving](DE-UO-Commands-17#entry-api-uo-ismoving) — Liest die aktuelle Bewegung der Spielfigur auf der Client-Karte.
- [UO.IsNPC](DE-UO-Commands-17#entry-api-uo-isnpc-explicit) — Prüft, ob die ID zu einer geladenen Figur gehört. Spieler zählen mit.
- [UO.IsNpc](DE-UO-Commands-17#entry-api-uo-isnpc) — Prüft, ob eine Figur geladen ist. Spieler zählen mit. Ohne Argumente wird die eigene Figur geprüft.
- [UO.IsObjectExists](DE-UO-Commands-17#entry-api-uo-isobjectexists) — Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.
- [UO.IsOnline](DE-UO-Commands-17#entry-api-uo-isonline) — Überprüft, ob sich die aktuelle Sitzung in der Spielwelt befindet und ob ihre Spielverbindung geöffnet ist. Verwenden Sie es vor einer Charakteraktion oder während Sie auf den Eintritt warten.
- [UO.IsParalysed](DE-UO-Commands-17#entry-api-uo-isparalysed) — Überprüft die dem Client bekannte Lähmungsflagge des Charakters.
- [UO.IsParalyzed](DE-UO-Commands-17#entry-api-uo-isparalyzed) — Überprüft die dem Client bekannte Lähmungsflagge des Charakters.
- [UO.IsPoisoned](DE-UO-Commands-17#entry-api-uo-ispoisoned) — Überprüft die Vergiftung des Charakters.
- [UO.IsRunning](DE-UO-Commands-17#entry-api-uo-isrunning) — Überprüft die Laufflagge in der letzten bekannten Richtung mobile.
- [UO.IsTrade](DE-UO-Commands-17#entry-api-uo-istrade) — Prüft, ob ein sicheres Austauschfenster geöffnet ist.
- [UO.IsTreeTile](DE-UO-Commands-17#entry-api-uo-istreetile) — Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.
- [UO.IsWaitTargetActive](DE-UO-Commands-17#entry-api-uo-iswaittargetactive) — Prüft, ob vorbereitete Antworten in der Zielwarteschlange verbleiben.
- [UO.IsWarMode](DE-UO-Commands-17#entry-api-uo-iswarmode) — Überprüft die Kampfhaltung mobile.
- [UO.IsWaterTile](DE-UO-Commands-17#entry-api-uo-iswatertile) — Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.
- [UO.IsWorldCellPassable](DE-UO-Commands-17#entry-api-uo-isworldcellpassable) — Überprüft einen Übergang zu einer angrenzenden Weltzelle und gibt die passable Flagge zusammen mit der Höhe zurück.
- [UO.IsYellowHits](DE-UO-Commands-17#entry-api-uo-isyellowhits) — Überprüft die gelbe Gesundheitsbalkenflagge mobile.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](DE-UO-Commands-17#entry-api-uo-journal) — Liest den Text einer Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Zeile* aus.
- [UO.JournalColor](DE-UO-Commands-17#entry-api-uo-journalcolor) — Liest das hue-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
- [UO.JournalSerial](DE-UO-Commands-17#entry-api-uo-journalserial) — Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
- [UO.JournalTimer](DE-UO-Commands-17#entry-api-uo-journaltimer) — Liest das Zeitstempelfeld einer Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](DE-UO-Commands-17#entry-api-uo-keepgumpopen) — Spielfenster geöffnet halten.
- [UO.KeyPress](DE-UO-Commands-17#entry-api-uo-keypress) — Synthetisiert einen oder mehrere virtuelle Tastendrücke.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](DE-API-UO-LastAttack) — Liest serial des letzten Angriffsziels.
- [UO.LastContainer](DE-API-UO-LastContainer) — Liest serial des letzten Containers.
- [UO.LastGump](DE-UO-Commands-17#entry-api-uo-lastgump) — Liest ein Feld des ausgewählten Server-Gumps. Verwendet das von diesem Skript ausgewählte Fenster oder das letzte Element der aktuellen Liste.
- [UO.LastJournalMessage](DE-UO-Commands-17#entry-api-uo-lastjournalmessage) — Liest den Text des neuesten lokalen Protokolleintrags.
- [UO.LastMessage](DE-UO-Commands-18#entry-api-uo-lastmessage) — Liest den Text des neuesten lokalen Protokolleintrags.
- [UO.LastObject](DE-API-UO-LastObject) — Liest serial des zuletzt verwendeten Objekts.
- [UO.LastStatus](DE-UO-Commands-18#entry-api-uo-laststatus) — Gibt serial des letzten Objekts zurück, für das der Client den Status akzeptiert hat.
- [UO.LastStatusX](DE-UO-Commands-18#entry-api-uo-laststatusx) — Gibt die gespeicherte X-Koordinate des zuletzt akzeptierten Statusobjekts zurück.
- [UO.LastStatusY](DE-UO-Commands-18#entry-api-uo-laststatusy) — Gibt die gespeicherte Y-Koordinate des zuletzt akzeptierten Statusobjekts zurück.
- [UO.LastStepQUsedDoor](DE-UO-Commands-18#entry-api-uo-laststepquseddoor) — Liest oder ändert manuell das Flag für den Türöffnungsversuch des letzten StepQ-Befehls.
- [UO.LastTarget](DE-UO-Commands-18#entry-api-uo-lasttarget) — Liest serial des zuletzt gespeicherten Zielobjekts.
- [UO.LastTargetX](DE-UO-Commands-18#entry-api-uo-lasttargetx) — Liest die X-Koordinate, die bei der letzten Auswahl des Ziels gespeichert wurde.
- [UO.LastTargetY](DE-UO-Commands-18#entry-api-uo-lasttargety) — Liest die Y-Koordinate, die bei der letzten Auswahl des Ziels gespeichert wurde.
- [UO.LastTile](DE-UO-Commands-18#entry-api-uo-lasttile) — Liest das zuletzt gespeicherte Kachelziel.
- [UO.Launch](DE-UO-Commands-18#entry-api-uo-launch) — Startet ein externes Programm oder öffnet ein Dokument über Windows.
- [UO.LClick](DE-UO-Commands-17#entry-api-uo-lclick) — Synthetisiert einen einzelnen Mausklick: linke Taste.
- [UO.LDblClick](DE-UO-Commands-17#entry-api-uo-ldblclick) — Synthetisiert einen doppelten Mausklick: linke Taste.
- [UO.Life](DE-UO-Commands-18#entry-api-uo-life) — Liest den aktuellen Zustand aus dem lokalen Modell.
- [UO.Light](DE-UO-Commands-18#entry-api-uo-light) — Legt lokal die Gesamtbeleuchtung des Clients fest.
- [UO.LimitMove](DE-API-UO-LimitMove) — UO.LimitMove() liefert die maximale Entfernung zum Ziel in Feldern.
- [UO.LineCount](DE-UO-Commands-18#entry-api-uo-linecount) — Liest die Anzahl der übereinstimmenden Zeilen aus der letzten Suche.
- [UO.LineID](DE-UO-Commands-18#entry-api-uo-lineid) — Gibt den numerischen serial des Autors des ausgewählten Journaleintrags zurück.
- [UO.LineIndex](DE-UO-Commands-18#entry-api-uo-lineindex) — Gibt den aktuellen Index des ausgewählten Eintrags zurück, sofern dieser noch im Protokoll gespeichert ist.
- [UO.LineMsgType](DE-UO-Commands-18#entry-api-uo-linemsgtype) — Gibt den Netzwerknachrichtentyp des ausgewählten Protokolleintrags zurück.
- [UO.LineName](DE-UO-Commands-18#entry-api-uo-linename) — Gibt den Autorennamen des ausgewählten Journaleintrags zurück.
- [UO.LineTextColor](DE-UO-Commands-18#entry-api-uo-linetextcolor) — Gibt die numerische Farbe des ausgewählten Protokolleintrags zurück.
- [UO.LineTextFont](DE-UO-Commands-18#entry-api-uo-linetextfont) — Gibt die Schriftart des ausgewählten Protokolleintrags zurück.
- [UO.LineTime](DE-UO-Commands-18#entry-api-uo-linetime) — Gibt den Kalenderzeitstempel des ausgewählten Protokolleintrags zurück.
- [UO.LineType](DE-UO-Commands-18#entry-api-uo-linetype) — Gibt die Textkategorie des ausgewählten Protokolleintrags zurück.
- [UO.LoadHotkeys](DE-UO-Commands-18#entry-api-uo-loadhotkeys) — Lädt gespeicherte Makros und Hotkeys.
- [UO.LOSOptions](DE-UO-Commands-17#entry-api-uo-losoptions) — Liest oder speichert die lokale Parametermaske LOS Laufzeit.
- [UO.LowJournal](DE-UO-Commands-18#entry-api-uo-lowjournal) — Gibt den minimal verfügbaren Protokollindex zurück.
- [UO.Luck](DE-UO-Commands-18#entry-api-uo-luck) — Liest den Statuszähler deines Charakters: Glückspunkte.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](DE-UO-Commands-18#entry-api-uo-makefakeitem) — Erstellt oder ändert nur ein lokales Clientelement.
- [UO.Mana](DE-UO-Commands-18#entry-api-uo-mana) — Liest das aktuelle Mana aus dem lokalen Modell.
- [UO.MassMove](DE-UO-Commands-19#entry-api-uo-massmove) — Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs.
- [UO.MassPriceMove](DE-UO-Commands-19#entry-api-uo-masspricemove) — Ermöglicht die Massenübertragung von Artikeln eines TYPE mit automatischer Preisauszeichnung im Bestand Ihres Lieferanten.
- [UO.MaxHP](DE-UO-Commands-19#entry-api-uo-maxhp) — Liest den maximalen Zustand aus dem lokalen Modell.
- [UO.MaxLife](DE-UO-Commands-19#entry-api-uo-maxlife) — Liest den maximalen Zustand aus dem lokalen Modell.
- [UO.MaxMana](DE-UO-Commands-19#entry-api-uo-maxmana) — Liest maximales Mana vom lokalen Modell.
- [UO.MaxStam](DE-UO-Commands-19#entry-api-uo-maxstam) — Liest die maximale Ausdauer aus dem lokalen Modell.
- [UO.MaxStamina](DE-UO-Commands-19#entry-api-uo-maxstamina) — Liest die maximale Ausdauer aus dem lokalen Modell.
- [UO.MaxWeight](DE-UO-Commands-19#entry-api-uo-maxweight) — Liest den Statuszähler deines Charakters: maximales Gewicht in Steinen.
- [UO.MenuHookPresent](DE-UO-Commands-19#entry-api-uo-menuhookpresent) — `UO.MenuHookPresent()` entfernt abgelaufene Registrierungen und liefert `1`, wenn der Client eine aktive Regel eines beliebigen Besitzers besitzt, sonst `0`.
- [UO.MenuPresent](DE-UO-Commands-19#entry-api-uo-menupresent) — MenuPresent ruft direkt WaitingMenu auf.
- [UO.Messenger](DE-UO-Commands-19#entry-api-uo-messenger) — Erstellt ein Objekt für Textbenachrichtigungen und den Empfang von Telegram-, Discord- oder Viber-Nachrichten.
- [UO.MFGI](DE-UO-Commands-18#entry-api-uo-mfgi) — Druckt die aktuelle Liste der Suchergebnisse.
- [UO.MobileCanBeRenamed](DE-UO-Commands-19#entry-api-uo-mobilecanberenamed) — Überprüft das bekannte Zeichen des Clients für die Fähigkeit, mobile umzubenennen.
- [UO.Morph](DE-UO-Commands-19#entry-api-uo-morph) — Ändert lokal den graphic des aktuellen Zeichens.
- [UO.Mount](DE-API-UO-Mount) — Mount und Dismount senden die Objektbenutzung ohne manuellen Doppelklick oder Angriff im Kampfmodus. int ist die aktuelle serial des Gegenstands auf Layer Mount, kein Erfolgsflag.
- [UO.Move](DE-API-UO-Move) — Liest die aktuelle Bewegung der Spielfigur auf der Client-Karte.
- [UO.moveBetweenTwoCorners](DE-UO-Commands-27#entry-api-uo-movebetweentwocorners) — Diagonale Auflösung mit zwei blockierten Seitenquadraten.
- [UO.MoveBoat](DE-UO-Commands-19#entry-api-uo-moveboat) — Fordert die Richtung und Geschwindigkeit des Bootes an.
- [UO.moveCheckStamina](DE-UO-Commands-27#entry-api-uo-movecheckstamina) — minimale Bewegungsausdauer dieser Ausführung.
- [UO.moveExitOnDisconnect](DE-API-UO-moveExitOnDisconnect) — Stoppen/verweigern Sie die Bewegung, wenn die Verbindung getrennt wird.
- [UO.moveHeuristicMult](DE-UO-Commands-27#entry-api-uo-moveheuristicmult) — Heuristischer Pathfinder-Multiplikator in Prozent.
- [UO.moveHiddenObstacleRadius](DE-API-UO-moveHiddenObstacleRadius) — Liest oder setzt den Umgehungsradius für unsichtbare Hindernisse im aktuellen Lauf. Anfangswert sind 10 Felder.
- [UO.MoveItem](DE-UO-Commands-19#entry-api-uo-moveitem) — Transportiert einen bestimmten Gegenstand/Stapel durch serial: gefangen und in einen Behälter oder auf den Boden fallen gelassen.
- [UO.MoveItems](DE-UO-Commands-19#entry-api-uo-moveitems) — Überträgt alle geeigneten Gegenstände direkt von einem Behälter in einen anderen oder auf den Boden.
- [UO.MoveOff](DE-UO-Commands-19#entry-api-uo-moveoff) — Ändert das Flag MoveEnabled im Laufzeitzustand. Dies ist keine universelle Zeichensperre: MoveXYZ, Step und die Maus werden nicht von diesem Flag gesteuert.
- [UO.MoveOn](DE-UO-Commands-19#entry-api-uo-moveon) — Ändert das Flag MoveEnabled im Laufzeitzustand. Dies ist keine universelle Zeichensperre: MoveXYZ, Step und die Maus werden nicht von diesem Flag gesteuert.
- [UO.moveOpenDoor](DE-UO-Commands-27#entry-api-uo-moveopendoor) — Versuche, Türen in Fahrtrichtung zu öffnen.
- [UO.MoverStop](DE-UO-Commands-19#entry-api-uo-moverstop) — Stoppt die automatische Route von Pathfinder.
- [UO.moveThroughCorner](DE-UO-Commands-27#entry-api-uo-movethroughcorner) — Auflösung der Diagonale zwischen Zellen, wobei eine Seitenzelle blockiert ist.
- [UO.moveThroughNPC](DE-UO-Commands-27#entry-api-uo-movethroughnpc) — Versuche zulassen, Zeichen durchzugehen.
- [UO.moveTurnCost](DE-UO-Commands-27#entry-api-uo-moveturncost) — Zusätzliche Kosten für Richtungswechsel bei der Wegfindung.
- [UO.MoveXY](DE-API-UO-MoveXY) — Verschiebt das Zeichen mit fünf erforderlichen Parametern nach X/Y und wartet auf das Ergebnis.
- [UO.MoveXYZ](DE-API-UO-MoveXYZ) — Verschiebt den Charakter an einen Punkt in der Welt mit separaten horizontalen und vertikalen Toleranzen.
- [UO.Moving](DE-UO-Commands-19#entry-api-uo-moving) — Liest die aktuelle Bewegung der Spielfigur auf der Client-Karte.
- [UO.Msg](DE-UO-Commands-19#entry-api-uo-msg) — Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="uo-letter-n"></a>

## N

- [UO.Name](DE-UO-Commands-19#entry-api-uo-name) — Liest den Namen des Charakters.
- [UO.Notoriety](DE-UO-Commands-19#entry-api-uo-notoriety) — Liest den Ruf des Charakters aus dem Clientmodell.
- [UO.NumGumpButton](DE-UO-Commands-19#entry-api-uo-numgumpbutton) — Aktiviert eine vorhandene Server-Gump-Schaltfläche basierend auf dem strengen Fensterindex und der genauen ButtonID.
- [UO.NumGumpCheckBox](DE-UO-Commands-20#entry-api-uo-numgumpcheckbox) — Legt den Status des Flags im Server anhand des Index fest.
- [UO.NumGumpRadiobutton](DE-UO-Commands-20#entry-api-uo-numgumpradiobutton) — Legt den Status eines Optionsfelds in einem Server anhand des Index fest.
- [UO.NumGumpTextEntry](DE-UO-Commands-20#entry-api-uo-numgumptextentry) — Legt den Text des Eingabefelds im Server nach Index fest.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](DE-UO-Commands-20#entry-api-uo-objatlayer) — Findet einen Gegenstand auf der angegebenen Ebene der Ausrüstung Ihres eigenen Charakters.
- [UO.ObjAtLayerEx](DE-UO-Commands-20#entry-api-uo-objatlayerex) — Liest ein Element/Container in der angegebenen Ebene für das angegebene geladene Zeichen.
- [UO.ObstacleLookAhead](DE-UO-Commands-20#entry-api-uo-obstaclelookahead) — Ohne Argument lesen; mit einem Argument ändern — Vorausschau auf dem Weg.
- [UO.ObstacleScanDistance](DE-UO-Commands-20#entry-api-uo-obstaclescandistance) — Ohne Argument lesen; mit einem Argument ändern — seitliches Umgehungsbudget.
- [UO.Online](DE-UO-Commands-20#entry-api-uo-online) — Überprüft, ob sich die aktuelle Sitzung in der Spielwelt befindet und ob ihre Spielverbindung geöffnet ist. Verwenden Sie es vor einer Charakteraktion oder während Sie auf den Eintritt warten.
- [UO.OpenContainer](DE-API-UO-OpenContainer) — Anfragen zum Öffnen eines Containers.
- [UO.OpenDoor](DE-UO-Commands-20#entry-api-uo-opendoor) — Fordert an, dass die Tür für den Charakter geöffnet wird.
- [UO.OpenIDE](DE-API-UO-OpenIDE) — Bridge.OpenIDE bereitet den angeforderten Pfad vor, dann ruft Invoke BadNewbieScriptEditorGump.Open(_world,requested) auf. Das Skript aus der Datei wird nicht vom OpenIDE-Befehl ausgeführt.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](DE-UO-Commands-20#entry-api-uo-paralyzed) — Überprüft die dem Client bekannte Lähmungsflagge des Charakters.
- [UO.PartyAcceptInvite](DE-UO-Commands-20#entry-api-uo-partyacceptinvite) — Akzeptiert die gespeicherte Einladung zur Gruppe.
- [UO.PartyCanLootMe](DE-UO-Commands-20#entry-api-uo-partycanlootme) — Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.
- [UO.PartyDeclineInvite](DE-UO-Commands-20#entry-api-uo-partydeclineinvite) — Lehnt eine gespeicherte Gruppeneinladung ab.
- [UO.PartyLeave](DE-UO-Commands-20#entry-api-uo-partyleave) — Fordert den aktuellen Charakter auf, die Gruppe zu verlassen.
- [UO.PartyMembersList](DE-UO-Commands-20#entry-api-uo-partymemberslist) — Bridge filtert nicht leere Party.Members-Einträge heraus und speichert sie serial in Listenreihenfolge.
- [UO.PartyPrivateMessageTo](DE-UO-Commands-20#entry-api-uo-partyprivatemessageto) — Sendet eine private Nachricht an ein Gruppenmitglied.
- [UO.PartySay](DE-UO-Commands-20#entry-api-uo-partysay) — Sendet eine Nachricht an die gesamte Gruppe.
- [UO.PauseResumeScript](DE-API-UO-PauseResumeScript) — Schaltet die manuelle Pause eines aktiven Laufs um. Verwenden Sie diese Option, um das Mining oder einen anderen Vorgang vorübergehend anzuhalten, ohne den aktuellen Fortschritt zu verlieren.
- [UO.PauseScriptsOnDisconnect](DE-API-UO-PauseScriptsOnDisconnect) — Ohne Argument lesen; mit einem Argument ändern — Pause bei Verbindungsverlust.
- [UO.PetsCurrent](DE-UO-Commands-20#entry-api-uo-petscurrent) — Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat.
- [UO.PetsMax](DE-UO-Commands-20#entry-api-uo-petsmax) — Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat.
- [UO.PhysicalResist](DE-UO-Commands-20#entry-api-uo-physicalresist) — Liest das Widerstandsfeld des aktuellen Charakters: physische Rüstung/Widerstand.
- [UO.Picking](DE-UO-Commands-20#entry-api-uo-picking) — Überprüft, ob der Cursor des Kunden mit einem abgeholten Artikel belegt ist.
- [UO.PlayWav](DE-UO-Commands-20#entry-api-uo-playwav) — Spielt eine lokale Audiodatei ab.
- [UO.Poison](DE-UO-Commands-20#entry-api-uo-poison) — Verwendet bei Bedarf die Fertigkeit „Vergiftung“ auf ein bestimmtes Ziel.
- [UO.Poisoned](DE-UO-Commands-20#entry-api-uo-poisoned) — Überprüft die Vergiftung des Charakters.
- [UO.PoisonResist](DE-UO-Commands-20#entry-api-uo-poisonresist) — Liest das Widerstandsfeld des aktuellen Charakters: Gift.
- [UO.PredictedDirection](DE-UO-Commands-20#entry-api-uo-predicteddirection) — Liest die vorhergesagte Richtungsseite nach den bereits in der Warteschlange befindlichen Schritten des Charakters.
- [UO.PredictedX](DE-UO-Commands-20#entry-api-uo-predictedx) — Liest die vorhergesagte X-Koordinate nach den bereits in der Warteschlange befindlichen Schritten des Charakters.
- [UO.PredictedY](DE-UO-Commands-20#entry-api-uo-predictedy) — Liest die vorhergesagte Y-Koordinate nach den bereits in der Warteschlange befindlichen Schritten des Charakters.
- [UO.PredictedZ](DE-UO-Commands-20#entry-api-uo-predictedz) — Liest die vorhergesagte Z-Höhe nach den bereits in der Warteschlange befindlichen Schritten des Charakters.
- [UO.Press](DE-UO-Commands-20#entry-api-uo-press) — Synthetisiert einen oder mehrere virtuelle Tastendrücke.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) — Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.
- [UO.PrivateGetTile](DE-UO-Commands-21#entry-api-uo-privategettile) — Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.
- [UO.ProfileName](DE-API-UO-ProfileName) — Liest den Namen des aktuellen Profils.
- [UO.ProfileShardName](DE-API-UO-ProfileShardName) — Liest den Shard-Namen.
- [UO.ProxyIP](DE-UO-Commands-21#entry-api-uo-proxyip) — Liest die Proxy-Adresse des aktuellen Profils, um die ausgewählte Route vor der Verbindung zu überprüfen.
- [UO.ProxyPort](DE-UO-Commands-21#entry-api-uo-proxyport) — Liest den Proxy-Port des aktuellen Profils, um das Adresse/Port-Paar zu überprüfen.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](DE-UO-Commands-21#entry-api-uo-questrequest) — Fordert das Server-Task-Menü an.

<a name="uo-letter-r"></a>

## R

- [UO.Race](DE-UO-Commands-21#entry-api-uo-race) — Liest die Rasse des Charakters aus dem Clientmodell.
- [UO.Random](DE-UO-Commands-21#entry-api-uo-random) — Gibt eine zufällige Ganzzahl zurück. Die neue Form UO.Random(min, max) wählt die Zahl VON min BIS max. einschließlich aus.
- [UO.RClick](DE-UO-Commands-21#entry-api-uo-rclick) — Synthetisiert einen einzelnen Mausklick: rechte Maustaste.
- [UO.RDblClick](DE-UO-Commands-21#entry-api-uo-rdblclick) — Synthetisiert einen doppelten Mausklick: rechte Maustaste.
- [UO.ReadStaticsXY](DE-UO-Commands-21#entry-api-uo-readstaticsxy) — Liest flache statische Datensätze der aktuellen Karte in der Zelle.
- [UO.ReceiveObjectName](DE-UO-Commands-21#entry-api-uo-receiveobjectname) — Fordert den Namen eines Objekts mit einer Einzelklick-Anfrage an.
- [UO.RemoveEarrings](DE-UO-Commands-21#entry-api-uo-removeearrings) — Fordert die Entfernung eines Elements aus der Ohrschicht an.
- [UO.RemoveFigure](DE-UO-Commands-21#entry-api-uo-removefigure) — Löscht eine lokale Kartenfigur anhand ihres ID.
- [UO.RemoveFromParty](DE-UO-Commands-21#entry-api-uo-removefromparty) — Fordert die Entfernung eines Gruppenmitglieds durch serial an.
- [UO.RemoveHat](DE-UO-Commands-21#entry-api-uo-removehat) — Fordert die Entfernung eines Elements aus der Hat-Ebene an.
- [UO.RemoveNeckless](DE-UO-Commands-21#entry-api-uo-removeneckless) — Fordert an, dass ein Element aus der Halsebene entfernt wird.
- [UO.RemoveRing](DE-UO-Commands-21#entry-api-uo-removering) — Fordert die Entfernung eines Elements aus der Ringebene an.
- [UO.RemoveUserStatic](DE-UO-Commands-21#entry-api-uo-removeuserstatic) — Löscht den statischen Benutzerdatensatz unter ID.
- [UO.Rename](DE-UO-Commands-21#entry-api-uo-rename) — Fordert eine Änderung des Charakter-/Haustiernamens an.
- [UO.RenameMobile](DE-UO-Commands-21#entry-api-uo-renamemobile) — Fordert eine Änderung des Charakter-/Haustiernamens an.
- [UO.ReqProfile](DE-UO-Commands-21#entry-api-uo-reqprofile) — Druckt den bekannten Profiltext des Charakters.
- [UO.RequestContextMenu](DE-UO-Commands-21#entry-api-uo-requestcontextmenu) — Fordert das Kontextmenü des Objekts an.
- [UO.RequestStats](DE-UO-Commands-21#entry-api-uo-requeststats) — Fordert den Status des Charakters mit serial an.
- [UO.ReqVirtuesGump](DE-UO-Commands-21#entry-api-uo-reqvirtuesgump) — Fordert das Tugendfenster eines Charakters an.
- [UO.Resend](DE-API-UO-Resend) — Sendet eine Anfrage zur Neusynchronisierung der Welt.
- [UO.ResetProfile](DE-UO-Commands-21#entry-api-uo-resetprofile) — Setzt das aktive Profil auf die Standardwerte zurück.
- [UO.ResistCold](DE-UO-Commands-21#entry-api-uo-resistcold) — Liest das Widerstandsfeld des aktuellen Charakters: kalt.
- [UO.ResistEnergy](DE-UO-Commands-21#entry-api-uo-resistenergy) — Liest das Widerstandsfeld des aktuellen Charakters: Energie.
- [UO.ResistFire](DE-UO-Commands-21#entry-api-uo-resistfire) — Liest das Widerstandsfeld des aktuellen Charakters: Feuer.
- [UO.ResistPhysical](DE-UO-Commands-21#entry-api-uo-resistphysical) — Liest das Widerstandsfeld des aktuellen Charakters: physische Rüstung/Widerstand.
- [UO.ResistPoison](DE-UO-Commands-21#entry-api-uo-resistpoison) — Liest das Widerstandsfeld des aktuellen Charakters: Gift.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](DE-UO-Commands-21#entry-api-uo-salute) — Fordert eine Begrüßungsanimation an.
- [UO.SaveConfig](DE-UO-Commands-21#entry-api-uo-saveconfig) — Speichert das aktuelle ClassicUO-Profil.
- [UO.SaveHotkeys](DE-UO-Commands-21#entry-api-uo-savehotkeys) — Speichert Makros und Hotkeys.
- [UO.Say](DE-UO-Commands-21#entry-api-uo-say) — Sendet die normale Sprache des Charakters an den Server: zum Beispiel eine Adresse an einen Bankier oder einen Befehl an ein Haustier.
- [UO.SayU](DE-UO-Commands-22#entry-api-uo-sayu) — Sendet die normale Sprache des Charakters an den Server: zum Beispiel eine Adresse an einen Bankier oder einen Befehl an ein Haustier.
- [UO.ScanInt](DE-UO-Commands-22#entry-api-uo-scanint) — Sucht die erste vorzeichenbehaftete double/Hex-Zahl in der Zeichenfolge, beginnend an der Position.
- [UO.SelectGump](DE-UO-Commands-22#entry-api-uo-selectgump) — Wählt einen vorhandenen Server-Gump für nachfolgende Aufrufe aus.
- [UO.SelectIgnoreList](DE-UO-Commands-22#entry-api-uo-selectignorelist) — Schaltet den aktiven benannten Suchfilter um.
- [UO.Self](DE-UO-Commands-22#entry-api-uo-self) — Gibt ID des aktuellen Zeichens zurück.
- [UO.Sell](DE-UO-Commands-22#entry-api-uo-sell) — Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung.
- [UO.SendGumpSelect](DE-UO-Commands-22#entry-api-uo-sendgumpselect) — Sendet die ButtonID für den ausgewählten Server-Gump.
- [UO.SendShopReply](DE-UO-Commands-22#entry-api-uo-sendshopreply) — Sendet die Produktauswahl an das letzte aktive Angebot des NPC-Verkäufers. Die Richtung der Transaktion wird durch das Angebot bestimmt: Kauf von NPC oder Verkauf an ihn.
- [UO.ServerPrint](DE-UO-Commands-22#entry-api-uo-serverprint) — Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.
- [UO.Set](DE-UO-Commands-22#entry-api-uo-set) — Ändert eine von drei Legacy-Einstellungen.
- [UO.SetARExtParams](DE-UO-Commands-22#entry-api-uo-setarextparams) — Gibt einen Server aus der Liste der Shards und ein Zeichen für die spätere Anmeldung an. Nützlich, wenn das Skript von einem bestimmten Charakter desselben Kontos erneut verbunden werden muss.
- [UO.SetArm](DE-UO-Commands-22#entry-api-uo-setarm) — Merkt sich die aktuelle Waffe und den aktuellen Schild in einem benannten Set.
- [UO.SetARStatus](DE-UO-Commands-22#entry-api-uo-setarstatus) — Aktiviert oder deaktiviert die automatische Wiederverbindung.
- [UO.SetAutoBuyDelay](DE-UO-Commands-22#entry-api-uo-setautobuydelay) — Verzögerung automatischer Käufe.
- [UO.SetAutoSellDelay](DE-UO-Commands-22#entry-api-uo-setautoselldelay) — Verzögerung automatischer Verkäufe.
- [UO.SetBadLocation](DE-UO-Commands-22#entry-api-uo-setbadlocation) — Fügt X/Y zur Liste der verbotenen Zellen für die folgenden Routen MoveXY, MoveXYZ hinzu und fordert GetPathArray/GetPathArray3D an.
- [UO.SetBadObject](DE-UO-Commands-22#entry-api-uo-setbadobject) — Schließt die folgenden Routen aus und fragt die Pfade von Zellen um geladene Weltobjekte ab, die von graphic und hue ausgewählt wurden.
- [UO.SetCatchBag](DE-UO-Commands-22#entry-api-uo-setcatchbag) — Wählt den Zielbehälter für Gegenstände, die `Grab` verschiebt.
- [UO.SetClassMask](DE-UO-Commands-22#entry-api-uo-setclassmask) — Erstellt oder ersetzt eine benutzerdefinierte Geräteklasse für classMask in UO.AttackNearest.
- [UO.SetContextMenuHook](DE-UO-Commands-22#entry-api-uo-setcontextmenuhook) — Registriert eine einmalige Auswahl eines Kontextmenüelements.
- [UO.SetDefault](DE-UO-Commands-22#entry-api-uo-setdefault) — Speichert den benannten Alias ​​serial im Laufzeitzustand.
- [UO.SetDress](DE-UO-Commands-22#entry-api-uo-setdress) — Merkt sich die aktuell getragene Kleidung und Rüstung zur späteren Wiederherstellung.
- [UO.SetDressSpeed](DE-UO-Commands-22#entry-api-uo-setdressspeed) — Legt eine Pause zwischen Aufforderungen zum Umziehen fest.
- [UO.SetEasyUO](DE-UO-Commands-22#entry-api-uo-seteasyuo) — Schreibt einen Zeichenfolgenwert in die Windows-Registrierung EasyUO.
- [UO.SetEvent](DE-UO-Commands-22#entry-api-uo-setevent) — Aktiviert oder deaktiviert die Überwachung von Änderungen im Zustand des Charakters und ermöglicht Ihnen die Auswahl einer einmaligen oder sich wiederholenden Reaktion.
- [UO.SetEventProc](DE-UO-Commands-22#entry-api-uo-seteventproc) — Bezeichnet eine Prozedur, die der Client ausführt, wenn sich ein beobachteter Zustand ändert: zum Beispiel wenn Gesundheit verloren geht, Mana sich ändert oder ein neues mobile erscheint.
- [UO.SetGlobal](DE-API-UO-SetGlobal) — Speichert einen Textwert unter einem Schlüssel für Skripte und Profile.
- [UO.SetGlobalShared](DE-API-UO-SetGlobalShared) — Speichert einen Textwert unter einem Schlüssel für Skripte und Profile.
- [UO.SetGump](DE-UO-Commands-23#entry-api-uo-setgump) — Ändert das Feld eines vorhandenen Server-Gumps.
- [UO.SetJournalLine](DE-UO-Commands-23#entry-api-uo-setjournalline) — Ändert den Text einer Zeile; Ein separates Formular mit einem Argument gibt die Untergrenze der Suche an.
- [UO.SetMulPath](DE-UO-Commands-23#entry-api-uo-setmulpath) — Speichert die Pfadzeichenfolge mulPath zur Laufzeit.
- [UO.SetPauseScriptOnDisconnectStatus](DE-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus) — Ändert die Trennungs-Pausenrichtlinie des aktuellen C#-Ausführungseigentümers.
- [UO.SetRec](DE-UO-Commands-23#entry-api-uo-setrec) — Bereitet die Aufzeichnung des nächsten Legacy-Befehls UO vor.
- [UO.SetReceivingContainer](DE-UO-Commands-23#entry-api-uo-setreceivingcontainer) — Legt den Empfangsbehälter für den zukünftigen Grab fest.
- [UO.SetRunMountTimer](DE-UO-Commands-23#entry-api-uo-setrunmounttimer) — Legt das Schrittintervall für das Laufen zu Pferd fest.
- [UO.SetRunUnmountTimer](DE-UO-Commands-23#entry-api-uo-setrununmounttimer) — Legt das Gehschrittintervall fest. Verwenden Sie diese Funktion, um absichtlich zu verlangsamen oder zur Standardgeschwindigkeit zurückzukehren.
- [UO.SetScriptName](DE-UO-Commands-23#entry-api-uo-setscriptname) — Ändert den Anzeigenamen eines aktiven Laufs. Hilft bei der Unterscheidung zwischen laufenden Aufgaben in der Liste und über GetScriptName.
- [UO.SetSeason](DE-UO-Commands-23#entry-api-uo-setseason) — Ändert lokal die angezeigte Jahreszeit.
- [UO.SetShowZ](DE-UO-Commands-23#entry-api-uo-setshowz) — Ändert das lokale Flag showZ zur Laufzeit.
- [UO.SetSilentMode](DE-UO-Commands-23#entry-api-uo-setsilentmode) — Ändert das lokale Flag SilentMode zur Laufzeit.
- [UO.SetSkillLockState](DE-UO-Commands-23#entry-api-uo-setskilllockstate) — Fordert eine Änderung des Skill-Modus an.
- [UO.SetStatLockState](DE-UO-Commands-23#entry-api-uo-setstatlockstate) — Fordert eine Änderung des charakteristischen Modus an.
- [UO.SetStatState](DE-UO-Commands-23#entry-api-uo-setstatstate) — Fordert eine Änderung des charakteristischen Modus an.
- [UO.SetWalkMountTimer](DE-UO-Commands-23#entry-api-uo-setwalkmounttimer) — Legt das Schrittintervall für das Gehen zu Pferd fest.
- [UO.SetWalkUnmountTimer](DE-UO-Commands-23#entry-api-uo-setwalkunmounttimer) — Legt das Gehschrittintervall fest. Verwenden Sie diese Funktion, um absichtlich zu verlangsamen oder zur Standardgeschwindigkeit zurückzukehren.
- [UO.SetWarMode](DE-UO-Commands-23#entry-api-uo-setwarmode) — Fordert den Kampf- oder Friedensmodus des Charakters an.
- [UO.Sex](DE-UO-Commands-23#entry-api-uo-sex) — Liest den Geschlechts- und Rassencode aus dem Clientmodell.
- [UO.ShardName](DE-API-UO-ShardName) — Liest den Shard-Namen.
- [UO.ShardPath](DE-API-UO-ShardPath) — Liest den Pfad des aktuellen Profils.
- [UO.Shop](DE-UO-Commands-23#entry-api-uo-shop) — Druckt eine lokale Liste der Handelslinien.
- [UO.ShowJournal](DE-UO-Commands-23#entry-api-uo-showjournal) — Öffnet ein lokales Client-Protokollfenster.
- [UO.ShutdownWindows](DE-UO-Commands-23#entry-api-uo-shutdownwindows) — Lehnt immer den Versuch ab, Windows über ein Skript herunterzufahren.
- [UO.SingleProcedureExecution](DE-API-UO-SingleProcedureExecution) — Ohne Argument lesen; mit einem Argument ändern — Zulassung einer einzigen Prozedur.
- [UO.SingleProcedurePerFile](DE-API-UO-SingleProcedurePerFile) — Ohne Argument lesen; mit einem Argument ändern — Prozeduren derselben Datei nacheinander ausführen.
- [UO.SkillLockState](DE-UO-Commands-23#entry-api-uo-skilllockstate) — Fordert eine Änderung des Skill-Modus an.
- [UO.SkillVal](DE-UO-Commands-23#entry-api-uo-skillval) — Liest den Legacy-Wert einer Fertigkeit oder ihren Modus/Wachstum.
- [UO.Snap](DE-UO-Commands-23#entry-api-uo-snap) — Speichert einen Schnappschuss des Grafikfensters des Clients.
- [UO.Snoop](DE-UO-Commands-23#entry-api-uo-snoop) — Verwendet einen Container/ein Objekt und fordert normalerweise dessen Öffnen an.
- [UO.Sound](DE-UO-Commands-23#entry-api-uo-sound) — Spielt Ton auf ID von Client-Ressourcen ab.
- [UO.Specmove](DE-UO-Commands-23#entry-api-uo-specmove) — Sendet eine Schrittanforderung direkt an die Bridge.
- [UO.Stam](DE-UO-Commands-23#entry-api-uo-stam) — Liest die aktuelle Ausdauer aus dem lokalen Modell.
- [UO.Stamina](DE-UO-Commands-23#entry-api-uo-stamina) — Liest die aktuelle Ausdauer aus dem lokalen Modell.
- [UO.StartScript](DE-UO-Commands-24#entry-api-uo-startscript) — Startet ein C#-Skript über seinen Pfad und gibt die Anzahl aktiver Läufe oder einen Fehlercode zurück.
- [UO.StealthCnt](DE-UO-Commands-24#entry-api-uo-stealthcnt) — Liest den lokalen Stealth-Offset-Zähler des Charakters.
- [UO.Step](DE-UO-Commands-24#entry-api-uo-step) — Fordert einen einzelnen Schritt/eine einzelne Drehung an und wartet, wenn ein Schritt gesendet wurde, auf die Serverbestätigung.
- [UO.StepQ](DE-UO-Commands-24#entry-api-uo-stepq) — Fordert einen Schritt durch die Warteschlange an; Das zusätzliche Formular wartet möglicherweise darauf, dass die Warteschlange frei wird und bestätigt wird.
- [UO.StopAllScripts](DE-UO-Commands-24#entry-api-uo-stopallscripts) — Funktioniert nur mit Läufen der aktuellen Sitzung.
- [UO.StopBoat](DE-UO-Commands-24#entry-api-uo-stopboat) — Fordert das Boot auf, die Bewegung einzustellen.
- [UO.StopScript](DE-UO-Commands-24#entry-api-uo-stopscript) — Fordert die Stornierung eines aktiven Starts an, einschließlich eines pausierten Starts.
- [UO.Str](DE-API-UO-Str) — Liest den aktuellen Stärkewert (Strength) der Spielfigur.
- [UO.Strength](DE-UO-Commands-24#entry-api-uo-strength) — Liest die aktuelle Leistung (Strength, Konvert.ToString) des Zeichens.
- [UO.SubExists](DE-UO-Commands-24#entry-api-uo-subexists) — Überprüft, ob der C#-Delegierte mit dem angegebenen Namen bei der aktuellen Ausführung registriert ist.

<a name="uo-letter-t"></a>

## T

- [UO.Target](DE-UO-Commands-24#entry-api-uo-target) — Storniert/setzt das erwartete Ziel oder sendet ein explizites Zielpaket.
- [UO.TargetByResource](DE-UO-Commands-24#entry-api-uo-targetbyresource) — Sucht nach einem Gegenstand bei graphic, bereitet ein bestimmtes Ziel vor und verwendet den gefundenen Gegenstand.
- [UO.TargetID](DE-UO-Commands-24#entry-api-uo-targetid) — Liest die ID des aktuellen Zielcursors.
- [UO.Targeting](DE-UO-Commands-24#entry-api-uo-targeting) — Prüft, ob im Client ein aktiver Zielauswahlcursor vorhanden ist.
- [UO.TargetPresent](DE-API-UO-TargetPresent) — Prüft, ob im Client ein aktiver Zielauswahlcursor vorhanden ist.
- [UO.TargetToObject](DE-API-UO-TargetToObject) — Reagiert sofort auf ein bereits aktives Serverzielobjekt serial.
- [UO.TargetToTile](DE-API-UO-TargetToTile) — Reagiert sofort mit Kachelkoordinaten auf ein bereits aktives Serverziel.
- [UO.TargetToXYZ](DE-UO-Commands-24#entry-api-uo-targettoxyz) — Reagiert sofort mit Kachelkoordinaten auf ein bereits aktives Serverziel.
- [UO.Terminate](DE-UO-Commands-24#entry-api-uo-terminate) — Fordert das Beenden eines benannten Laufs, des letzten Laufs oder aller Läufe an.
- [UO.TerminateAll](DE-UO-Commands-24#entry-api-uo-terminateall) — Fordert das Beenden aller laufenden Ausführungen in der Sitzung an.
- [UO.TextClear](DE-UO-Commands-24#entry-api-uo-textclear) — Löscht den Puffer des lokalen Textfensters.
- [UO.TextClose](DE-UO-Commands-24#entry-api-uo-textclose) — Schließt das lokale Textfenster und speichert den Puffer.
- [UO.TextOpen](DE-UO-Commands-24#entry-api-uo-textopen) — Öffnet ein lokales Textfenster.
- [UO.TextPrint](DE-UO-Commands-24#entry-api-uo-textprint) — Fügt eine Zeile zu einem lokalen Textfenster hinzu und öffnet es.
- [UO.TicksAnim](DE-API-UO-TicksAnim) — Liest die gespeicherte Marke TicksAnim.
- [UO.TicksDead](DE-UO-Commands-24#entry-api-uo-ticksdead) — Liest oder markiert zum ersten Mal einen bemerkten Todesfall.
- [UO.TicksSkill](DE-API-UO-TicksSkill) — Liest die gespeicherte Marke TicksSkill.
- [UO.TicksSpell](DE-API-UO-TicksSpell) — Liest die gespeicherte Marke TicksSpell.
- [UO.TicksTarget](DE-UO-Commands-24#entry-api-uo-tickstarget) — Liest den letzten Bereitstellungszeitstempel des Ziels über WaitTargetObject/WaitTargetTile und deren aufrufende Shells.
- [UO.TicksUse](DE-API-UO-TicksUse) — Liest die gespeicherte Marke TicksUse.
- [UO.Time](DE-UO-Commands-24#entry-api-uo-time) — Liest die lokale Tageszeit des Computers anhand der Zahl HHMMSS. Praktisch für die Auswahl der zulässigen Betriebszeit, nicht für die Messung der Dauer.
- [UO.Timer](DE-UO-Commands-24#entry-api-uo-timer) — Liest die Laufzeit der aktuellen Laufzeit in Zehntelsekunden. Geeignet für Ihre eigenen Verzögerungen und Aktionsmarken.
- [UO.ToggleFly](DE-UO-Commands-24#entry-api-uo-togglefly) — Fordert den Wechsel des Fluges Ihres eigenen Gargoyle auf: vom Boden zum Flug, vom Flug zum Boden.
- [UO.Track](DE-UO-Commands-24#entry-api-uo-track) — Erstellt oder entfernt einen lokalen Pfeil zu Koordinaten.
- [UO.TradeCheck](DE-UO-Commands-24#entry-api-uo-tradecheck) — Liest Zustimmungsflags; Das Drei-Parameter-Formular ändert auch sein eigenes Kontrollkästchen.
- [UO.TradeContainer](DE-UO-Commands-24#entry-api-uo-tradecontainer) — Gibt serial seines Austauschcontainers als Hex-String zurück.
- [UO.TradeCount](DE-UO-Commands-25#entry-api-uo-tradecount) — Gibt die Anzahl der offenen Austauschfenster zurück.
- [UO.TradeName](DE-UO-Commands-25#entry-api-uo-tradename) — Gibt den Namen des Partners aus dem Austauschfenster nach Index von Null zurück.
- [UO.TradeOpponent](DE-UO-Commands-25#entry-api-uo-tradeopponent) — Gibt serial des Partnercontainers als Hex-String zurück; Dies ist kein ID-Zeichen.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](DE-UO-Commands-25#entry-api-uo-undress) — Entfernt Kleidung und Rüstung aus den Schichten 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hände, Haare, Bart, Rucksack, Reittier und Bank werden nicht beeinträchtigt.
- [UO.Unequip](DE-UO-Commands-25#entry-api-uo-unequip) — Entfernt seinen Gegenstand aus der angegebenen Ebene in seinen eigenen Rucksack.
- [UO.UnequipItems](DE-UO-Commands-25#entry-api-uo-unequipitems) — Nimmt die aufgeführten persönlichen Gegenstände in den Rucksack auf. ID des Artikels einer anderen Person entfernt Ihren Artikel nicht aus derselben Ebene.
- [UO.UnsetArm](DE-UO-Commands-25#entry-api-uo-unsetarm) — Entfernt einen Eintrag für ein benanntes Waffenset, ohne den Charakter zu entwaffnen.
- [UO.UnsetCatchBag](DE-UO-Commands-25#entry-api-uo-unsetcatchbag) — Löscht den Empfangscontainer für Grab.
- [UO.UnsetDress](DE-UO-Commands-25#entry-api-uo-unsetdress) — Löscht einen Eintrag für ein benanntes Kleidungsstück, ohne die Artikel zu entfernen.
- [UO.UnsetReceivingContainer](DE-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) — Löscht den gespeicherten Empfangscontainer.
- [UO.UOAMessage](DE-UO-Commands-25#entry-api-uo-uoamessage) — Druckt eine lokale Nachricht bei ClassicUO, wobei hue auf UO.FontColor gesetzt ist. Geeignet für Skriptbenachrichtigungen über Inventar, Routenstatus oder Etappenabschluss.
- [UO.UOSay](DE-UO-Commands-25#entry-api-uo-uosay) — Sendet die normale Sprache des Charakters an den Server: zum Beispiel eine Adresse an einen Bankier oder einen Befehl an ein Haustier.
- [UO.UOSayColor](DE-UO-Commands-25#entry-api-uo-uosaycolor) — Sendet die normale Sprache des Charakters an den Server: zum Beispiel eine Adresse an einen Bankier oder einen Befehl an ein Haustier.
- [UO.UpdateFigure](DE-UO-Commands-25#entry-api-uo-updatefigure) — Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.
- [UO.UpdateObject](DE-UO-Commands-25#entry-api-uo-updateobject) — Fordert eine Aktualisierung eines bereits geladenen Objekts an.
- [UO.UseAbility](DE-UO-Commands-25#entry-api-uo-useability) — Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.
- [UO.UseFromGround](DE-UO-Commands-25#entry-api-uo-usefromground) — Sucht nach einem Objekt des gegebenen graphic am Boden/in der Welt und ruft sofort dessen Anwendung auf.
- [UO.UseItemOnMobile](DE-UO-Commands-25#entry-api-uo-useitemonmobile) — Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.
- [UO.UseObject](DE-UO-Commands-25#entry-api-uo-useobject) — Fordert die Verwendung eines Objekts durch serial an. Bridge-Aufrufe GameActions.DoubleClick; Der Artikel wird nicht nach type gesucht.
- [UO.UseOtherPaperdollScroll](DE-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) — Verwendet das angegebene serial via Bridge.UseObject und öffnet normalerweise die Paperdoll des Charakters.
- [UO.UsePrimaryAbility](DE-UO-Commands-25#entry-api-uo-useprimaryability) — Beschwört die Hauptfähigkeit der Waffe.
- [UO.UseProxy](DE-UO-Commands-25#entry-api-uo-useproxy) — Überprüft, ob diese Sitzung für die Verbindung über einen Proxy konfiguriert ist.
- [UO.UseRec](DE-UO-Commands-25#entry-api-uo-userec) — Wiederholt den gespeicherten Legacy-Befehl UO.
- [UO.UserObject](DE-UO-Commands-26#entry-api-uo-userobject) — Aktiviert serialOrName bis GetObject und ruft UseObject auf. Der Stringname ist ein Objektalias, nicht der Name graphic/type.
- [UO.UserStaticExists](DE-UO-Commands-26#entry-api-uo-userstaticexists) — Überprüft das Vorhandensein von ID in statischen Benutzerdatensätzen.
- [UO.UseSecondaryAbility](DE-UO-Commands-25#entry-api-uo-usesecondaryability) — Beschwört eine zusätzliche Waffenfähigkeit.
- [UO.UseSelfPaperdollScroll](DE-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) — Verwendet den aktuellen Charakter und öffnet normalerweise eine Paperdoll.
- [UO.UseSkill](DE-UO-Commands-25#entry-api-uo-useskill) — Fordert den Server auf, den Skill namentlich zu verwenden.
- [UO.UseType](DE-UO-Commands-25#entry-api-uo-usetype) — Findet ein Element des gewünschten graphic/type und wendet es an.
- [UO.UseVirtue](DE-UO-Commands-25#entry-api-uo-usevirtue) — Fordert die Anwendung der Tugend.
- [UO.UseWorldObject](DE-UO-Commands-26#entry-api-uo-useworldobject) — Aktiviert serialOrName bis GetObject und ruft UseObject auf. Der Stringname ist ein Objektalias, nicht der Name graphic/type.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](DE-UO-Commands-26#entry-api-uo-vendormenu) — Verwendet einen Verkäufer oder registriert einen permanenten Menü-Hook.
- [UO.Version](DE-UO-Commands-26#entry-api-uo-version) — Druckt den Namen und die Laufzeitversion des Produkts.
- [UO.ViewRange](DE-UO-Commands-26#entry-api-uo-viewrange) — Ohne Argument lesen; mit einem Argument ändern — angeforderte Sichtweite.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](DE-API-UO-Wait) — Hält das aktuelle Skript für die angegebene Anzahl von Millisekunden an. Nützlich zwischen wiederholten Statusprüfungen, um zu verhindern, dass das Skript in einer Endlosschleife ausgeführt wird.
- [UO.WaitForClientTargetResponse](DE-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) — Wartet darauf, dass die lokale Auswahl ClientRequestObjectTarget/ClientRequestTileTarget abgeschlossen ist.
- [UO.WaitForTarget](DE-API-UO-WaitForTarget) — Wartet darauf, dass der aktive Zielcursor innerhalb des Timeouts erscheint.
- [UO.WaitGump](DE-API-UO-WaitGump) — Registriert eine Folge einmaliger Reaktionen auf Schaltflächen. Das Skript läuft sofort weiter; Das Fehlen eines Fensters führt nicht zu einer Verzögerung von 30 Sekunden.
- [UO.WaitGumpCheck](DE-UO-Commands-26#entry-api-uo-waitgumpcheck) — Ändert bis zu drei Kontrollkästchenfelder des aktuellen Gumps.
- [UO.WaitGumpEntry](DE-UO-Commands-26#entry-api-uo-waitgumpentry) — Ändert bis zu drei Texteingabefelder des aktuellen Gumps.
- [UO.Waiting](DE-UO-Commands-26#entry-api-uo-waiting) — Prüft, ob vorbereitete Antworten in der Zielwarteschlange verbleiben.
- [UO.WaitingForJournalText](DE-API-UO-WaitingForJournalText) — Erwartet Text mit zusätzlichen Vergleichsmodi und optionalem Fertigkeits-/Gegenstandsstart.
- [UO.WaitingForMenu](DE-API-UO-WaitingForMenu) — Die erforderliche Anzahl an Servermenüauftritten ist begrenzt.
- [UO.WaitingMenu](DE-UO-Commands-26#entry-api-uo-waitingmenu) — Liest _world.ServerMenus.Snapshot().Length != 0.
- [UO.WaitJournalLine](DE-UO-Commands-26#entry-api-uo-waitjournalline) — Wartet auf eine passende Meldung im lokalen Protokoll.
- [UO.WaitJournalLineSystem](DE-UO-Commands-26#entry-api-uo-waitjournallinesystem) — Wartet auf eine passende Nachricht mit dem Namen des Autors System.
- [UO.WaitMenu](DE-UO-Commands-26#entry-api-uo-waitmenu) — Jedes Titel/Eintrag-Paar fügt eine einmalige Regel hinzu; 2/4/6 Argumente erzeugen entsprechend 1/2/3 Regeln.
- [UO.WaitTarget](DE-UO-Commands-26#entry-api-uo-waittarget) — Platziert serial in der Warteschlange der nächsten Zielanforderung oder wählt mithilfe von Filtern ein Ziel aus.
- [UO.WaitTargetGround](DE-UO-Commands-26#entry-api-uo-waittargetground) — Sucht nach einem Element bei graphic/hue und platziert es in der Warteschlange des nächsten Ziels.
- [UO.WaitTargetLast](DE-UO-Commands-26#entry-api-uo-waittargetlast) — Bereitet über den Alias ​​lasttarget eine Antwort an das nächste Serverziel vor.
- [UO.WaitTargetObject](DE-UO-Commands-26#entry-api-uo-waittargetobject) — Bereitet eine oder zwei aufeinanderfolgende serial-Antworten auf Server-Sichtungen vor.
- [UO.WaitTargetObjectType](DE-UO-Commands-26#entry-api-uo-waittargetobjecttype) — Bereitet zwei aufeinanderfolgende Ziele vor: ein bestimmtes Objekt und ein gefundenes Objekt auf dem Boden.
- [UO.WaitTargetSelf](DE-UO-Commands-26#entry-api-uo-waittargetself) — Bereitet über den Alias ​​self eine Antwort an das nächste Serverziel vor.
- [UO.WaitTargetTile](DE-UO-Commands-26#entry-api-uo-waittargettile) — Bereitet ein Koordinatenziel mit optionalen Kachelgrafiken vor.
- [UO.WaitTargetType](DE-UO-Commands-26#entry-api-uo-waittargettype) — Sucht nach einem Element bei graphic/hue und platziert es in der Warteschlange des nächsten Ziels.
- [UO.WaitTargetXYZ](DE-UO-Commands-26#entry-api-uo-waittargetxyz) — Bereitet ein Koordinatenziel mit graphic=0 für die nächste Serversicht vor.
- [UO.WaitTextEntry](DE-UO-Commands-26#entry-api-uo-waittextentry) — Versucht, Text in den Texteintrag des aktuellen Gumps zu schreiben.
- [UO.WarMode](DE-UO-Commands-26#entry-api-uo-warmode) — Liest oder fragt den Kampfmodus des Charakters ab.
- [UO.WarTargetID](DE-API-UO-WarTargetID) — Liest serial des letzten Angriffsziels.
- [UO.WearItem](DE-UO-Commands-26#entry-api-uo-wearitem) — Rüstet den ausgewählten Gegenstand auf der Zahlenebene deines Charakters aus.
- [UO.Weight](DE-UO-Commands-26#entry-api-uo-weight) — Liest den Statuszähler deines Charakters: aktuelles Gewicht in Steinen.
- [UO.WorldNum](DE-UO-Commands-26#entry-api-uo-worldnum) — Liest die aktuelle Kartennummer vom Client-Modell.

<a name="uo-letter-x"></a>

## X

- [UO.X](DE-UO-Commands-27#entry-api-uo-x) — Liest die X-Koordinate aus dem Clientmodell.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](DE-UO-Commands-27#entry-api-uo-y) — Liest die Y-Koordinate aus dem Clientmodell.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](DE-UO-Commands-27#entry-api-uo-z) — Liest die Z-Höhe aus dem Clientmodell.

<!-- GAMEPLAY-API -->

## Ausführungszustand und Spieleinstellungen

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)
