# UO.SetContextMenuHook

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Registriert eine einmalige Auswahl eines Kontextmenüelements.

## Genaue Syntax

```text
UO.SetContextMenuHook(MenuID:Any, EntryNumber:Any) -> Unit
```

## Parameter

- `MenuID` — Serial-Menüobjekt, umgewandelt in uint; 0 passt zu jedem serial. Dies ist nicht server gump ID.
- `EntryNumber` — Eintragsindex ab null; ein negativer Wert deaktiviert den wartenden Kontext-Hook. 0..GetArrayLength(UO.GetContextMenu())-1.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge überträgt Daten an _manager.SetContextMenuHook, wo _contextMenuSerial/_contextMenuEntry gespeichert wird. Der ProcessMenuHooks-Handler wartet auf einen vorhandenen passenden context menu.
- Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem setter nicht angefordert: Verwenden Sie RequestContextMenu allein. Der Aufruf selbst blockiert oder bestätigt die Serveraktion nicht.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Registriert eine einmalige Auswahl eines Kontextmenüelements.

Bridge überträgt Daten an _manager.SetContextMenuHook, wo _contextMenuSerial/_contextMenuEntry gespeichert wird. Der ProcessMenuHooks-Handler wartet auf einen vorhandenen passenden context menu.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. SetContextMenuHook

Bridge überträgt Daten an _manager.SetContextMenuHook, wo _contextMenuSerial/_contextMenuEntry gespeichert wird. Der ProcessMenuHooks-Handler wartet auf einen vorhandenen passenden context menu.

Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem setter nicht angefordert: Verwenden Sie RequestContextMenu allein. Der Aufruf selbst blockiert oder bestätigt die Serveraktion nicht.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetContextMenuHook`.

#### 3. SetContextMenuHook

Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem setter nicht angefordert: Verwenden Sie RequestContextMenu allein. Der Aufruf selbst blockiert oder bestätigt die Serveraktion nicht.

Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem setter nicht angefordert: Verwenden Sie RequestContextMenu allein. Der Aufruf selbst blockiert oder bestätigt die Serveraktion nicht.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `SetContextMenuHook`.

#### 4. ProcessMenuHooks

Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem setter nicht angefordert: Verwenden Sie RequestContextMenu allein. Der Aufruf selbst blockiert oder bestätigt die Serveraktion nicht.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `ProcessMenuHooks`.

Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem setter nicht angefordert: Verwenden Sie RequestContextMenu allein. Der Aufruf selbst blockiert oder bestätigt die Serveraktion nicht.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Registriert eine einmalige Auswahl eines Kontextmenüelements.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Registriert eine einmalige Auswahl eines Kontextmenüelements.

    # Registriert eine einmalige Auswahl eines Kontextmenüelements.
    UO.SetContextMenuHook(0, 0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Registriert eine einmalige Auswahl eines Kontextmenüelements.

### Explizite Option

```vb
# Explizite Option
#
# Registriert eine einmalige Auswahl eines Kontextmenüelements.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge überträgt Daten an _manager.SetContextMenuHook, wo sie gespeichert werden
    # _contextMenuSerial/_contextMenuEntry. Der ProcessMenuHooks-Handler wartet auf eine vorhandene Übereinstimmung
    # context menu.

    # Bridge überträgt Daten an _manager.SetContextMenuHook, wo _contextMenuSerial/_contextMenuEntry gespeichert wird. Der ProcessMenuHooks-Handler wartet auf einen vorhandenen passenden context menu.
    Dim id = UO.GetSerial("lasttarget")
    UO.SetContextMenuHook(UO.Hex2Int(id), 0)
    UO.RequestContextMenu(id)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge überträgt Daten an _manager.SetContextMenuHook, wo _contextMenuSerial/_contextMenuEntry gespeichert wird. Der ProcessMenuHooks-Handler wartet auf einen vorhandenen passenden context menu.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Registriert eine einmalige Auswahl eines Kontextmenüelements.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem setter nicht angefordert:
    # Verwenden Sie RequestContextMenu separat. Der Anruf selbst blockiert oder bestätigt den Server nicht
    # Aktion.

    # Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem setter nicht angefordert: Verwenden Sie RequestContextMenu allein. Der Aufruf selbst blockiert oder bestätigt die Serveraktion nicht.
    UO.SetContextMenuHook(0, -1)
    UO.Print(UO.GetContextMenu())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem setter nicht angefordert: Verwenden Sie RequestContextMenu allein. Der Aufruf selbst blockiert oder bestätigt die Serveraktion nicht.

---

[ru](API-UO-SetContextMenuHook) · [en](API-UO-SetContextMenuHook-en) · [uk](API-UO-SetContextMenuHook-uk) · [de](API-UO-SetContextMenuHook-de) · [fr](API-UO-SetContextMenuHook-fr) · [it](API-UO-SetContextMenuHook-it) · [es](API-UO-SetContextMenuHook-es) · [zh-tw](API-UO-SetContextMenuHook-zh-tw) · [ja](API-UO-SetContextMenuHook-ja) · [ko](API-UO-SetContextMenuHook-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
