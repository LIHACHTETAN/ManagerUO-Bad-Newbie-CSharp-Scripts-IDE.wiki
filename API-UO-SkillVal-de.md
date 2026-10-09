# UO.SkillVal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den legacy-Fertigkeitswert oder dessen Modus/Erhöhung.

## Genaue Syntax

```text
UO.SkillVal(skill:Any, variant:Any) -> Integer
UO.SkillVal(skillName:String) -> Integer
```

## Parameter

- `variant` — Optional Integer: 0 – effektiver Wert (Standard), 1 – Basiswert, 2 – Erhöhung des Basiswerts ab dem ersten Lesen dieser Fertigkeit in runtime, 3 – Blockierungsmodus.
- `skillName` — Name aus dem Laufzeitwörterbuch skillNameToSkillId, etwa "Mining". Groß-/Kleinschreibung wird ignoriert, Leerzeichen werden nicht entfernt und _ nicht ersetzt. Zahlentext ist in dieser Legacy-Funktion kein Index; unbekannte Namen liefern eine Meldung und 0.
- `skill` — Name aus dem Laufzeitwörterbuch skillNameToSkillId, etwa "Mining". Groß-/Kleinschreibung wird ignoriert, Leerzeichen werden nicht entfernt und _ nicht ersetzt. Zahlentext ist in dieser Legacy-Funktion kein Index; unbekannte Namen liefern eine Meldung und 0.

## Rückgabewert

Integer: Varianten 0/1/2 liefern Zehntelpunkte (951 = 95.1); Variante 3 liefert Sperrmodus 0/1/2 oder -1 bei fehlendem Spieler/Skill. Unbekannter Name oder Variante: 0. Variante 2 kann negativ werden, wenn base unter den gespeicherten Laufzeit-baseline fällt, auch ohne Spieler bei base=0. Kein Boolean.

## Verhalten

- Vor der Auswahl von variant wird SkillBaseVal übernommen und, wenn der Skill zum ersten Mal gelesen wird, baseline gespeichert. Daher legt bereits die Lektüre von variant=0/1/3 den Ausgangspunkt für zukünftiges Wachstum fest: variant=2.
- Ein ungültiger variant zeigt eine Meldung an und gibt 0 aus, aber baseline wurde möglicherweise bereits erstellt. Die GetSkillValue/GetSkillCurrentValue-Werte werden mit Decimal-Brillen gemessen und haben eine andere Skala.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. SkillVal

Liest den legacy-Fertigkeitswert oder dessen Modus/Erhöhung.

Vor der Auswahl von variant wird SkillBaseVal übernommen und, wenn der Skill zum ersten Mal gelesen wird, baseline gespeichert. Daher legt bereits die Lektüre von variant=0/1/3 den Ausgangspunkt für zukünftiges Wachstum fest: variant=2.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SkillVal`.

#### 2. ConvertSkillName

Vor der Auswahl von variant wird SkillBaseVal übernommen und, wenn der Skill zum ersten Mal gelesen wird, baseline gespeichert. Daher legt bereits die Lektüre von variant=0/1/3 den Ausgangspunkt für zukünftiges Wachstum fest: variant=2.

Ein ungültiger variant zeigt eine Meldung an und gibt 0 aus, aber baseline wurde möglicherweise bereits erstellt. Die GetSkillValue/GetSkillCurrentValue-Werte werden mit Decimal-Brillen gemessen und haben eine andere Skala.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ConvertSkillName`.

#### 3. SkillVal

Ein ungültiger variant zeigt eine Meldung an und gibt 0 aus, aber baseline wurde möglicherweise bereits erstellt. Die GetSkillValue/GetSkillCurrentValue-Werte werden mit Decimal-Brillen gemessen und haben eine andere Skala.

Integer: Varianten 0/1/2 liefern Zehntelpunkte (951 = 95.1); Variante 3 liefert Sperrmodus 0/1/2 oder -1 bei fehlendem Spieler/Skill. Unbekannter Name oder Variante: 0. Variante 2 kann negativ werden, wenn base unter den gespeicherten Laufzeit-baseline fällt, auch ohne Spieler bei base=0. Kein Boolean.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SkillVal`.

#### 4. SkillBaseVal

Ein ungültiger variant zeigt eine Meldung an und gibt 0 aus, aber baseline wurde möglicherweise bereits erstellt. Die GetSkillValue/GetSkillCurrentValue-Werte werden mit Decimal-Brillen gemessen und haben eine andere Skala.

Integer: Varianten 0/1/2 liefern Zehntelpunkte (951 = 95.1); Variante 3 liefert Sperrmodus 0/1/2 oder -1 bei fehlendem Spieler/Skill. Unbekannter Name oder Variante: 0. Variante 2 kann negativ werden, wenn base unter den gespeicherten Laufzeit-baseline fällt, auch ohne Spieler bei base=0. Kein Boolean.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SkillBaseVal`.

#### 5. SkillLockVal

Name aus dem Laufzeitwörterbuch skillNameToSkillId, etwa "Mining". Groß-/Kleinschreibung wird ignoriert, Leerzeichen werden nicht entfernt und _ nicht ersetzt. Zahlentext ist in dieser Legacy-Funktion kein Index; unbekannte Namen liefern eine Meldung und 0.

