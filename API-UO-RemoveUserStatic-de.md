# UO.RemoveUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht den Benutzereintrag static um ID.

## Genaue Syntax

```text
UO.RemoveUserStatic(ID:Any) -> Any
```

## Parameter

- `ID` — Integer ID, zurückgegebenes AddUserStatic; nicht graphic/type.

## Rückgabewert

Integer Boolean: 1 – der Eintrag wurde gelöscht, 0 – ID fehlte.

## Verhalten

- Erster state.UserStatics.Remove; Nur wenn der Löschvorgang erfolgreich war, wird bridge.RemoveUserStatic(id) aufgerufen. Das Löschen gilt nicht für standardmäßige statische Kartendateien.
- Die lokale benutzerdefinierte Geometrie wird aus dem aktuellen Status entfernt. Serverelemente und andere ID ändern sich nicht.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Löscht den Benutzereintrag static um ID.

Erster state.UserStatics.Remove; Nur wenn der Löschvorgang erfolgreich war, wird bridge.RemoveUserStatic(id) aufgerufen. Das Löschen gilt nicht für standardmäßige statische Kartendateien.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. RemoveUserStatic

Erster state.UserStatics.Remove; Nur wenn der Löschvorgang erfolgreich war, wird bridge.RemoveUserStatic(id) aufgerufen. Das Löschen gilt nicht für standardmäßige statische Kartendateien.

Integer Boolean: 1 – der Eintrag wurde gelöscht, 0 – ID fehlte.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RemoveUserStatic`.

Die lokale benutzerdefinierte Geometrie wird aus dem aktuellen Status entfernt. Serverelemente und andere ID ändern sich nicht.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Löscht den Benutzereintrag static um ID.
#
# Integer Boolean: 1 – der Eintrag wurde gelöscht, 0 – ID fehlte.

Sub Main()
    # Löscht den Benutzereintrag static um ID.

    # Löscht den Benutzereintrag static um ID.
    UO.Print(UO.RemoveUserStatic(1))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Löscht den Benutzereintrag static um ID.

### Explizite Option

```vb
# Explizite Option
#
# Löscht den Benutzereintrag static um ID.
#
# Integer Boolean: 1 – der Eintrag wurde gelöscht, 0 – ID fehlte.

Sub Main()
    # Erster state.UserStatics.Remove; wird erst aufgerufen, wenn das Löschen erfolgreich war
    # bridge.RemoveUserStatic(id). Das Löschen gilt nicht für standardmäßige statische Kartendateien.

    # Erster state.UserStatics.Remove; Nur wenn der Löschvorgang erfolgreich war, wird bridge.RemoveUserStatic(id) aufgerufen. Das Löschen gilt nicht für standardmäßige statische Kartendateien.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.RemoveUserStatic(1))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Erster state.UserStatics.Remove; Nur wenn der Löschvorgang erfolgreich war, wird bridge.RemoveUserStatic(id) aufgerufen. Das Löschen gilt nicht für standardmäßige statische Kartendateien.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Löscht den Benutzereintrag static um ID.
#
# Integer Boolean: 1 – der Eintrag wurde gelöscht, 0 – ID fehlte.

Sub Main()
    # Die lokale benutzerdefinierte Geometrie wird aus dem aktuellen Status entfernt. Serverartikel und
    # andere ID ändern sich nicht.

    # Die lokale benutzerdefinierte Geometrie wird aus dem aktuellen Status entfernt. Serverelemente und andere ID ändern sich nicht.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        Dim id = records[0][0]
        UO.Print(UO.RemoveUserStatic(id))
        UO.Print(UO.UserStaticExists(id))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die lokale benutzerdefinierte Geometrie wird aus dem aktuellen Status entfernt. Serverelemente und andere ID ändern sich nicht.

---

[ru](API-UO-RemoveUserStatic) · [en](API-UO-RemoveUserStatic-en) · [uk](API-UO-RemoveUserStatic-uk) · [de](API-UO-RemoveUserStatic-de) · [fr](API-UO-RemoveUserStatic-fr) · [it](API-UO-RemoveUserStatic-it) · [es](API-UO-RemoveUserStatic-es) · [zh-tw](API-UO-RemoveUserStatic-zh-tw) · [ja](API-UO-RemoveUserStatic-ja) · [ko](API-UO-RemoveUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
