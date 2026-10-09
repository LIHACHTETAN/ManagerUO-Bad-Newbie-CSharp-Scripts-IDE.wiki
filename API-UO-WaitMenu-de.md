# UO.WaitMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Registriert bis zu drei einmalige menu hooks.

## Genaue Syntax

```text
UO.WaitMenu(MenuCaption:Any, ElementCaption:Any) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String, prompt3:String, choice3:String) -> Unit
UO.WaitMenu(prompt:String, choice:String) -> Unit
```

## Parameter

- `prompt` — Kopfzeilenvorlagenzeile server menu. Paare werden in der Reihenfolge Header, Element übergeben.
- `MenuCaption` — Kopfzeilenvorlagenzeile server menu. Paare werden in der Reihenfolge Header, Element übergeben.
- `prompt1` — Kopfzeilenvorlagenzeile server menu. Paare werden in der Reihenfolge Header, Element übergeben.
- `prompt2` — Kopfzeilenvorlagenzeile server menu. Paare werden in der Reihenfolge Header, Element übergeben.
- `prompt3` — Kopfzeilenvorlagenzeile server menu. Paare werden in der Reihenfolge Header, Element übergeben.
- `choice` — Die Elementauswahlzeile für den entsprechenden Header. Nicht die ID-Tasten des regulären gump.
- `ElementCaption` — Die Elementauswahlzeile für den entsprechenden Header. Nicht die ID-Tasten des regulären gump.
- `choice1` — Die Elementauswahlzeile für den entsprechenden Header. Nicht die ID-Tasten des regulären gump.
- `choice2` — Die Elementauswahlzeile für den entsprechenden Header. Nicht die ID-Tasten des regulären gump.
- `choice3` — Die Elementauswahlzeile für den entsprechenden Header. Nicht die ID-Tasten des regulären gump.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Jedes Paar wird als _manager.AddMenuHook(prompt, choice, false) übertragen. Registrierte Formulare sind 2/4/6-Argumente. false bezeichnet Einweg-hook; AutoMenu/zwei Argumente VendorMenu verwenden die Konstante hook.
- Blockiert das Skript nicht, bis das Menü angezeigt wird. Hook wird vom Manager mit einem passenden Menü ausgegeben; Das Ergebnis der Ausführung durch den Server wird nicht zurückgegeben. Um ein Menü zu haben, verwenden Sie WaitingMenu, für hooks - MenuHookPresent.
- Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. WaitMenu

Registriert bis zu drei einmalige menu hooks.

Jedes Paar wird als _manager.AddMenuHook(prompt, choice, false) übertragen. Registrierte Formulare sind 2/4/6-Argumente. false bezeichnet Einweg-hook; AutoMenu/zwei Argumente VendorMenu verwenden die Konstante hook.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitMenu`.

#### 2. WaitMenu

Jedes Paar wird als _manager.AddMenuHook(prompt, choice, false) übertragen. Registrierte Formulare sind 2/4/6-Argumente. false bezeichnet Einweg-hook; AutoMenu/zwei Argumente VendorMenu verwenden die Konstante hook.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitMenu`.

#### 3. ProcessMenuHooks

Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `ProcessMenuHooks`.

#### 4. TrySelectYokoItem

Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

Projektquelle: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; Funktion `TrySelectYokoItem`.

#### 5. Select

Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

Bei menu/choice-Formen nimmt der Manager das erste Menü, dessen Titel prompt enthält, ohne Groß-/Kleinschreibung; SessionMenu nimmt den ersten Eintrag, dessen Name choice enthält, ebenfalls ohne Groß-/Kleinschreibung. Leerer Text passt auf alles; Zahlentext ist ein Namensteil, kein Index. Erfolgreiche Auswahl sendet die Antwort und schließt das lokale Menü. Ein einmaliger Hook wird erst danach entfernt; ein dauerhafter bleibt.

Projektquelle: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; Funktion `Select`.

Blockiert das Skript nicht, bis das Menü angezeigt wird. Hook wird vom Manager mit einem passenden Menü ausgegeben; Das Ergebnis der Ausführung durch den Server wird nicht zurückgegeben. Um ein Menü zu haben, verwenden Sie WaitingMenu, für hooks - MenuHookPresent.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Registriert bis zu drei einmalige menu hooks.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Registriert bis zu drei einmalige menu hooks.

    # Registriert bis zu drei einmalige menu hooks.
    UO.WaitMenu("Craft", "Tools")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Registriert bis zu drei einmalige menu hooks.

### Explizite Option

```vb
# Explizite Option
#
# Registriert bis zu drei einmalige menu hooks.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Jedes Paar wird als _manager.AddMenuHook(prompt, choice, false) übertragen. Registrierte Formulare -
    # 2/4/6-Argumente. false bezeichnet einmaliges hook; AutoMenu/zwei Argumente VendorMenu
    # Verwenden Sie die Konstante hook.

    # Jedes Paar wird als _manager.AddMenuHook(prompt, choice, false) übertragen. Registrierte Formulare sind 2/4/6-Argumente. false bezeichnet Einweg-hook; AutoMenu/zwei Argumente VendorMenu verwenden die Konstante hook.
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Jedes Paar wird als _manager.AddMenuHook(prompt, choice, false) übertragen. Registrierte Formulare sind 2/4/6-Argumente. false bezeichnet Einweg-hook; AutoMenu/zwei Argumente VendorMenu verwenden die Konstante hook.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Registriert bis zu drei einmalige menu hooks.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Blockiert das Skript nicht, bis das Menü angezeigt wird. Hook wird vom Manager mit einem passenden Menü ausgegeben;
    # Das Ergebnis der Ausführung durch den Server wird nicht zurückgegeben. Um ein Menü zu haben, verwenden Sie z. B. WaitingMenu
    # hooks — MenuHookPresent.

    # Blockiert das Skript nicht, bis das Menü angezeigt wird. Hook wird vom Manager mit einem passenden Menü ausgegeben; Das Ergebnis der Ausführung durch den Server wird nicht zurückgegeben. Um ein Menü zu haben, verwenden Sie WaitingMenu, für hooks - MenuHookPresent.
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Blockiert das Skript nicht, bis das Menü angezeigt wird. Hook wird vom Manager mit einem passenden Menü ausgegeben; Das Ergebnis der Ausführung durch den Server wird nicht zurückgegeben. Um ein Menü zu haben, verwenden Sie WaitingMenu, für hooks - MenuHookPresent.

---

[ru](API-UO-WaitMenu) · [en](API-UO-WaitMenu-en) · [uk](API-UO-WaitMenu-uk) · [de](API-UO-WaitMenu-de) · [fr](API-UO-WaitMenu-fr) · [it](API-UO-WaitMenu-it) · [es](API-UO-WaitMenu-es) · [zh-tw](API-UO-WaitMenu-zh-tw) · [ja](API-UO-WaitMenu-ja) · [ko](API-UO-WaitMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
