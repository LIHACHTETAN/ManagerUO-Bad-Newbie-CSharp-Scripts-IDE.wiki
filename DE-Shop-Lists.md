# Kauf und Verkauf: Regelbesitzer und Händlerangebote

[Українська](Shop-Lists) · [English](EN-Shop-Lists) · [Русский](RU-Shop-Lists) · [Deutsch](DE-Shop-Lists) · [Français](FR-Shop-Lists) · [Italiano](IT-Shop-Lists) · [Español](ES-Shop-Lists) · [繁體中文](ZH-TW-Shop-Lists) · [日本語](JA-Shop-Lists) · [한국어](KO-Shop-Lists)

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Die Skriptautomatik arbeitet während der aktiven Ausführung; Abschluss oder Stop entfernt ihren Controller. Im Beispiel ist 5000 die Wartezeit in Millisekunden, während der Sie das gewünschte NPC-Angebot manuell öffnen. Eine Regel öffnet keinen Handel und bestätigt keinen Kauf.

Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung. Eine neue Regel ist aktiv, eine deaktivierte Liste wird jedoch nicht automatisch aktiviert. Das grafische Profil bleibt unverändert.

-1 oder 65535 bedeutet jede Farbe;0 bedeutet ungefärbt. Für exakte Farben 0…65534 verwenden.

Positives Einheitenlimit pro Angebot, höchstens 65535. Null oder negative Werte entfernen die Regel, anders als Amount=0 im typisierten DTO. Kein gewünschter Rucksackbestand.

Leert Kauf-/Verkaufsregeln dieses Besitzers und deaktiviert beide Automatiken. Listendefinitionen und Beuteregeln bleiben erhalten. Bereits gesendete Serveranfragen werden nicht zurückgenommen.

Standardwert: Buy/Sell `color=-1`, `quantity=1`; Buy `maxPrice=0`, `name=""`.

C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

## Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

### Kaufregeln

```csharp
UO.BackNewbieAutoBuyRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoBuyLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

### Verkaufsregeln

```csharp
UO.BackNewbieAutoSellRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoSellLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
```

### UO.GetShopList

```csharp
foreach (string row in UO.GetShopList())
    UO.Print(row);
```

[UO.AutoBuy](DE-UO-Topic-shops-vendors#uoautobuy) · [UO.AutoBuyEx](DE-UO-Topic-shops-vendors#uoautobuyex) · [UO.AutoSell](DE-UO-Topic-shops-vendors#uoautosell) · [UO.Buy](DE-UO-Topic-shops-vendors#uobuy) · [UO.Sell](DE-UO-Topic-shops-vendors#uosell) · [UO.ClearShopList](DE-UO-Topic-shops-vendors#uoclearshoplist) · [UO.GetShopList](DE-UO-Topic-shops-vendors#uogetshoplist) · [UO.SendShopReply](DE-UO-Topic-shops-vendors#uosendshopreply)
