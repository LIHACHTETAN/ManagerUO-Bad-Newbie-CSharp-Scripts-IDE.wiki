# UO.Poison

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Verwendet bei Bedarf die Fertigkeit Poisoning auf ein bestimmtes Ziel.

## Genaue Syntax

```text
UO.Poison() -> Unit
UO.Poison(target:Any) -> Unit
```

## Parameter

- `target` — Optionaler serial/Ziel-Alias. Keine Argumente – nur UseSkill("Poisoning"). Mit Argument - UseSkillAtTarget("Poisoning", target).

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Der registrierte legacy-Befehl ist weder getter Giftresistenz noch Giftstatus. Der Zweig ruft den Skill auf und verwirft ihn 1/0.
- In einem Formular mit einem Ziel prüft UseSkillAtTarget, ob ein positives Ergebnis vorliegt. serial bereitet das Ziel vor, bevor die Fertigkeit angefordert wird. Wenn der Skill nicht akzeptiert wird, wird target abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Verwendet bei Bedarf die Fertigkeit Poisoning auf ein bestimmtes Ziel.

Der registrierte legacy-Befehl ist weder getter Giftresistenz noch Giftstatus. Der Zweig ruft den Skill auf und verwirft ihn 1/0.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. UseSkillAtTarget

Der registrierte legacy-Befehl ist weder getter Giftresistenz noch Giftstatus. Der Zweig ruft den Skill auf und verwirft ihn 1/0.

In einem Formular mit einem Ziel prüft UseSkillAtTarget, ob ein positives Ergebnis vorliegt. serial bereitet das Ziel vor, bevor die Fertigkeit angefordert wird. Wenn der Skill nicht akzeptiert wird, wird target abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UseSkillAtTarget`.

#### 3. UseSkillCore

In einem Formular mit einem Ziel prüft UseSkillAtTarget, ob ein positives Ergebnis vorliegt. serial bereitet das Ziel vor, bevor die Fertigkeit angefordert wird. Wenn der Skill nicht akzeptiert wird, wird target abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UseSkillCore`.

In einem Formular mit einem Ziel prüft UseSkillAtTarget, ob ein positives Ergebnis vorliegt. serial bereitet das Ziel vor, bevor die Fertigkeit angefordert wird. Wenn der Skill nicht akzeptiert wird, wird target abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Verwendet bei Bedarf die Fertigkeit Poisoning auf ein bestimmtes Ziel.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Verwendet bei Bedarf die Fertigkeit Poisoning auf ein bestimmtes Ziel.

    # Verwendet bei Bedarf die Fertigkeit Poisoning auf ein bestimmtes Ziel.
    UO.Poison()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Verwendet bei Bedarf die Fertigkeit Poisoning auf ein bestimmtes Ziel.

### Explizite Option

```vb
# Explizite Option
#
# Verwendet bei Bedarf die Fertigkeit Poisoning auf ein bestimmtes Ziel.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Der registrierte legacy-Befehl ist nicht getter-Giftresistenz oder -Status
    # Vergiftung Der Zweig ruft den Skill auf und verwirft ihn 1/0.

    # Der registrierte legacy-Befehl ist weder getter Giftresistenz noch Giftstatus. Der Zweig ruft den Skill auf und verwirft ihn 1/0.
    If UO.Exists("lasttarget") Then
        UO.Poison("lasttarget")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Der registrierte legacy-Befehl ist weder getter Giftresistenz noch Giftstatus. Der Zweig ruft den Skill auf und verwirft ihn 1/0.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Verwendet bei Bedarf die Fertigkeit Poisoning auf ein bestimmtes Ziel.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Im Formular mit dem Ziel prüft UseSkillAtTarget das positive serial, bereitet das Ziel vor der Anfrage vor
    # Geschicklichkeit; Wenn der Skill nicht akzeptiert wird, wird target abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.

    # In einem Formular mit einem Ziel prüft UseSkillAtTarget, ob ein positives Ergebnis vorliegt. serial bereitet das Ziel vor, bevor die Fertigkeit angefordert wird. Wenn der Skill nicht akzeptiert wird, wird target abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Poison(id)
        UO.Print(UO.Waiting())
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In einem Formular mit einem Ziel prüft UseSkillAtTarget, ob ein positives Ergebnis vorliegt. serial bereitet das Ziel vor, bevor die Fertigkeit angefordert wird. Wenn der Skill nicht akzeptiert wird, wird target abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.

---

[ru](API-UO-Poison) · [en](API-UO-Poison-en) · [uk](API-UO-Poison-uk) · [de](API-UO-Poison-de) · [fr](API-UO-Poison-fr) · [it](API-UO-Poison-it) · [es](API-UO-Poison-es) · [zh-tw](API-UO-Poison-zh-tw) · [ja](API-UO-Poison-ja) · [ko](API-UO-Poison-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
