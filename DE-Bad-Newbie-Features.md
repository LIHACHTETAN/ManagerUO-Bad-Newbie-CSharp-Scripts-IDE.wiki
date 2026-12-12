[Українська](Bad-Newbie-Features) · [Русский](RU-Bad-Newbie-Features) · [English](EN-Bad-Newbie-Features) · [Deutsch](DE-Bad-Newbie-Features) · [Français](FR-Bad-Newbie-Features) · [Italiano](IT-Bad-Newbie-Features) · [Español](ES-Bad-Newbie-Features) · [繁體中文](ZH-TW-Bad-Newbie-Features) · [日本語](JA-Bad-Newbie-Features) · [한국어](KO-Bad-Newbie-Features)

# BadNewbie: Funktionsübersicht




Der Abschnitt **Optionen → BadNewbie** vereint erweiterte Einstellungen für die Benutzeroberfläche, die Weltanzeige, Bewegung und Automatisierung. Änderungen werden über **Übernehmen** übernommen und im Profil gespeichert.

## Symbole aus Fähigkeitenbüchern

Ziehen Sie ein benutzbares Symbol mit der linken Maustaste aus dem Zauberbuch, dem Buch der Kampffähigkeiten oder dem Buch der Volksfähigkeiten. Die Schaltfläche folgt dem Mauszeiger. Lassen Sie die Maustaste am gewünschten Ort los.

Ziehen Sie am Rahmen oder halten Sie beim Ziehen `Alt` gedrückt, um das Buch zu verschieben. Falls Ihr Profil `Alt` zum Verschieben von Fenstern verlangt, halten Sie die Taste auch beim Ziehen des Rahmens gedrückt.

## Bewegung und Sichtbarkeit

- Ignorieren der Ausdauerprüfung;
- Sichtbarkeitsbereich in Kacheln;
- Territoriallinie mit variablem Radius, Dicke und Farbe;
- automatische Hindernisvermeidung;
- ein Vorrat an zusätzlichen Zellen zur Berechnung der Durchquerung `1–5`.

<!-- CLIENT-AUTO-CLOSE-DOORS -->
## Türen automatisch schließen

Aktivieren Sie unter **Options → BadNewbie → Bewegung und Sichtbarkeit** die Option **Close doors behind me** und stellen Sie **Close-door delay (ms)** von 0 bis 5.000 ms ein. Der Client verfolgt die Türen, die er beim Gehen öffnet, und sendet die Schließanforderung, sobald die Spielfigur den Durchgang verlassen hat. Er wartet auf den vom Server gemeldeten offenen Zustand und berücksichtigt, dass sich das offene Türblatt auf ein benachbartes Feld verschieben kann. Ist die Spielfigur zu weit entfernt, kann das Schließen entfallen. Die Standardverzögerung beträgt 0 ms.

Zur Bewegung per Skript siehe [UO.AutoCloseDoors](DE-UO-Topic-gameplay-settings#uo-autoclosedoors) und [UO.AutoCloseDoorDelayMs](DE-UO-Topic-gameplay-settings#uo-autoclosedoordelayms).

**Implementierung** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3595` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:453` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:604`

## Gussindikatoren

- separate Einstellungen für deinen Charakter;
- separate Einstellungen für andere Spieler;
- separate Einstellungen für NPC und Monster;
- Position links, rechts, oben oder unten;
- `0–200` Pixellänge und einstellbare Dicke;
- separate Farbe, Schriftart und Signaturgröße;
- Termine für Magery-Kreise und weitere Schulen.

## Typografie

Sie können Schriftart, Größe und Farbe für die Schnittstellentextgruppen, Tagebuch, Chat, Welt, Namen, Schaden, Tooltips und Kasten unabhängig konfigurieren. Benutzerdefinierte `.ttf`/`.otf` werden von `Fonts` geladen.

## Welt schweben

Die Hover-Karte kann den Servernamen, die lokale Beschriftung, serial, graphic/body, hue, Menge, Koordinaten, Container, Ebene und verfügbare Objekteigenschaften anzeigen. Einstellbare Verzögerung, Layout, Hintergrund, Transparenz und Text.

## Info Balken

25 Charakterspielparameter werden unterstützt. Zellen werden nach Inhalt gemessen, durch Trennzeichen getrennt und mit abnehmender Breite umbrochen. Bei Waffen wird die verfügbare Schadensreichweite angezeigt; Wenn keine Daten verfügbar sind, wird `N/A` anstelle eines fiktiven Werts verwendet.

## Automatisierung von Artikeln

- AutoLoot;
- AutoBuy;
- AutoSell;
- Regeln für graphic, hue, Menge, Preis und Name;
- Auswahl eines Objekts durch das Spielziel.

## Experimentelle Einstellungen

Das Speichern von Flags erfolgt über **Übernehmen**. Diese Gruppe umfasst auch die Verwaltung von Standard-Hotkeys, Auto-Open-Doors, Click-Automove und anderen zusätzlichen Client-Funktionen.

Weitere Details:

- [Schriftarten und Farben](DE-Typography-and-Fonts)
- [Hoverkarten und Info-Leiste](DE-Hover-Cards-and-Info-Bar)
- [Cast-Indikatoren und Bewegung](DE-Cast-Indicators-and-Movement)
- [Einstellungen und Profile](DE-Settings-and-Profiles)

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [API](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes)

## Verband- und Trankindikatoren

Unter Options → BadNewbie → Verband- und Trankindikatoren lassen sich die Balken, Farben und Anzeigedauern einstellen. Die gemeinsame Position steht darüber unter Zauberindikatoren → Position meines Indikators: links, rechts, oben oder unten. Länge 0 blendet alle Balken aus. Aktive Balken und Beschriftungen bleiben getrennt.

Der Verbandtimer beginnt nach der Patientenauswahl und schätzt die Heilzeit. Der Trankbalken zeigt die Gegenstandsbenutzung für die eingestellte Dauer. Beide funktionieren auch ohne aktiven Zauber. Manager speichert dieselben Einstellungen für das gewählte Profil unter BadNewbie.

<!-- CLIENT-ACTION-INDICATOR-LIMITS -->
Beide Regler erlauben jeweils 100 bis 20.000 ms. Bei einem neuen Profil gelten standardmäßig 6.000 ms für Verbände und 1.000 ms für Tränke. Die Einstellungen steuern die Anzeigedauer. Heilzeiten und Abklingzeiten bestimmt weiterhin der Server.

**Implementierung** `Project_Full/src/ClassicUO.Client/Game/Constants.cs:89` · `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs:452` · `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3759`

## Spielerhäuser auf der Karte

Aktivieren Sie Loaded house footprints im Kontextmenü der Clientkarte bzw. Geladene Häuser in Manager. Normale und selbst gestaltete Häuser werden mit den vom Spielserver erhaltenen Umrissen, Innenlöchern und Formänderungen angezeigt. Beide Karten verwenden dieselben Hausdaten.

Entfernte, noch nicht vom Server übermittelte Häuser sind unbekannt. Eine EnhancedMap-Verbindung tauscht unterstützte Teilnehmerdaten aus und lädt nicht automatisch alle Häuser der Spielwelt.
