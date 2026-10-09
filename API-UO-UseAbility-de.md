# UO.UseAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.

## Genaue Syntax

```text
UO.UseAbility(abilityId:Integer) -> Integer
UO.UseAbility(abilityName:String) -> Integer
```

## Parameter

- `abilityName` — Der Fähigkeitsname ist entweder Integer ID 1..AbilityData.Abilities.Length. Namen werden normalisiert: Es werden nur Buchstaben/Zahlen in Großbuchstaben gespeichert und verglichen. Der numerische Text bedeutet ID.
- `abilityId` — Der Fähigkeitsname ist entweder Integer ID 1..AbilityData.Abilities.Length. Namen werden normalisiert: Es werden nur Buchstaben/Zahlen in Großbuchstaben gespeichert und verglichen. Der numerische Text bedeutet ID.

## Rückgabewert

Integer Boolean: 1 – ID entspricht der Haupt-/Sekundärfähigkeit des aktuellen Player und der entsprechende GameActions wird beschworen; 0 – kein Player, unbekannter ID/Name oder die Fähigkeit gehört nicht zur aktuellen Waffe.

## Verhalten

- Die Zeichenfolgenform verwendet ResolveAbility; numerisch sofort bridge.UseAbility. Bridge maskiert 0x80 vor zwei aktuellen Fähigkeiten und passt zu ID und beschwört dann UsePrimaryAbility oder UseSecondaryAbility.
- Hierbei handelt es sich um die Annahme einer lokalen Anfrage, nicht um die Bestätigung eines Treffers, einer mana-Ausgabe oder einer Aktivierung durch den Server. Verfügbar ID lesen GetWeaponAbilities, aktiver Name ist GetActiveAbility.
- GameActions schaltet Auswahlbit 0x80 um. Bei bereits ausgewählter Fähigkeit sendet es ID 0 und hebt die Auswahl auf; sonst löscht es beide Auswahlbits, sendet die gewählte ID und wählt sie lokal. Ein Wiederholungsaufruf kann die Fähigkeit deaktivieren. Die lokale Änderung bestätigt weder einen Treffer noch die Serververarbeitung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. UseAbility

Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.

Die Zeichenfolgenform verwendet ResolveAbility; numerisch sofort bridge.UseAbility. Bridge maskiert 0x80 vor zwei aktuellen Fähigkeiten und passt zu ID und beschwört dann UsePrimaryAbility oder UseSecondaryAbility.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UseAbility`.

#### 2. ResolveClassicUOAbilityId

Die Zeichenfolgenform verwendet ResolveAbility; numerisch sofort bridge.UseAbility. Bridge maskiert 0x80 vor zwei aktuellen Fähigkeiten und passt zu ID und beschwört dann UsePrimaryAbility oder UseSecondaryAbility.

Hierbei handelt es sich um die Annahme einer lokalen Anfrage, nicht um die Bestätigung eines Treffers, einer mana-Ausgabe oder einer Aktivierung durch den Server. Verfügbar ID lesen GetWeaponAbilities, aktiver Name ist GetActiveAbility.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ResolveClassicUOAbilityId`.

#### 3. UseAbility

Hierbei handelt es sich um die Annahme einer lokalen Anfrage, nicht um die Bestätigung eines Treffers, einer mana-Ausgabe oder einer Aktivierung durch den Server. Verfügbar ID lesen GetWeaponAbilities, aktiver Name ist GetActiveAbility.