Integer: Varianten 0/1/2 liefern Zehntelpunkte (951 = 95.1); Variante 3 liefert Sperrmodus 0/1/2 oder -1 bei fehlendem Spieler/Skill. Unbekannter Name oder Variante: 0. Variante 2 kann negativ werden, wenn base unter den gespeicherten Laufzeit-baseline fällt, auch ohne Spieler bei base=0. Kein Boolean.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SkillLockVal`.

Integer: Varianten 0/1/2 liefern Zehntelpunkte (951 = 95.1); Variante 3 liefert Sperrmodus 0/1/2 oder -1 bei fehlendem Spieler/Skill. Unbekannter Name oder Variante: 0. Variante 2 kann negativ werden, wenn base unter den gespeicherten Laufzeit-baseline fällt, auch ohne Spieler bei base=0. Kein Boolean.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest den legacy-Fertigkeitswert oder dessen Modus/Erhöhung.
#
# Integer: Optionen 0/1/2 – ganze Zehntel eines Fertigkeitspunkts (951 bedeutet 95.1); Option 3 - 0/1/2
# (Wachstum/Abnahme/Blockierung). Die unbekannte Fertigkeit/Option gibt 0, also ist es nicht Boolean.

Sub Main()
    # Liest den legacy-Fertigkeitswert oder dessen Modus/Erhöhung.

    # Liest den legacy-Fertigkeitswert oder dessen Modus/Erhöhung.
    UO.Print(UO.SkillVal("Mining"))
    UO.Print(UO.SkillVal("Mining", 1))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den legacy-Fertigkeitswert oder dessen Modus/Erhöhung.

### Explizite Option

```vb
# Explizite Option
#
# Liest den legacy-Fertigkeitswert oder dessen Modus/Erhöhung.
#
# Integer: Optionen 0/1/2 – ganze Zehntel eines Fertigkeitspunkts (951 bedeutet 95.1); Option 3 - 0/1/2
# (Wachstum/Abnahme/Blockierung). Die unbekannte Fertigkeit/Option gibt 0, also ist es nicht Boolean.

Sub Main()
    # Bevor Sie variant auswählen, nehmen Sie SkillBaseVal und speichern Sie, wenn die Fertigkeit zum ersten Mal gelesen wird
    # baseline. Daher legt bereits die Lektüre von variant=0/1/3 den Ausgangspunkt für zukünftiges Wachstum fest
    # variant=2.

    # Vor der Auswahl von variant wird SkillBaseVal übernommen und, wenn der Skill zum ersten Mal gelesen wird, baseline gespeichert. Daher legt bereits die Lektüre von variant=0/1/3 den Ausgangspunkt für zukünftiges Wachstum fest: variant=2.
    Dim baseline = UO.SkillVal("Mining", 2)
    UO.Wait(1000)
    UO.Print(UO.SkillVal("Mining", 2) - baseline)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Vor der Auswahl von variant wird SkillBaseVal übernommen und, wenn der Skill zum ersten Mal gelesen wird, baseline gespeichert. Daher legt bereits die Lektüre von variant=0/1/3 den Ausgangspunkt für zukünftiges Wachstum fest: variant=2.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest den legacy-Fertigkeitswert oder dessen Modus/Erhöhung.
#
# Integer: Optionen 0/1/2 – ganze Zehntel eines Fertigkeitspunkts (951 bedeutet 95.1); Option 3 - 0/1/2
# (Wachstum/Abnahme/Blockierung). Die unbekannte Fertigkeit/Option gibt 0, also ist es nicht Boolean.

Sub Main()
    # Ein ungültiger variant zeigt eine Meldung an und gibt 0 aus, aber baseline wurde möglicherweise bereits erstellt. Werte
    # GetSkillValue/GetSkillCurrentValue werden mit Decimal-Brillen gemessen und haben eine andere Skala.

    # Ein ungültiger variant zeigt eine Meldung an und gibt 0 aus, aber baseline wurde möglicherweise bereits erstellt. Die GetSkillValue/GetSkillCurrentValue-Werte werden mit Decimal-Brillen gemessen und haben eine andere Skala.
    Dim lockMode = UO.SkillVal("Mining", 3)
    If lockMode = 2 Then
        UO.Print("Skill locked")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ein ungültiger variant zeigt eine Meldung an und gibt 0 aus, aber baseline wurde möglicherweise bereits erstellt. Die GetSkillValue/GetSkillCurrentValue-Werte werden mit Decimal-Brillen gemessen und haben eine andere Skala.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-SkillVal) · [en](API-UO-SkillVal-en) · [uk](API-UO-SkillVal-uk) · [de](API-UO-SkillVal-de) · [fr](API-UO-SkillVal-fr) · [it](API-UO-SkillVal-it) · [es](API-UO-SkillVal-es) · [zh-tw](API-UO-SkillVal-zh-tw) · [ja](API-UO-SkillVal-ja) · [ko](API-UO-SkillVal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
