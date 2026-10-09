# UO.AutoMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Registriert ein permanentes menu hook: Wenn ein Servermenü mit einer geeigneten Signatur erscheint, wählt der Client das entsprechende Element aus. Der Aufruf öffnet das Menü nicht und wartet nicht synchron darauf.

## Genaue Syntax

```text
UO.AutoMenu(prompt:Any, choice:Any) -> Unit
```

## Parameter

- `prompt` — Teilzeichenfolge des Servermenütitels.
- `choice` — Teilzeichenfolge der Menüpunktsignatur.

## Rückgabewert

`Unit`. Der Aufruf protokolliert nur hook und meldet nicht, ob das Menü gefunden wurde oder ob der Eintrag erfolgreich ausgewählt wurde.

## Verhalten

- Bei jeder Aktualisierung des Clients sucht hook nach einem noch nicht geschlossenen Servermenü, dessen Titel `prompt` enthält. Wenn ein Element gefunden wird, dessen Signatur `choice` enthält, wählt der Client es aus. Hook bleibt nach der Auswahl registriert, sodass es bei nachfolgenden passenden Menüs funktioniert. Sie können hooks über `UO.CancelMenu()` entfernen.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Registriert ein dauerhaftes menu hook: Wenn ein Servermenü mit einer geeigneten Signatur erscheint, wählt der Client das entsprechende Element aus. Der Aufruf öffnet das Menü nicht und wartet nicht synchron darauf. Zu diesem Zeitpunkt werden `AddMenuHook` aufgerufen. Bei jeder Aktualisierung des Clients sucht hook nach einem noch nicht geschlossenen Servermenü, dessen Titel `prompt` enthält. Wenn ein Element gefunden wird, dessen Signatur `choice` enthält, wählt der Client es aus. Hook bleibt nach der Auswahl registriert, sodass es in nachfolgenden geeigneten Menüs funktioniert. Sie können hooks bis `UO.CancelMenu()` entfernen.

```csharp
case "automenu":
                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

Die `AddMenuHook`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `AddMenuHook` aufgerufen.

```csharp
public void AddMenuHook(string caption, string item, bool persistent) => Invoke(() => _manager.AddMenuHook(caption, item, persistent));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `AddMenuHook`.

Externes Befehlsergebnis: `Unit`. Der Aufruf protokolliert nur hook und meldet nicht, ob das Menü gefunden wurde oder ob der Eintrag erfolgreich ausgewählt wurde.


## Beispiele

### Warten Sie auf ein Menü mit dem Titel "Choose material" und wählen Sie den Eintrag mit dem Text "Copper" aus.

```vb
# Warten Sie auf ein Menü mit dem Titel "Choose material" und wählen Sie den Eintrag mit dem
# Text "Copper" aus.
#
# Registriert ein permanentes menu hook: Wenn ein Servermenü mit einer geeigneten Signatur
# erscheint, wählt der Client das entsprechende Element aus. Der Aufruf öffnet das Menü nicht
# und wartet nicht synchron darauf.
#
# `Unit`. Der Aufruf protokolliert nur hook und meldet nicht, ob das Menü gefunden wurde oder ob
# der Eintrag erfolgreich ausgewählt wurde.

SUB Main()
    # Warten Sie auf ein Menü mit dem Titel "Choose material" und wählen Sie den Eintrag mit dem
    # Text "Copper" aus.

    # Warten Sie auf ein Menü mit dem Titel "Choose material" und wählen Sie den Eintrag mit dem Text "Copper" aus.
    UO.AutoMenu('Choose material', 'Copper')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Warten Sie auf ein Menü mit dem Titel "Choose material" und wählen Sie den Eintrag mit dem Text "Copper" aus.

### Teilzeichenfolgen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen. hook gilt auch für nachfolgende übereinstimmende Menüs.

```vb
# Teilzeichenfolgen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen. hook
# gilt auch für nachfolgende übereinstimmende Menüs.
#
# Registriert ein permanentes menu hook: Wenn ein Servermenü mit einer geeigneten Signatur
# erscheint, wählt der Client das entsprechende Element aus. Der Aufruf öffnet das Menü nicht
# und wartet nicht synchron darauf.
#
# `Unit`. Der Aufruf protokolliert nur hook und meldet nicht, ob das Menü gefunden wurde oder ob
# der Eintrag erfolgreich ausgewählt wurde.

SUB Main()
    # Teilzeichenfolgen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen. hook
    # gilt auch für nachfolgende übereinstimmende Menüs.

    # Teilzeichenfolgen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen. hook gilt auch für nachfolgende übereinstimmende Menüs.
    VAR menuCaption = 'choose color'
    VAR itemCaption = 'blue'
    UO.AutoMenu(menuCaption, itemCaption)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Teilzeichenfolgen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen. hook gilt auch für nachfolgende übereinstimmende Menüs.

### Registrieren Sie hook für die Dauer dieser Aufgabe und löschen Sie dann alle hooks dieses Clients.

```vb
# Registrieren Sie hook für die Dauer dieser Aufgabe und löschen Sie dann alle hooks dieses
# Clients.
#
# Registriert ein permanentes menu hook: Wenn ein Servermenü mit einer geeigneten Signatur
# erscheint, wählt der Client das entsprechende Element aus. Der Aufruf öffnet das Menü nicht
# und wartet nicht synchron darauf.
#
# `Unit`. Der Aufruf protokolliert nur hook und meldet nicht, ob das Menü gefunden wurde oder ob
# der Eintrag erfolgreich ausgewählt wurde.

SUB Main()
    # Registrieren Sie hook für die Dauer dieser Aufgabe und löschen Sie dann alle hooks dieses
    # Clients.
    # Bevor das Menü angezeigt wird, können weitere Skriptaktionen ausgeführt werden.

    # Registrieren Sie hook für die Dauer dieser Aufgabe und löschen Sie dann alle hooks dieses Clients.
    UO.AutoMenu('Choose material', 'Iron')
    # Bevor das Menü angezeigt wird, können weitere Skriptaktionen ausgeführt werden.
    UO.CancelMenu()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Registrieren Sie hook für die Dauer dieser Aufgabe und löschen Sie dann alle hooks dieses Clients.
- Bevor das Menü angezeigt wird, können weitere Skriptaktionen ausgeführt werden.

---

[ru](API-UO-AutoMenu) · [en](API-UO-AutoMenu-en) · [uk](API-UO-AutoMenu-uk) · [de](API-UO-AutoMenu-de) · [fr](API-UO-AutoMenu-fr) · [it](API-UO-AutoMenu-it) · [es](API-UO-AutoMenu-es) · [zh-tw](API-UO-AutoMenu-zh-tw) · [ja](API-UO-AutoMenu-ja) · [ko](API-UO-AutoMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
