[Українська](Script-Gameplay-Settings) · [English](EN-Script-Gameplay-Settings) · [Русский](RU-Script-Gameplay-Settings) · [Deutsch](DE-Script-Gameplay-Settings) · [Français](FR-Script-Gameplay-Settings) · [Italiano](IT-Script-Gameplay-Settings) · [Español](ES-Script-Gameplay-Settings) · [繁體中文](ZH-TW-Script-Gameplay-Settings) · [日本語](JA-Script-Gameplay-Settings) · [한국어](KO-Script-Gameplay-Settings)

# Ausführungszustand und Spieleinstellungen

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Die Standardwerte gelten für einen gewöhnlichen neuen Start; ein verschachteltes UO.Exec("exec Name") kopiert die aktuellen Einstellungen des aufrufenden Skripts, und ein ausdrücklich übergebener Startkontext behält seinen erfassten Stand.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Dies ist eine gemeinsame Host-Einstellung des aktuellen Charakters bzw. der Sitzung und eine ausdrückliche Ausnahme von lokalen Lauf-Einstellungen. Skript und Chat ändern dieselbe geprüfte Host-Konfiguration.

Die Richtlinie gehört zur Spielsitzung und zu konkreten Serverfenstern, nicht zum grafischen Profile. Sie bleibt nach Skriptende und beim Trennen der Oberfläche bestehen. Der passende Befehl, das Schließen des Fensters oder ein Zurücksetzen der Welt entfernt sie.

Das grafische Kontrollkästchen C# IDE steuert den Editor und nicht die Engine-Ausführung. Die ausdrückliche Modulfreigabe einer Manager-Sitzung ist davon getrennt.

## Standardwert

Neue Konfigurationen: Sichtweite für GUI und Skript 18, grafischer Umkreis 14, IgnoreStamina=true in getrennten Konfigurationen, IgnoreDistance=false und Pause bei Trennung=false. Explizit gespeicherte Werte bleiben erhalten. Explizite Befehlsparameter wie moveThroughNPC behalten ihre Bedeutung und werden nicht durch GUI-Einstellungen ersetzt.

## Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

## Parameter

C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

| UO | Zweck | Standardwert |
| --- | --- | --- |
| [UO.AutoloadFile](DE-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) | Auswahl der Startdatei | `"autoload.csx"` |
| [UO.BackNewbieAutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) | Verzögerung automatischer Käufe | `3` |
| [UO.BackNewbieAutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) | automatisches Kaufen | `false` |
| [UO.BackNewbieAutoBuyLists](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) | Listen mit Kaufregeln | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.BackNewbieAutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) | Kaufregeln | `[]` |
| [UO.BackNewbieAutoCloseDoorDelayMs](DE-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) | Verzögerung beim Türschließen | `0` |
| [UO.BackNewbieAutoCloseDoors](DE-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) | Türen hinter dem Spieler schließen | `false` |
| [UO.BackNewbieAutoLootBagSerial](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) | Zieltasche für Beute | `0` |
| [UO.BackNewbieAutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) | Verzögerung beim Beutesammeln | `600` |
| [UO.BackNewbieAutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) | automatisches Beutesammeln | `false` |
| [UO.BackNewbieAutoLootFromGround](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) | Beute vom Boden aufnehmen | `false` |
| [UO.BackNewbieAutoLootLists](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) | Listen mit Beuteregeln | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.BackNewbieAutoLootRange](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) | Suchradius für Beute | `2` |
| [UO.BackNewbieAutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) | Beuteregeln | `[]` |
| [UO.BackNewbieAutoNavigateAroundObstacles](DE-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) | Hindernisse bei Step-Befehlen umgehen | `false` |
| [UO.BackNewbieAutoSellDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) | Verzögerung automatischer Verkäufe | `3` |
| [UO.BackNewbieAutoSellEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) | automatisches Verkaufen | `false` |
| [UO.BackNewbieAutoSellLists](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) | Listen mit Verkaufsregeln | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.BackNewbieAutoSellRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) | Verkaufsregeln | `[]` |
| [UO.BackNewbieObstacleLookAhead](DE-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) | Vorausschau auf dem Weg | `3` |
| [UO.BackNewbieObstacleScanDistance](DE-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) | seitliches Umgehungsbudget | `2` |
| [UO.BackNewbieViewRange](DE-UO-Topic-gameplay-settings#uobacknewbieviewrange) | angeforderte Sichtweite | `18` |
| [UO.IgnoreDistanceCheck](DE-UO-Topic-gameplay-settings#uoignoredistancecheck) | lokale Entfernungsprüfung überspringen | `false` |
| [UO.IgnoreStaminaCheck](DE-UO-Topic-gameplay-settings#uoignorestaminacheck) | lokale Ausdauerschwelle überspringen | `true` |
| [UO.KeepGumpOpen](DE-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) | Spielfenster geöffnet halten | `null` |
| [UO.YokoAutoloadFile](DE-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) | Auswahl der Startdatei | `"autoload.csx"` |
| [UO.YokoCommandPrefix](DE-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) | Präfix für Chatbefehle | `","` |
| [UO.YokoPauseScriptsOnDisconnect](DE-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) | Pause bei Verbindungsverlust | `false` |
| [UO.YokoSingleProcedureExecution](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) | Zulassung einer einzigen Prozedur | `false` |
| [UO.YokoSingleProcedurePerFile](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) | Prozeduren derselben Datei nacheinander ausführen | `false` |

## Tatsächliches Verhalten

Der Client sendet eine Sichtweitenanforderung `0xC8`: das Maximum aus GUI, aktiven Skripten und ausdrücklich festgelegter Chat-Sichtweite. Beim Ende eines Besitzers entfällt dessen Anfrage. Die Serverbestätigung begrenzt aufbewahrte Objekte, ohne GUI-/Skriptwerte umzuschreiben. `FindDistance` bleibt getrennt.

Für diesen Lauf setzt true `moveCheckStamina=0`, false setzt 1. Das Durchqueren von Figuren nutzt den eigenen Schwellwert `moveThroughNPC`; GUI IgnoreStamina ersetzt ihn nicht. Der Server kann Bewegung ablehnen.

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Der Controller merkt sich eine durchquerte Tür und die Einstellungen ihres Besitzers. Er schließt nur eine beobachtete offene Tür aus erreichbarer Position. Stop verwirft ausstehende Aktionen; die Verzögerung ändert keine Serverregeln.

[Manager: Fenster, Protokolle und Karte](DE-Manager-Workspace-and-Journals)
