# UO.VendorMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Verwendet einen Verkäufer oder registriert einen dauerhaften menu hook.

## Genaue Syntax

```text
UO.VendorMenu(menu:Any, choice:Any) -> Unit
UO.VendorMenu(vendor:Any) -> Unit
```

## Parameter

- `vendor` — Formular mit einem Argument: serial/Alias des Verkäuferobjekts.
- `menu` — Ein Formular mit zwei Argumenten: einem Titel und einem Element menu, beide als Text. Dies ist eine andere Operation; Das erste Argument ist nicht serial.
- `choice` — Ein Formular mit zwei Argumenten: einem Titel und einem Element menu, beide als Text. Dies ist eine andere Operation; Das erste Argument ist nicht serial.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Ein Argument nennt bridge.UseObject. Die beiden Argumente rufen bridge.AddMenuHook(menu,choice,true) auf, wobei true hook iterierbar bedeutet.
- Kauft oder verkauft nicht automatisch. Das Öffnen und Auswählen von Menüs wird vom Server bestimmt; Das registrierte hook ist bis auf Widerruf für die folgenden anwendbaren Menüs gültig.
- Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Verwendet einen Verkäufer oder registriert einen dauerhaften menu hook.

Ein Argument nennt bridge.UseObject. Die beiden Argumente rufen bridge.AddMenuHook(menu,choice,true) auf, wobei true hook iterierbar bedeutet.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

Ein Argument nennt bridge.UseObject. Die beiden Argumente rufen bridge.AddMenuHook(menu,choice,true) auf, wobei true hook iterierbar bedeutet.

Kauft oder verkauft nicht automatisch. Das Öffnen und Auswählen von Menüs wird vom Server bestimmt; Das registrierte hook ist bis auf Widerruf für die folgenden anwendbaren Menüs gültig.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `AddMenuHook`.

#### 3. UseObject

Kauft oder verkauft nicht automatisch. Das Öffnen und Auswählen von Menüs wird vom Server bestimmt; Das registrierte hook ist bis auf Widerruf für die folgenden anwendbaren Menüs gültig.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseObject`.

#### 4. ProcessMenuHooks

Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `ProcessMenuHooks`.

#### 5. TrySelectYokoItem

Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

Projektquelle: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; Funktion `TrySelectYokoItem`.

#### 6. Select

Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

Projektquelle: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; Funktion `Select`.

Kauft oder verkauft nicht automatisch. Das Öffnen und Auswählen von Menüs wird vom Server bestimmt; Das registrierte hook ist bis auf Widerruf für die folgenden anwendbaren Menüs gültig.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Verwendet einen Verkäufer oder registriert einen dauerhaften menu hook.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Verwendet einen Verkäufer oder registriert einen dauerhaften menu hook.

    # Verwendet einen Verkäufer oder registriert einen dauerhaften menu hook.
    If UO.Exists("lasttarget") Then
        UO.VendorMenu("lasttarget")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Verwendet einen Verkäufer oder registriert einen dauerhaften menu hook.

### Explizite Option

```vb
# Explizite Option
#
# Verwendet einen Verkäufer oder registriert einen dauerhaften menu hook.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ein Argument nennt bridge.UseObject. Zwei Argumente rufen
    # bridge.AddMenuHook(menu,choice,true), wobei true wiederholbares hook bedeutet.

    # Ein Argument nennt bridge.UseObject. Die beiden Argumente rufen bridge.AddMenuHook(menu,choice,true) auf, wobei true hook iterierbar bedeutet.
    UO.VendorMenu("Vendor", "Buy")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ein Argument nennt bridge.UseObject. Die beiden Argumente rufen bridge.AddMenuHook(menu,choice,true) auf, wobei true hook iterierbar bedeutet.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Verwendet einen Verkäufer oder registriert einen dauerhaften menu hook.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Kauft oder verkauft nicht automatisch. Das Öffnen und Auswählen von Menüs wird vom Server bestimmt;
    # Das registrierte hook ist bis auf Widerruf für die folgenden anwendbaren Menüs gültig.

    # Kauft oder verkauft nicht automatisch. Das Öffnen und Auswählen von Menüs wird vom Server bestimmt; Das registrierte hook ist bis auf Widerruf für die folgenden anwendbaren Menüs gültig.
    UO.VendorMenu("Vendor", "Buy")
    UO.Print(UO.MenuHookPresent())
    UO.CancelMenu()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Kauft oder verkauft nicht automatisch. Das Öffnen und Auswählen von Menüs wird vom Server bestimmt; Das registrierte hook ist bis auf Widerruf für die folgenden anwendbaren Menüs gültig.

---

[ru](API-UO-VendorMenu) · [en](API-UO-VendorMenu-en) · [uk](API-UO-VendorMenu-uk) · [de](API-UO-VendorMenu-de) · [fr](API-UO-VendorMenu-fr) · [it](API-UO-VendorMenu-it) · [es](API-UO-VendorMenu-es) · [zh-tw](API-UO-VendorMenu-zh-tw) · [ja](API-UO-VendorMenu-ja) · [ko](API-UO-VendorMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