Integer Boolean: 1 – ID entspricht der Haupt-/Sekundärfähigkeit des aktuellen Player und der entsprechende GameActions wird beschworen; 0 – kein Player, unbekannter ID/Name oder die Fähigkeit gehört nicht zur aktuellen Waffe.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseAbility`.

#### 4. UsePrimaryAbility

GameActions schaltet Auswahlbit 0x80 um. Bei bereits ausgewählter Fähigkeit sendet es ID 0 und hebt die Auswahl auf; sonst löscht es beide Auswahlbits, sendet die gewählte ID und wählt sie lokal. Ein Wiederholungsaufruf kann die Fähigkeit deaktivieren. Die lokale Änderung bestätigt weder einen Treffer noch die Serververarbeitung.

GameActions schaltet Auswahlbit 0x80 um. Bei bereits ausgewählter Fähigkeit sendet es ID 0 und hebt die Auswahl auf; sonst löscht es beide Auswahlbits, sendet die gewählte ID und wählt sie lokal. Ein Wiederholungsaufruf kann die Fähigkeit deaktivieren. Die lokale Änderung bestätigt weder einen Treffer noch die Serververarbeitung.

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `UsePrimaryAbility`.

#### 5. UseSecondaryAbility

GameActions schaltet Auswahlbit 0x80 um. Bei bereits ausgewählter Fähigkeit sendet es ID 0 und hebt die Auswahl auf; sonst löscht es beide Auswahlbits, sendet die gewählte ID und wählt sie lokal. Ein Wiederholungsaufruf kann die Fähigkeit deaktivieren. Die lokale Änderung bestätigt weder einen Treffer noch die Serververarbeitung.

GameActions schaltet Auswahlbit 0x80 um. Bei bereits ausgewählter Fähigkeit sendet es ID 0 und hebt die Auswahl auf; sonst löscht es beide Auswahlbits, sendet die gewählte ID und wählt sie lokal. Ein Wiederholungsaufruf kann die Fähigkeit deaktivieren. Die lokale Änderung bestätigt weder einen Treffer noch die Serververarbeitung.

Projektquelle: `src/ClassicUO.Client/Game/GameActions.cs`; Funktion `UseSecondaryAbility`.

Hierbei handelt es sich um die Annahme einer lokalen Anfrage, nicht um die Bestätigung eines Treffers, einer mana-Ausgabe oder einer Aktivierung durch den Server. Verfügbar ID lesen GetWeaponAbilities, aktiver Name ist GetActiveAbility.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.
#
# Integer Boolean: 1 – ID entsprach der Haupt-/Sekundärfähigkeit des aktuellen Player und
# der entsprechende GameActions wird aufgerufen; 0 – kein Player, unbekannter ID/Name oder Fähigkeit nicht
# gehört zur aktuellen Waffe.

Sub Main()
    # Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.

    # Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.
    UO.Print(UO.UseAbility("Armor Ignore"))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.
#
# Integer Boolean: 1 – ID entsprach der Haupt-/Sekundärfähigkeit des aktuellen Player und
# der entsprechende GameActions wird aufgerufen; 0 – kein Player, unbekannter ID/Name oder Fähigkeit nicht
# gehört zur aktuellen Waffe.

Sub Main()
    # Die Zeichenfolgenform verwendet ResolveAbility; numerisch sofort bridge.UseAbility. Bridge-Masken
    # 0x80 auf zwei aktuellen Fähigkeiten und Übereinstimmungen mit ID, dann ruft UsePrimaryAbility oder auf
    # UseSecondaryAbility.

    # Die Zeichenfolgenform verwendet ResolveAbility; numerisch sofort bridge.UseAbility. Bridge maskiert 0x80 vor zwei aktuellen Fähigkeiten und passt zu ID und beschwört dann UsePrimaryAbility oder UseSecondaryAbility.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.UseAbility(abilities[0]))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Zeichenfolgenform verwendet ResolveAbility; numerisch sofort bridge.UseAbility. Bridge maskiert 0x80 vor zwei aktuellen Fähigkeiten und passt zu ID und beschwört dann UsePrimaryAbility oder UseSecondaryAbility.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.
#
# Integer Boolean: 1 – ID entsprach der Haupt-/Sekundärfähigkeit des aktuellen Player und
# der entsprechende GameActions wird aufgerufen; 0 – kein Player, unbekannter ID/Name oder Fähigkeit nicht
# gehört zur aktuellen Waffe.

Sub Main()
    # Hierbei handelt es sich um die Annahme einer lokalen Anfrage, nicht um die Bestätigung eines Treffers, einer mana-Ausgabe oder einer Aktivierung
    # Server. Verfügbar ID lesen GetWeaponAbilities, aktiver Name ist GetActiveAbility.

    # Hierbei handelt es sich um die Annahme einer lokalen Anfrage, nicht um die Bestätigung eines Treffers, einer mana-Ausgabe oder einer Aktivierung durch den Server. Verfügbar ID lesen GetWeaponAbilities, aktiver Name ist GetActiveAbility.
    Dim id = UO.GetAbilityID("Armor Ignore")
    If id > 0 Then
        Dim accepted = UO.UseAbility(id)
        UO.Print(accepted)
        UO.Print(UO.GetActiveAbility())
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Hierbei handelt es sich um die Annahme einer lokalen Anfrage, nicht um die Bestätigung eines Treffers, einer mana-Ausgabe oder einer Aktivierung durch den Server. Verfügbar ID lesen GetWeaponAbilities, aktiver Name ist GetActiveAbility.

---

[ru](API-UO-UseAbility) · [en](API-UO-UseAbility-en) · [uk](API-UO-UseAbility-uk) · [de](API-UO-UseAbility-de) · [fr](API-UO-UseAbility-fr) · [it](API-UO-UseAbility-it) · [es](API-UO-UseAbility-es) · [zh-tw](API-UO-UseAbility-zh-tw) · [ja](API-UO-UseAbility-ja) · [ko](API-UO-UseAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
