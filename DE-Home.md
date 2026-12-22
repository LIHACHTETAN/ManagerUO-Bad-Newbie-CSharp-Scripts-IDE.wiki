[Українська](Home) · [Русский](RU-Home) · [English](EN-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ManagerUO — Bad Newbie & C# Scripts IDE

[ManagerUO V70.0.2 Rev 14](DE-Rev14-Guide)


## Erste Schritte

- [Installation und Zusammensetzung](DE-Installation)
- [Erstes C#-Skript](DE-CSharp-Quick-Start)
- [Herausgeber und Tipps](DE-CSharp-IDE)
- [C# Sprache und Standardbibliothek](DE-CSharp-Language-Manual)
- [AutoLoad und Manager](DE-AutoLoad-and-Macros)
<!-- UO-HOME-NAV -->
- [UO-Befehle nach Aufgabe](DE-UO-API-by-Topic) — Bewegung, Zielauswahl, Journal und weitere Aufgaben.
- [UO-Befehle von A bis Z](DE-Runtime-API-Alphabetical-Index) — Einen Befehl anhand seines genauen Namens finden.
- [Beispiele](DE-Examples-and-Recipes)

## Client und Spielwelt

- [BadNewbie](DE-Bad-Newbie-Features)
- [Profile und Einstellungen](DE-Settings-and-Profiles)
- [Kataloge und Verzeichnisse](DE-Reference-Catalogs)
- [Mehrsprachige Spielanleitungen](DE-Languages)

## Vollständiges Nachschlagewerk für Designs

[Vollständige Referenz von C#](DE-CSharp-Complete-Reference)-Konstrukten – Schlüsselwörter, Operatoren und Anweisungen mit separaten vollständigen Beispielen.

- [EnhancedMap: Server, Teilnehmer und gemeinsame Karte](DE-Settings-Enhanced-Map)






[Info / Hide / Mount / Global](DE-Information-and-Shared-Globals)

[Befehlsmodi und Offline-IDE](DE-Command-Modes-and-Offline-IDE)
<!-- EXECUTION-OWNERSHIP -->

## Ausführungszustand und Spieleinstellungen

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Das grafische Kontrollkästchen C# IDE steuert den Editor und nicht die Engine-Ausführung. Die ausdrückliche Modulfreigabe einer Manager-Sitzung ist davon getrennt.

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

[Manager: Fenster, Protokolle und Karte](DE-Manager-Workspace-and-Journals)

[Fehler in Manager, Client und Skripten](DE-Errors)
[Mit einer Manager-Sitzung arbeiten](DE-Session-Workflow)
