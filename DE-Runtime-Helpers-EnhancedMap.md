[Українська](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/Runtime-Helpers-EnhancedMap) · [English](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/EN-Runtime-Helpers-EnhancedMap) · [Deutsch](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/DE-Runtime-Helpers-EnhancedMap) · [Français](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/FR-Runtime-Helpers-EnhancedMap) · [Italiano](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/IT-Runtime-Helpers-EnhancedMap) · [Español](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ES-Runtime-Helpers-EnhancedMap) · [繁體中文](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ZH-TW-Runtime-Helpers-EnhancedMap) · [日本語](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/JA-Runtime-Helpers-EnhancedMap) · [한국어](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/KO-Runtime-Helpers-EnhancedMap) · [Русский](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/RU-Runtime-Helpers-EnhancedMap)

# Interne Abläufe in Manager und EnhancedMap

Diese Routinen laufen in Manager, Full Client und im lokalen Kartendienst. Verwenden Sie in .csx-Skripten die öffentlichen UO-Befehle. Prüfen Sie beim Debuggen Aktion, Argumente und Ergebnis auf jeder Ebene der Aufrufkette.

Im Offline-Handbuch finden Sie die Aufrufkette in `Runtime-Call-Flow.md` und die Karteneinstellungen in `Settings-Enhanced-Map.md`.

[Die Aufrufkette lesen](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/DE-Runtime-Call-Flow)

<a id="map-profile-save"></a>

## `MapRelayProfileStore.SaveAsync`

**Zweck.** Speichert EnhancedMap-Profile, die Auswahl einer Spielfigur und ein geändertes Passwort mit einem Schreibvorgang für die Einstellungen.

**Argumente.** `owner` bezeichnet das Profil der Spielfigur, `expectedRevision` den Stand der geöffneten Einstellungen, `profiles` die Liste, `selected` das gewählte Profil, `editedPassword` das neue Passwort oder `null` und `token` den Abbruch.

**Ergebnis.** `Task<MapRelayProfilesSnapshot>` liefert den neuen Stand, die Auswahl und die Profile ohne Passwort. Bei ungültigen Daten, veraltetem Stand oder Abbruch vor dem Schreiben bleiben das bisherige Profil und Passwort verfügbar.

**Interne Aufrufe.** `Validate` und `EnhancedMapRelayProtocol.Login` prüfen die Daten. `LockAsync` und `Read` prüfen den Stand. Der Tresor legt das neue Passwort ab, `CommitAsync` ersetzt die Datei und `DeleteUnneededCredential` entfernt danach das alte Passwort.

<a id="map-request"></a>

## `ManagerForm.HandleMapRelayAsync`

**Zweck.** Übernimmt eine Aktion aus dem EnhancedMap-Bereich und leitet sie an die Sitzung der Spielfigur oder den lokalen Dienst weiter.

**Argumente.** `payload` enthält die Aktion und ihre Felder. `requestedBy` bezeichnet das Manager-Fenster und `focusTimestamp` den Zeitpunkt des Fokuswechsels.

**Ergebnis.** Eine Statusabfrage liefert den Profilstand und den Kartenstatus. Stimmt `knownProfilesRevision` überein, darf die Profilliste `null` sein und die Oberfläche verwendet ihre vorhandene Liste.

**Interne Aufrufe.** `RelayProfiles.LoadForDisplay` liest Profile für die Anzeige. `SaveAsync` speichert Änderungen. `SendRelayAsync` oder `OfflineRelay(owner).Handle` leitet die Aktion weiter und `AssembleRelayAsync` setzt die Antwortseiten zusammen.

<a id="map-state"></a>

## `MapRelaySession.Observe`

**Zweck.** Hält den Kartenstatus für das aufeinanderfolgende Lesen seiner Seiten fest.

**Argumente.** `request` enthält eine optionale `ObservationId` und eigene Startpositionen für Teilnehmer, Markierungen, Nachrichten und Warnsignale. Die erste Seite beginnt jeweils bei 0.

**Ergebnis.** `SessionMapRelayReply` liefert die Seite, die Beobachtungs-ID und die Gesamtzahlen. Weitere Anfragen mit dieser ID lesen denselben Datenstand.

**Interne Aufrufe.** `sharedProxy.Snapshot` oder `BrokerSnapshot` liefert den Kartenstatus. `Skip` und `Take` bilden die vier Seitenteile anhand der Startpositionen.

<a id="map-broker"></a>

## `SharedMapRelayBroker.RunAsync`

**Zweck.** Hält die gemeinsame EnhancedMap-Verbindung für die lokalen Instanzen von Manager und Full Client aufrecht.

**Argumente.** `pipeName` benennt den lokalen Kanal, `stopping` beendet den Dienst, `idleTimeout` begrenzt die Wartezeit ohne Clients und `vaultFactory` liefert den Zugangsdaten-Tresor.

**Ergebnis.** Der `Task` endet beim Stoppen des Dienstes. Die erste Antwort eines neuen Kanals enthält den vollständigen Status. Unterstützt der Client `AcceptUnchangedState`, kann eine spätere Anfrage ohne Befehl bei unverändertem Status `State = null` erhalten.

**Interne Aufrufe.** `ReadAsync<Request>` liest die Anfrage, `MapRelaySession.Handle` leitet einen Befehl weiter, `BrokerSnapshot` erfasst den Status und `WriteAsync<Response>` sendet die Antwort.

<a id="map-frame"></a>

## `MapRelayReplyBudget.Fit`

**Zweck.** Passt eine EnhancedMap-Seite an die IPC-Größengrenze an und bewahrt die Positionen zum Weiterlesen.

**Argumente.** `reply` enthält den EnhancedMap-Status und bei seitenweisem Lesen `MapRelayPage`.

**Ergebnis.** Liefert eine `SessionReply` mit bis zu 512 KiB codierter Nutzlast. Bei Bedarf verkleinert die Routine einzelne Abschnitte. Ist die kleinste Seite zu groß, löst sie `InvalidDataException` aus und die Startpositionen bleiben erhalten.

**Interne Aufrufe.** `SessionProtocol.PrepareMapReply` serialisiert die Antwort und prüft ihre Größe. `MeasureFrameSize` hilft bei der Auswahl des zu kürzenden Abschnitts. `WriteFrameAsync` kann die vorbereiteten Bytes für die direkte Antwort oder den Transportrahmen verwenden.
