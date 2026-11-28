[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# Laufzeit API – Gumps und Menüs

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](DE-UO-Topic-menus-context-menus#uo-automenu)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Registriert einen dauerhaften Menü-Hook: Wenn ein Servermenü mit einer passenden Beschriftung erscheint, wählt der Client das entsprechende Element aus. Der Aufruf öffnet das Menü nicht und wartet nicht synchron darauf.


<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](DE-UO-Topic-menus-context-menus#uo-cancelallmenuhooks)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Entfernt alle registrierten automatischen Hooks aus alten Client-Server-Menüs.


<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](DE-UO-Topic-gumps#uo-cancelgump)

[Gump-Fenster](DE-UO-Topic-gumps)

Schließt den ausgewählten Server-Gump über einen kompatiblen Resolver CloseSimpleGump.


<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](DE-UO-Topic-menus-context-menus#uo-cancelmenu)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Entfernt alle registrierten automatischen Hooks aus alten Client-Server-Menüs.


<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](DE-UO-Topic-gumps#uo-closeclientgump)

[Gump-Fenster](DE-UO-Topic-gumps)

Entfernt lokale Server-Gumps, deren ServerSerial mit dem übergebenen ID übereinstimmt.


<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](DE-UO-Topic-menus-context-menus#uo-closemenu)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Bricht alle aktiven alten Servermenüs über CancelForBadNewbie ab.


<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](DE-UO-Topic-client-ui#uo-closesimplegump)

[Client UI](DE-UO-Topic-client-ui)

Schließt lokal einen Server-Gump, der durch einen strikten Index geschlossen werden darf.


<a id="api-uo-getgump"></a>
### [UO.GetGump](DE-UO-Topic-gumps#uo-getgump)

[Gump-Fenster](DE-UO-Topic-gumps)

Liest ein Feld des ausgewählten Server-Gumps. Ermöglicht Ihnen, die Fensterauswahl explizit festzulegen.


<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](DE-UO-Topic-gumps#uo-getgumpbuttonsdescription)

[Gump-Fenster](DE-UO-Topic-gumps)

Gibt Beschreibungen der regulären Server-Gump-Schaltflächen zurück.


<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](DE-UO-Topic-gumps#uo-getgumpcount)

[Gump-Fenster](DE-UO-Topic-gumps)

Kurzfassung GetGumpsCount: Anzahl der aktiven Server-Gumps.


<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](DE-UO-Topic-gumps#uo-getgumpfulllines)

[Gump-Fenster](DE-UO-Topic-gumps)

Gibt Beschreibungen aller lebenden Elemente zurück, einschließlich verschachtelter Server-Gumps.


<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](DE-UO-Topic-gumps#uo-getgumpid)

[Gump-Fenster](DE-UO-Topic-gumps)

Liest die GumpID-Fenstertyp-ID aus dem Gump-Index des Servers.


<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](DE-UO-Topic-gumps#uo-getgumpinfo)

[Gump-Fenster](DE-UO-Topic-gumps)

Gibt eine konsistente Momentaufnahme der Bezeichner und Elemente eines einzelnen Server-Gumps zurück.


<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](DE-UO-Topic-gumps#uo-getgumpscount)

[Gump-Fenster](DE-UO-Topic-gumps)

Gibt die Anzahl der aktiven Server-Gumps zurück.


<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](DE-UO-Topic-gumps#uo-getgumpserial)

[Gump-Fenster](DE-UO-Topic-gumps)

Liest serial Instanz-/Fensterbesitzer nach Server-Gump-Index.


<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](DE-UO-Topic-gumps#uo-getgumpshortlines)

[Gump-Fenster](DE-UO-Topic-gumps)

Gibt Beschreibungen von Textelementen und Schaltflächen des Server-Gumps zurück.


<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](DE-UO-Topic-menus-context-menus#uo-getlastmenuitems)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Liest die Elemente des bereits geöffneten alten Servermenüs.


<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](DE-UO-Topic-menus-context-menus#uo-getmenuitems)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Liest die Elemente des bereits geöffneten alten Servermenüs.


<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](DE-UO-Topic-menus-context-menus#uo-getmenuitemsex)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Liest die Elemente des bereits geöffneten alten Servermenüs.


<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](DE-UO-Topic-gumps#uo-gumpautocheckbox)

[Gump-Fenster](DE-UO-Topic-gumps)

Setzt den Wert des Elements einmal im ersten geeigneten Server-Gump; Wenn das Element noch nicht existiert, wird das Warten erspart.


<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](DE-UO-Topic-gumps#uo-gumpautoradiobutton)

[Gump-Fenster](DE-UO-Topic-gumps)

Setzt den Wert des Elements einmal im ersten geeigneten Server-Gump; Wenn das Element noch nicht existiert, wird das Warten erspart.


<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](DE-UO-Topic-gumps#uo-gumpexists)

[Gump-Fenster](DE-UO-Topic-gumps)

Überprüft das Vorhandensein eines Server-Gump mithilfe eines Selektors oder des genauen Paares serial/GumpID.


<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](DE-UO-Topic-gumps#uo-gumpobject)

[Gump-Fenster](DE-UO-Topic-gumps)

Wählt einen vorhandenen Server-Gump für nachfolgende Aufrufe aus.


<a id="api-uo-infogump"></a>
### [UO.InfoGump](DE-UO-Topic-diagnostics-introspection#uo-infogump)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Öffnet einen detaillierten Inspektor des Serverfensters: GumpID, Seriennummer, Position, Abmessungen, Seiten, Schaltflächen und ButtonID, Text, Eingabefelder und Optionsfelder. Ohne Argument wird der zuvor ausgewählte oder letzte aktive Server-Gump ausgewählt. Das Argument wird durch GumpID/serial und dann durch den Listenindex aufgelöst. Nur -1 bedeutet ausgewähltes/letztes Fenster; andere negative int behalten das 32-Bit ID, wie zum Beispiel 0x87654321. Das überprüfte Fenster wird für SendGumpSelect(buttonId) ausgewählt. Ist kein passendes Fenster vorhanden, meldet der Client dies; Der Befehl gibt nichts zurück.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](DE-UO-Topic-diagnostics-introspection#uo-infogumps)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Öffnet ohne Argument eine Liste der aktiven Serverfenster, ihrer Indizes, GumpID, serial und Größen. Kundeninnenfenster sind in dieser Liste nicht enthalten. Die Form InfoGumps(gump) öffnet den detaillierten Inspektor des angegebenen Fensters, wie InfoGump(gump). Die Liste gibt den Stand zum Zeitpunkt der Eröffnung wieder.

<a id="api-uo-isgump"></a>
### [UO.IsGump](DE-UO-Topic-gumps#uo-isgump)

[Gump-Fenster](DE-UO-Topic-gumps)

Überprüft, ob mindestens ein aktiver Server-Gump vorhanden ist.


<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](DE-UO-Topic-gumps#uo-isgumpcanbeclosed)

[Gump-Fenster](DE-UO-Topic-gumps)

Überprüft, ob das lokale Schließen des Server-Gumps mit der rechten Maustaste zulässig ist.


<a id="api-uo-lastgump"></a>
### [UO.LastGump](DE-UO-Topic-gumps#uo-lastgump)

[Gump-Fenster](DE-UO-Topic-gumps)

Liest ein Feld des ausgewählten Server-Gumps. Verwendet das von diesem Skript ausgewählte Fenster oder das letzte Element der aktuellen Liste.


<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](DE-UO-Topic-menus-context-menus#uo-menuhookpresent)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Liest das Vorhandensein registrierter Menü-Hooks.


<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](DE-UO-Topic-menus-context-menus#uo-menupresent)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

MenuPresent ruft direkt WaitingMenu auf.


<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](DE-UO-Topic-gumps#uo-numgumpbutton)

[Gump-Fenster](DE-UO-Topic-gumps)

Aktiviert eine vorhandene Server-Gump-Schaltfläche basierend auf dem strengen Fensterindex und der genauen ButtonID.


<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](DE-UO-Topic-gumps#uo-numgumpcheckbox)

[Gump-Fenster](DE-UO-Topic-gumps)

Legt den Status des Flags im Server anhand des Index fest.


<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](DE-UO-Topic-gumps#uo-numgumpradiobutton)

[Gump-Fenster](DE-UO-Topic-gumps)

Legt den Status eines Optionsfelds in einem Server anhand des Index fest.


<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](DE-UO-Topic-quests-virtues#uo-reqvirtuesgump)

[Quests & Tugenden](DE-UO-Topic-quests-virtues)

Fordert das Tugendfenster eines Charakters an.


<a id="api-uo-selectgump"></a>
### [UO.SelectGump](DE-UO-Topic-gumps#uo-selectgump)

[Gump-Fenster](DE-UO-Topic-gumps)

Wählt einen vorhandenen Server-Gump für nachfolgende Aufrufe aus.


<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](DE-UO-Topic-gumps#uo-sendgumpselect)

[Gump-Fenster](DE-UO-Topic-gumps)

Sendet die ButtonID für den ausgewählten Server-Gump.


<a id="api-uo-setgump"></a>
### [UO.SetGump](DE-UO-Topic-gumps#uo-setgump)

[Gump-Fenster](DE-UO-Topic-gumps)

Ändert das Feld eines vorhandenen Server-Gumps.


<a id="api-uo-waitgump"></a>
### [UO.WaitGump](DE-UO-Topic-gumps#uo-waitgump)

[Gump-Fenster](DE-UO-Topic-gumps)

Registriert eine Folge einmaliger Reaktionen auf Schaltflächen. Das Skript läuft sofort weiter; Das Fehlen eines Fensters führt nicht zu einer Verzögerung von 30 Sekunden.


<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](DE-UO-Topic-gumps#uo-waitgumpcheck)

[Gump-Fenster](DE-UO-Topic-gumps)

Ändert bis zu drei Kontrollkästchenfelder des aktuellen Gumps.


<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](DE-UO-Topic-gumps#uo-waitgumpentry)

[Gump-Fenster](DE-UO-Topic-gumps)

Ändert bis zu drei Texteingabefelder des aktuellen Gumps.


<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](DE-UO-Topic-menus-context-menus#uo-waitingformenu)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Die erforderliche Anzahl an Servermenüauftritten ist begrenzt.


<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](DE-UO-Topic-menus-context-menus#uo-waitingmenu)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Liest _world.ServerMenus.Snapshot().Length != 0.


<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](DE-UO-Topic-menus-context-menus#uo-waitmenu)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Registriert bis zu drei einmalige Menü-Hooks.
