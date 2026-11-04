[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# Ausführungszustand und Spieleinstellungen — 2

[Home](DE-Home) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

[1](DE-UO-Topic-gameplay-settings) · [2](DE-UO-Topic-gameplay-settings-Part-2) · [3](DE-UO-Topic-gameplay-settings-Part-3)

- [UO.BackNewbieAutoBuyDelay](#uobacknewbieautobuydelay) — Verzögerung automatischer Käufe.
- [UO.BackNewbieAutoBuyEnabled](#uobacknewbieautobuyenabled) — automatisches Kaufen.
- [UO.BackNewbieAutoBuyLists](#uobacknewbieautobuylists) — Listen mit Kaufregeln.
- [UO.BackNewbieAutoBuyRules](#uobacknewbieautobuyrules) — Kaufregeln.
- [UO.BackNewbieAutoLootBagSerial](#uobacknewbieautolootbagserial) — Zieltasche für Beute.
- [UO.BackNewbieAutoLootDelay](#uobacknewbieautolootdelay) — Verzögerung beim Beutesammeln.
- [UO.BackNewbieAutoLootEnabled](#uobacknewbieautolootenabled) — automatisches Beutesammeln.
- [UO.BackNewbieAutoLootFromGround](#uobacknewbieautolootfromground) — Beute vom Boden aufnehmen.
- [UO.BackNewbieAutoLootLists](#uobacknewbieautolootlists) — Listen mit Beuteregeln.
- [UO.BackNewbieAutoLootRange](#uobacknewbieautolootrange) — Suchradius für Beute.
- [UO.BackNewbieAutoLootRules](#uobacknewbieautolootrules) — Beuteregeln.
- [UO.BackNewbieAutoSellDelay](#uobacknewbieautoselldelay) — Verzögerung automatischer Verkäufe.
- [UO.BackNewbieAutoSellEnabled](#uobacknewbieautosellenabled) — automatisches Verkaufen.
- [UO.BackNewbieAutoSellLists](#uobacknewbieautoselllists) — Listen mit Verkaufsregeln.
- [UO.BackNewbieAutoSellRules](#uobacknewbieautosellrules) — Verkaufsregeln.

---

<a name="uo-backnewbieautobuydelay"></a>
## UO.BackNewbieAutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay)

<a name="uo-backnewbieautobuydelay-signatures"></a>
### C#-Signaturen

```csharp
int UO.BackNewbieAutoBuyDelay();
void UO.BackNewbieAutoBuyDelay(int value);
```

<a name="uo-backnewbieautobuydelay-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Verzögerung automatischer Käufe.

<a name="uo-backnewbieautobuydelay-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | Verzögerung automatischer Käufe. Millisekunden. Der Wert wird auf 0…65535 begrenzt. |

Keine Parameter. → getter.

<a name="uo-backnewbieautobuydelay-returns"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `3`.

<a name="uo-backnewbieautobuydelay-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuydelay-behavior"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautobuydelay-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.BackNewbieAutoBuyDelay();
UO.Print("BackNewbieAutoBuyDelay: " + current);
```

```csharp
UO.BackNewbieAutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-backnewbieautobuydelay-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoBuyDelay
,BackNewbieAutoBuyDelay 250
```

<a name="uo-backnewbieautobuydelay-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuyenabled"></a>
## UO.BackNewbieAutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled)

<a name="uo-backnewbieautobuyenabled-signatures"></a>
### C#-Signaturen

```csharp
bool UO.BackNewbieAutoBuyEnabled();
void UO.BackNewbieAutoBuyEnabled(bool value);
```

<a name="uo-backnewbieautobuyenabled-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — automatisches Kaufen.

<a name="uo-backnewbieautobuyenabled-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="uo-backnewbieautobuyenabled-returns"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="uo-backnewbieautobuyenabled-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuyenabled-behavior"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-backnewbieautobuyenabled-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.BackNewbieAutoBuyEnabled();
UO.Print("BackNewbieAutoBuyEnabled: " + current);
```

```csharp
UO.BackNewbieAutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.BackNewbieAutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautobuyenabled-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoBuyEnabled
,BackNewbieAutoBuyEnabled true
```

<a name="uo-backnewbieautobuyenabled-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuylists"></a>
## UO.BackNewbieAutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

<a name="uo-backnewbieautobuylists-signatures"></a>
### C#-Signaturen

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoBuyLists();
void UO.BackNewbieAutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautobuylists-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Listen mit Kaufregeln.

<a name="uo-backnewbieautobuylists-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben. |

Keine Parameter. → getter.

<a name="uo-backnewbieautobuylists-returns"></a>
### Rückgabewert

`GameplayRuleList[]` — C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Standardwert: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautobuylists-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuylists-behavior"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

<a name="uo-backnewbieautobuylists-fields"></a>
### Felder eines Elements

| C# / JSON | Typ | Bedeutung |
| --- | --- | --- |
| `Id` / `id` | `string` | Listen-ID; anfangs default. |
| `Name` / `name` | `string` | Anzeigetext, kein Namensfilter. |
| `Enabled` / `enabled` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |


<a name="uo-backnewbieautobuylists-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
foreach (var list in UO.BackNewbieAutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoBuyLists().Length);
```

<a name="uo-backnewbieautobuylists-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoBuyLists
,BackNewbieAutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautobuylists-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautobuyrules"></a>
## UO.BackNewbieAutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

<a name="uo-backnewbieautobuyrules-signatures"></a>
### C#-Signaturen

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoBuyRules();
void UO.BackNewbieAutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautobuyrules-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Kaufregeln.

<a name="uo-backnewbieautobuyrules-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben. |

Keine Parameter. → getter.

<a name="uo-backnewbieautobuyrules-returns"></a>
### Rückgabewert

`GameplayItemRule[]` — C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Standardwert: `[]`.

<a name="uo-backnewbieautobuyrules-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuyrules-behavior"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

<a name="uo-backnewbieautobuyrules-fields"></a>
### Felder eines Elements

| C# / JSON | Typ | Bedeutung |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | Listen-ID; anfangs default. |
| `Name` / `name` | `string` | Anzeigetext, kein Namensfilter. |
| `Graphic` / `graphic` | `ushort` | Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial. |
| `Hue` / `hue` | `ushort` | Exakte Farbe 0…65535 bei AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true akzeptiert jede Farbe. |
| `Amount` / `amount` | `ushort` | 0 bedeutet den ganzen verfügbaren Stapel, sonst Mengenlimit. Beim Händler gilt es für alle passenden Zeilen dieser Regel in einem Angebot. |
| `MaxPrice` / `max_price` | `uint` | Maximaler Stückpreis eines Händlerangebots; 0 ist unbegrenzt. Für Beute unbenutzt. |
| `MatchName` / `match_name` | `string` | Optionaler Namensteil ohne Beachtung der Großschreibung; leer erlaubt jeden Namen. |
| `Enabled` / `enabled` | `bool` | Die Regel gilt nur bei true und wenn ihre Liste ebenfalls Enabled=true hat. |


<a name="uo-backnewbieautobuyrules-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.BackNewbieAutoBuyRules().Length);
```

<a name="uo-backnewbieautobuyrules-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoBuyRules
,BackNewbieAutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautobuyrules-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyLists](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautolootbagserial"></a>
## UO.BackNewbieAutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial)

<a name="uo-backnewbieautolootbagserial-signatures"></a>
### C#-Signaturen

```csharp
uint UO.BackNewbieAutoLootBagSerial();
void UO.BackNewbieAutoLootBagSerial(uint value);
```

<a name="uo-backnewbieautolootbagserial-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Zieltasche für Beute.

<a name="uo-backnewbieautolootbagserial-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `uint` | Serial eines geladenen Behälters; `0` bezeichnet den aktuellen Rucksack. Ein unbekannter oder ungeeigneter Behälter wird durch Setzen nicht zugänglich. |

Keine Parameter. → getter.

<a name="uo-backnewbieautolootbagserial-returns"></a>
### Rückgabewert

`uint` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `0`.

<a name="uo-backnewbieautolootbagserial-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootbagserial-behavior"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-backnewbieautolootbagserial-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
uint current = UO.BackNewbieAutoLootBagSerial();
UO.Print("BackNewbieAutoLootBagSerial: " + current);
```

```csharp
UO.BackNewbieAutoLootBagSerial(0u);
uint configuredBag = UO.BackNewbieAutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="uo-backnewbieautolootbagserial-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoLootBagSerial
,BackNewbieAutoLootBagSerial 0u
```

<a name="uo-backnewbieautolootbagserial-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootdelay"></a>
## UO.BackNewbieAutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay)

<a name="uo-backnewbieautolootdelay-signatures"></a>
### C#-Signaturen

```csharp
int UO.BackNewbieAutoLootDelay();
void UO.BackNewbieAutoLootDelay(int value);
```

<a name="uo-backnewbieautolootdelay-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Verzögerung beim Beutesammeln.

<a name="uo-backnewbieautolootdelay-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | Verzögerung beim Beutesammeln. Millisekunden. Der Wert wird auf 0…10000 begrenzt. |

Keine Parameter. → getter.

<a name="uo-backnewbieautolootdelay-returns"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `600`.

<a name="uo-backnewbieautolootdelay-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootdelay-behavior"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautolootdelay-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.BackNewbieAutoLootDelay();
UO.Print("BackNewbieAutoLootDelay: " + current);
```

```csharp
UO.BackNewbieAutoLootDelay(750);
UO.Print("Applied: " + UO.BackNewbieAutoLootDelay());
```

<a name="uo-backnewbieautolootdelay-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoLootDelay
,BackNewbieAutoLootDelay 750
```

<a name="uo-backnewbieautolootdelay-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootenabled"></a>
## UO.BackNewbieAutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled)

<a name="uo-backnewbieautolootenabled-signatures"></a>
### C#-Signaturen

```csharp
bool UO.BackNewbieAutoLootEnabled();
void UO.BackNewbieAutoLootEnabled(bool value);
```

<a name="uo-backnewbieautolootenabled-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — automatisches Beutesammeln.

<a name="uo-backnewbieautolootenabled-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="uo-backnewbieautolootenabled-returns"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="uo-backnewbieautolootenabled-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootenabled-behavior"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`YokoGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-backnewbieautolootenabled-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.BackNewbieAutoLootEnabled();
UO.Print("BackNewbieAutoLootEnabled: " + current);
```

```csharp
UO.BackNewbieAutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.BackNewbieAutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautolootenabled-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoLootEnabled
,BackNewbieAutoLootEnabled true
```

<a name="uo-backnewbieautolootenabled-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootfromground"></a>
## UO.BackNewbieAutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground)

<a name="uo-backnewbieautolootfromground-signatures"></a>
### C#-Signaturen

```csharp
bool UO.BackNewbieAutoLootFromGround();
void UO.BackNewbieAutoLootFromGround(bool value);
```

<a name="uo-backnewbieautolootfromground-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Beute vom Boden aufnehmen.

<a name="uo-backnewbieautolootfromground-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="uo-backnewbieautolootfromground-returns"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="uo-backnewbieautolootfromground-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootfromground-behavior"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootfromground-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.BackNewbieAutoLootFromGround();
UO.Print("BackNewbieAutoLootFromGround: " + current);
```

```csharp
UO.BackNewbieAutoLootFromGround(true);
UO.BackNewbieAutoLootRange(2);
UO.Print("Ground sources: " + UO.BackNewbieAutoLootFromGround());
```

<a name="uo-backnewbieautolootfromground-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoLootFromGround
,BackNewbieAutoLootFromGround true
```

<a name="uo-backnewbieautolootfromground-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootlists"></a>
## UO.BackNewbieAutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

<a name="uo-backnewbieautolootlists-signatures"></a>
### C#-Signaturen

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoLootLists();
void UO.BackNewbieAutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautolootlists-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Listen mit Beuteregeln.

<a name="uo-backnewbieautolootlists-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben. |

Keine Parameter. → getter.

<a name="uo-backnewbieautolootlists-returns"></a>
### Rückgabewert

`GameplayRuleList[]` — C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Standardwert: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautolootlists-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootlists-behavior"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

<a name="uo-backnewbieautolootlists-fields"></a>
### Felder eines Elements

| C# / JSON | Typ | Bedeutung |
| --- | --- | --- |
| `Id` / `id` | `string` | Listen-ID; anfangs default. |
| `Name` / `name` | `string` | Anzeigetext, kein Namensfilter. |
| `Enabled` / `enabled` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |


<a name="uo-backnewbieautolootlists-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
foreach (var list in UO.BackNewbieAutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoLootLists().Length);
```

<a name="uo-backnewbieautolootlists-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoLootLists
,BackNewbieAutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautolootlists-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrange"></a>
## UO.BackNewbieAutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange)

<a name="uo-backnewbieautolootrange-signatures"></a>
### C#-Signaturen

```csharp
int UO.BackNewbieAutoLootRange();
void UO.BackNewbieAutoLootRange(int value);
```

<a name="uo-backnewbieautolootrange-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Suchradius für Beute.

<a name="uo-backnewbieautolootrange-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | Suchradius für Beute. Weltkacheln. Der Wert wird auf 0…30 begrenzt. |

Keine Parameter. → getter.

<a name="uo-backnewbieautolootrange-returns"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `2`.

<a name="uo-backnewbieautolootrange-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootrange-behavior"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootrange-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.BackNewbieAutoLootRange();
UO.Print("BackNewbieAutoLootRange: " + current);
```

```csharp
UO.BackNewbieAutoLootRange(3);
UO.Print("Applied: " + UO.BackNewbieAutoLootRange());
```

<a name="uo-backnewbieautolootrange-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoLootRange
,BackNewbieAutoLootRange 3
```

<a name="uo-backnewbieautolootrange-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrules"></a>
## UO.BackNewbieAutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

<a name="uo-backnewbieautolootrules-signatures"></a>
### C#-Signaturen

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoLootRules();
void UO.BackNewbieAutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautolootrules-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Beuteregeln.

<a name="uo-backnewbieautolootrules-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben. |

Keine Parameter. → getter.

<a name="uo-backnewbieautolootrules-returns"></a>
### Rückgabewert

`GameplayItemRule[]` — C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Standardwert: `[]`.

<a name="uo-backnewbieautolootrules-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootrules-behavior"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

<a name="uo-backnewbieautolootrules-fields"></a>
### Felder eines Elements

| C# / JSON | Typ | Bedeutung |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | Listen-ID; anfangs default. |
| `Name` / `name` | `string` | Anzeigetext, kein Namensfilter. |
| `Graphic` / `graphic` | `ushort` | Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial. |
| `Hue` / `hue` | `ushort` | Exakte Farbe 0…65535 bei AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true akzeptiert jede Farbe. |
| `Amount` / `amount` | `ushort` | 0 bedeutet den ganzen verfügbaren Stapel, sonst Mengenlimit. Beim Händler gilt es für alle passenden Zeilen dieser Regel in einem Angebot. |
| `MaxPrice` / `max_price` | `uint` | Maximaler Stückpreis eines Händlerangebots; 0 ist unbegrenzt. Für Beute unbenutzt. |
| `MatchName` / `match_name` | `string` | Optionaler Namensteil ohne Beachtung der Großschreibung; leer erlaubt jeden Namen. |
| `Enabled` / `enabled` | `bool` | Die Regel gilt nur bei true und wenn ihre Liste ebenfalls Enabled=true hat. |


<a name="uo-backnewbieautolootrules-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.BackNewbieAutoLootRules().Length);
```

<a name="uo-backnewbieautolootrules-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoLootRules
,BackNewbieAutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautolootrules-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootLists](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautoselldelay"></a>
## UO.BackNewbieAutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay)

<a name="uo-backnewbieautoselldelay-signatures"></a>
### C#-Signaturen

```csharp
int UO.BackNewbieAutoSellDelay();
void UO.BackNewbieAutoSellDelay(int value);
```

<a name="uo-backnewbieautoselldelay-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Verzögerung automatischer Verkäufe.

<a name="uo-backnewbieautoselldelay-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | Verzögerung automatischer Verkäufe. Millisekunden. Der Wert wird auf 0…65535 begrenzt. |

Keine Parameter. → getter.

<a name="uo-backnewbieautoselldelay-returns"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `3`.

<a name="uo-backnewbieautoselldelay-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautoselldelay-behavior"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautoselldelay-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.BackNewbieAutoSellDelay();
UO.Print("BackNewbieAutoSellDelay: " + current);
```

```csharp
UO.BackNewbieAutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-backnewbieautoselldelay-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoSellDelay
,BackNewbieAutoSellDelay 250
```

<a name="uo-backnewbieautoselldelay-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellenabled"></a>
## UO.BackNewbieAutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled)

<a name="uo-backnewbieautosellenabled-signatures"></a>
### C#-Signaturen

```csharp
bool UO.BackNewbieAutoSellEnabled();
void UO.BackNewbieAutoSellEnabled(bool value);
```

<a name="uo-backnewbieautosellenabled-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — automatisches Verkaufen.

<a name="uo-backnewbieautosellenabled-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="uo-backnewbieautosellenabled-returns"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="uo-backnewbieautosellenabled-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautosellenabled-behavior"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-backnewbieautosellenabled-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.BackNewbieAutoSellEnabled();
UO.Print("BackNewbieAutoSellEnabled: " + current);
```

```csharp
UO.BackNewbieAutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.BackNewbieAutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautosellenabled-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoSellEnabled
,BackNewbieAutoSellEnabled true
```

<a name="uo-backnewbieautosellenabled-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautoselllists"></a>
## UO.BackNewbieAutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists)

<a name="uo-backnewbieautoselllists-signatures"></a>
### C#-Signaturen

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoSellLists();
void UO.BackNewbieAutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautoselllists-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Listen mit Verkaufsregeln.

<a name="uo-backnewbieautoselllists-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben. |

Keine Parameter. → getter.

<a name="uo-backnewbieautoselllists-returns"></a>
### Rückgabewert

`GameplayRuleList[]` — C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Standardwert: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautoselllists-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautoselllists-behavior"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

<a name="uo-backnewbieautoselllists-fields"></a>
### Felder eines Elements

| C# / JSON | Typ | Bedeutung |
| --- | --- | --- |
| `Id` / `id` | `string` | Listen-ID; anfangs default. |
| `Name` / `name` | `string` | Anzeigetext, kein Namensfilter. |
| `Enabled` / `enabled` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |


<a name="uo-backnewbieautoselllists-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
foreach (var list in UO.BackNewbieAutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoSellLists().Length);
```

<a name="uo-backnewbieautoselllists-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoSellLists
,BackNewbieAutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautoselllists-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellrules"></a>
## UO.BackNewbieAutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules)

<a name="uo-backnewbieautosellrules-signatures"></a>
### C#-Signaturen

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoSellRules();
void UO.BackNewbieAutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautosellrules-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Verkaufsregeln.

<a name="uo-backnewbieautosellrules-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben. |

Keine Parameter. → getter.

<a name="uo-backnewbieautosellrules-returns"></a>
### Rückgabewert

`GameplayItemRule[]` — C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Standardwert: `[]`.

<a name="uo-backnewbieautosellrules-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-backnewbieautosellrules-behavior"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

<a name="uo-backnewbieautosellrules-fields"></a>
### Felder eines Elements

| C# / JSON | Typ | Bedeutung |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | Listen-ID; anfangs default. |
| `Name` / `name` | `string` | Anzeigetext, kein Namensfilter. |
| `Graphic` / `graphic` | `ushort` | Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial. |
| `Hue` / `hue` | `ushort` | Exakte Farbe 0…65535 bei AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true akzeptiert jede Farbe. |
| `Amount` / `amount` | `ushort` | 0 bedeutet den ganzen verfügbaren Stapel, sonst Mengenlimit. Beim Händler gilt es für alle passenden Zeilen dieser Regel in einem Angebot. |
| `MaxPrice` / `max_price` | `uint` | Maximaler Stückpreis eines Händlerangebots; 0 ist unbegrenzt. Für Beute unbenutzt. |
| `MatchName` / `match_name` | `string` | Optionaler Namensteil ohne Beachtung der Großschreibung; leer erlaubt jeden Namen. |
| `Enabled` / `enabled` | `bool` | Die Regel gilt nur bei true und wenn ihre Liste ebenfalls Enabled=true hat. |


<a name="uo-backnewbieautosellrules-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.BackNewbieAutoSellRules().Length);
```

<a name="uo-backnewbieautosellrules-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,BackNewbieAutoSellRules
,BackNewbieAutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautosellrules-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)
