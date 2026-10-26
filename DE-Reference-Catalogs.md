[Українська](Reference-Catalogs) · [Русский](RU-Reference-Catalogs) · [English](EN-Reference-Catalogs) · [Deutsch](DE-Reference-Catalogs) · [Français](FR-Reference-Catalogs) · [Italiano](IT-Reference-Catalogs) · [Español](ES-Reference-Catalogs) · [繁體中文](ZH-TW-Reference-Catalogs) · [日本語](JA-Reference-Catalogs) · [한국어](KO-Reference-Catalogs)

# Kataloge: Was kann in den Parametern angegeben werden?

[Home](DE-Home) · [API nach Aufgabe](DE-UO-API-by-Topic) · [Alle Befehle A–Z](DE-Runtime-API-Alphabetical-Index)

Wählen Sie, was Sie tun möchten. Der Katalog enthält echte Namen und Bedeutungen; Folgen Sie dem Link zum Befehl – ​​seiner Syntax, Parameter, Ergebnis und vollständigen Beispielen.

| Problem | Wohin gehen | Was finden Sie |
| --- | --- | --- |
| Zauber wirken | [Alle Zauber](DE-Spell-Catalog) | 182 Aufzeichnungen von acht Schulen, genaue Namen, global ID, Wörter, Reagenzien und Herausforderung Cast |
| Wähle eine Zauberschule | [Magie](DE-Spells-Magery) · [Nekromantie](DE-Spells-Necromancy) · [Ritterlichkeit](DE-Spells-Chivalry) · [Bushido](DE-Spells-Bushido) · [Ninjitsu](DE-Spells-Ninjitsu) · [Zauberkunst](DE-Spells-Spellweaving) · [Mystik](DE-Spells-Mysticism) · [Meisterschaft](DE-Spells-Mastery) | Separate Auswahlliste der ausgewählten Schule |
| Fertigkeit nutzen oder testen | [Fähigkeiten](DE-Skill-Catalog) | Alle UseSkill-Wörterbuchnamen, Aktivierungs- und Leseunterschiede, Indizes und Beispiele |
| Waren kaufen oder verkaufen | [Store-Einträge](DE-Shop-Lists) | So richten Sie Regeln ein, eröffnen ein Geschäft und bearbeiten ein Angebot. Wie unterscheiden sich die Regeln von GetShopList |
| Artikel oder Container auswählen | [Gegenstände](DE-UO-Topic-items) · [Ziele](DE-UO-Topic-targeting) | Seriell, type, Container und Targeting-Aktionen |
| Konstante oder Schicht verstehen | [Konstanten und Sonderwerte](DE-Constants-and-Special-Values) | Ausrüstungsebenen, Objektnamen, Richtungen und Sonderwerte |

## Oft unverständliche Situationen

- **Ich möchte mich verstecken:** [UseSkill("Verstecken")](DE-UO-Topic-skills#uouseskill-1). Fügen Sie dazu weder self noch Distanz oder Bekanntheit hinzu.
- **Ich möchte die Fertigkeit auf einen Charakter übertragen:** [UseSkill](DE-UO-Topic-skills#uouseskill-1) nimmt einen Namen an; Das Ziel bereitet WaitTargetObject separat vor.
- **Ich möchte einen Bewegungszauber verwenden:** [Cast](DE-UO-Topic-magic#uocast-1) übernimmt den Namen aus [Zauberkatalog](DE-Spell-Catalog); Legen Sie für die Rune [Ziel](DE-UO-Topic-targeting#uowaittargetobject-1) separat fest.
- **Ich möchte den Flug überprüfen:** [Flying](DE-UO-Topic-character#uoflying) liest den Status; [ToggleFly](DE-UO-Topic-character-Part-4#uotogglefly) fordert den Wechsel an.
- **Ich möchte mehrere Berühmtheiten gleichzeitig:** [FindNotoriety](DE-UO-Topic-search-Part-2#uofindnotoriety) erklärt die Maske 5|6; Cast akzeptiert solche Filter nicht.


[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [API](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes)
