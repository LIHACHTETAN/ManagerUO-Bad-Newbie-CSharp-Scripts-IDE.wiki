[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# Menüs und Kontextmenüs

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Alte Menüs, Kontextmenüs und Texteingabe. Dies sind separate Mechanismen; Entnehmen Sie die Artikelnummer aus der Antwort des gewünschten Menüs.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| AutoMenu | [UO.AutoMenu](DE-UO-Topic-menus-context-menus#uo-automenu) |
| WaitMenu | [UO.WaitMenu](DE-UO-Topic-menus-context-menus#uo-waitmenu) |
| Menu Hooks | [UO.MenuHookPresent](DE-UO-Topic-menus-context-menus#uo-menuhookpresent) · [UO.CancelAllMenuHooks](DE-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) |
| Menüelemente | [UO.GetMenuItems](DE-UO-Topic-menus-context-menus#uo-getmenuitems) · [UO.GetMenuItemsEx](DE-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [UO.GetLastMenuItems](DE-UO-Topic-menus-context-menus#uo-getlastmenuitems) |
| CancelMenu | [UO.CancelMenu](DE-UO-Topic-menus-context-menus#uo-cancelmenu) |
| Context Menu | [UO.GetContextMenu](DE-UO-Topic-menus-context-menus#uo-getcontextmenu) · [UO.ClearContextMenu](DE-UO-Topic-menus-context-menus#uo-clearcontextmenu) |
| RequestContextMenu | [UO.RequestContextMenu](DE-UO-Topic-menus-context-menus#uo-requestcontextmenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](DE-UO-Topic-menus-context-menus#uo-setcontextmenuhook) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Menüs

[UO.AutoMenu](DE-UO-Topic-menus-context-menus#uo-automenu) · [UO.WaitMenu](DE-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.GetMenuItems](DE-UO-Topic-menus-context-menus#uo-getmenuitems) · [UO.GetMenuItemsEx](DE-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [UO.GetLastMenuItems](DE-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [UO.MenuHookPresent](DE-UO-Topic-menus-context-menus#uo-menuhookpresent) · [UO.MenuPresent](DE-UO-Topic-menus-context-menus#uo-menupresent) · [UO.CancelAllMenuHooks](DE-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [UO.CancelMenu](DE-UO-Topic-menus-context-menus#uo-cancelmenu) · [UO.CloseMenu](DE-UO-Topic-menus-context-menus#uo-closemenu) · [UO.WaitingForMenu](DE-UO-Topic-menus-context-menus#uo-waitingformenu) · [UO.WaitingMenu](DE-UO-Topic-menus-context-menus#uo-waitingmenu)

### Kontextmenü

[UO.GetContextMenu](DE-UO-Topic-menus-context-menus#uo-getcontextmenu) · [UO.RequestContextMenu](DE-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [UO.SetContextMenuHook](DE-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [UO.ClearContextMenu](DE-UO-Topic-menus-context-menus#uo-clearcontextmenu)

### Texteingabe

[UO.WaitTextEntry](DE-UO-Topic-menus-context-menus#uo-waittextentry) · [UO.ConsoleEntryReply](DE-UO-Topic-menus-context-menus#uo-consoleentryreply) · [UO.ConsoleEntryUnicodeReply](DE-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.RequestContextMenu

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-menus-context-menus#uo-requestcontextmenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-menus-context-menus#uo-waitmenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```

## Vollständige Befehlsreferenz

---

<a name="uo-automenu"></a>
## UO.AutoMenu

[Українська](UO-Topic-menus-context-menus#uo-automenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-automenu) · [English](EN-UO-Topic-menus-context-menus#uo-automenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-automenu) · [Français](FR-UO-Topic-menus-context-menus#uo-automenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-automenu) · [Español](ES-UO-Topic-menus-context-menus#uo-automenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-automenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-automenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-automenu)

<a name="uo-automenu-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AutoMenu(object? arg0, object? arg1);
```

Registriert einen dauerhaften Menü-Hook: Wenn ein Servermenü mit einer passenden Beschriftung erscheint, wählt der Client das entsprechende Element aus. Der Aufruf öffnet das Menü nicht und wartet nicht synchron darauf.

<a name="uo-automenu-parameter"></a>
### Parameter

- `prompt` – Teilzeichenfolge des Servermenütitels.
- `choice` – Teilzeichenfolge der Menüpunktsignatur.

<a name="uo-automenu-rückgabewert"></a>
### Rückgabewert

`void`. Der Aufruf registriert nur einen Hook und meldet nicht, ob das Menü gefunden wurde oder ob der Eintrag erfolgreich ausgewählt wurde.

<a name="uo-automenu-verhalten"></a>
### Verhalten

- Bei jeder Aktualisierung des Clients sucht der Hook nach einem Servermenü, das noch nicht geschlossen wurde und dessen Titel `prompt` enthält. Wenn ein Element gefunden wird, dessen Signatur `choice` enthält, wählt der Client es aus. Der Hook bleibt nach der Auswahl registriert, sodass er bei nachfolgenden passenden Menüs funktioniert. Sie können Haken mit `UO.CancelMenu()` entfernen.

<a name="uo-automenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-automenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AutoMenu");
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-1-warten-sie-auf-ein-menü-mit-dem-titel-material-auswählen-und-wählen-sie-den-eintrag-mit-dem-text-kupfer-aus---direktes-drehbuch"></a>
#### 1. Warten Sie auf ein Menü mit dem Titel „Material auswählen“ und wählen Sie den Eintrag mit dem Text „Kupfer“ aus. - direktes Drehbuch

**Parameter und Ablauf:**

- Warten Sie auf ein Menü mit dem Titel „Material auswählen“ und wählen Sie den Eintrag mit dem Text „Kupfer“ aus.

```csharp
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-2-teilzeichenfolgen-werden-ohne-berücksichtigung-der-groß--und-kleinschreibung-verglichen-hook-wirkt-sich-auch-auf-nachfolgende-übereinstimmende-menüs-aus---skriptfunktion"></a>
#### 2. Teilzeichenfolgen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen. Hook wirkt sich auch auf nachfolgende übereinstimmende Menüs aus. - Skriptfunktion

**Parameter und Ablauf:**

- Teilzeichenfolgen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen. Hook wirkt sich auch auf nachfolgende übereinstimmende Menüs aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

<a name="uo-automenu-3-registrieren-sie-einen-hook-für-die-dauer-dieser-aufgabe-und-löschen-sie-dann-alle-hooks-für-diesen-client---skriptklasse"></a>
#### 3. Registrieren Sie einen Hook für die Dauer dieser Aufgabe und löschen Sie dann alle Hooks für diesen Client. - Skriptklasse

**Parameter und Ablauf:**

- Registrieren Sie einen Hook für die Dauer dieser Aufgabe und löschen Sie dann alle Hooks für diesen Client.
- Bevor das Menü angezeigt wird, können weitere Skriptaktionen ausgeführt werden.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```

---

<a name="uo-cancelallmenuhooks"></a>
## UO.CancelAllMenuHooks

[Українська](UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Русский](RU-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [English](EN-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Français](FR-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Italiano](IT-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Español](ES-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [日本語](JA-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [한국어](KO-UO-Topic-menus-context-menus#uo-cancelallmenuhooks)

<a name="uo-cancelallmenuhooks-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CancelAllMenuHooks();
```

Entfernt alle registrierten automatischen Hooks aus alten Client-Server-Menüs.

<a name="uo-cancelallmenuhooks-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-cancelallmenuhooks-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-cancelallmenuhooks-verhalten"></a>
### Verhalten

- Ruft den ClearMenuHooks-Manager an. Einzelne und dauerhafte Auswahlregeln werden entfernt, einschließlich AutoMenu und WaitMenu. Dieser Befehl schließt bereits geöffnete Menüs nicht; Hierfür wird CloseMenu verwendet.

<a name="uo-cancelallmenuhooks-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-cancelallmenuhooks-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CancelAllMenuHooks");
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-1-alle-hooks-entfernen--direktes-skript"></a>
#### 1. Alle Hooks entfernen – direktes Skript

**Parameter und Ablauf:**

- Die Entfernung gilt für den gesamten Satz von Client-Menü-Hooks.

```csharp
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-2-aktion-einschränken-automenu---skriptfunktion"></a>
#### 2. Aktion einschränken AutoMenu - Skriptfunktion

**Parameter und Ablauf:**

- Der Haken wird sofort entfernt; Zukünftig passende Menüs werden nicht mehr automatisch ausgewählt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

<a name="uo-cancelallmenuhooks-3-stoppen-sie-die-automatische-auswahl-und-schließen-sie-das-menü--skriptklasse"></a>
#### 3. Stoppen Sie die automatische Auswahl und schließen Sie das Menü – Skriptklasse

**Parameter und Ablauf:**

- Der erste Befehl entfernt Hooks; Der zweite bricht separat geöffnete alte Menüs ab.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```

---

<a name="uo-cancelmenu"></a>
## UO.CancelMenu

[Українська](UO-Topic-menus-context-menus#uo-cancelmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-cancelmenu) · [English](EN-UO-Topic-menus-context-menus#uo-cancelmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-cancelmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-cancelmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-cancelmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-cancelmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-cancelmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-cancelmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-cancelmenu)

<a name="uo-cancelmenu-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CancelMenu();
```

Entfernt alle registrierten automatischen Hooks aus alten Client-Server-Menüs.

<a name="uo-cancelmenu-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-cancelmenu-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-cancelmenu-verhalten"></a>
### Verhalten

- Ruft den ClearMenuHooks-Manager an. Einzelne und dauerhafte Auswahlregeln werden entfernt, einschließlich AutoMenu und WaitMenu. Dieser Befehl schließt bereits geöffnete Menüs nicht; Hierfür wird CloseMenu verwendet.

<a name="uo-cancelmenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-cancelmenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CancelMenu");
UO.CancelMenu();
```

<a name="uo-cancelmenu-1-alle-hooks-entfernen--direktes-skript"></a>
#### 1. Alle Hooks entfernen – direktes Skript

**Parameter und Ablauf:**

- Die Entfernung gilt für den gesamten Satz von Client-Menü-Hooks.

```csharp
UO.CancelMenu();
```

<a name="uo-cancelmenu-2-aktion-einschränken-automenu---skriptfunktion"></a>
#### 2. Aktion einschränken AutoMenu - Skriptfunktion

**Parameter und Ablauf:**

- Der Haken wird sofort entfernt; Zukünftig passende Menüs werden nicht mehr automatisch ausgewählt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelMenu();
    return null;
}
```

<a name="uo-cancelmenu-3-stoppen-sie-die-automatische-auswahl-und-schließen-sie-das-menü--skriptklasse"></a>
#### 3. Stoppen Sie die automatische Auswahl und schließen Sie das Menü – Skriptklasse

**Parameter und Ablauf:**

- Der erste Befehl entfernt Hooks; Der zweite bricht separat geöffnete alte Menüs ab.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.CancelMenu();
        UO.CloseMenu();
        return null;
    }
}
```

---

<a name="uo-clearcontextmenu"></a>
## UO.ClearContextMenu

[Українська](UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-clearcontextmenu)

<a name="uo-clearcontextmenu-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClearContextMenu();
```

Entfernt das aktuelle lokale Kontextmenümodell.

<a name="uo-clearcontextmenu-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clearcontextmenu-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-clearcontextmenu-verhalten"></a>
### Verhalten

- Ruft Dispose auf ServerMenus.Context auf, wenn ein Modell vorhanden ist; Nach der nächsten Anfrage erscheint möglicherweise ein neues Servermenü. Das ist nicht CloseMenu.

<a name="uo-clearcontextmenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clearcontextmenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClearContextMenu");
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-1-status-löschen--direktes-skript"></a>
#### 1. Status löschen – direktes Skript

**Parameter und Ablauf:**

- Entfernt das aktuelle lokale Kontextmenümodell.

```csharp
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-2-nach-dem-setup-löschen--skriptfunktion"></a>
#### 2. Nach dem Setup löschen – Skriptfunktion

**Parameter und Ablauf:**

- Lokales Kontextmenü nach dem Lesen des Snapshots entfernen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

<a name="uo-clearcontextmenu-3-re-purge--skriptklasse"></a>
#### 3. Re-Purge – Skriptklasse

**Parameter und Ablauf:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```

---

<a name="uo-closemenu"></a>
## UO.CloseMenu

[Українська](UO-Topic-menus-context-menus#uo-closemenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-closemenu) · [English](EN-UO-Topic-menus-context-menus#uo-closemenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-closemenu) · [Français](FR-UO-Topic-menus-context-menus#uo-closemenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-closemenu) · [Español](ES-UO-Topic-menus-context-menus#uo-closemenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-closemenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-closemenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-closemenu)

<a name="uo-closemenu-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CloseMenu();
```

Bricht alle aktiven alten Servermenüs über CancelForYoko ab.

<a name="uo-closemenu-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-closemenu-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-closemenu-verhalten"></a>
### Verhalten

- Durchläuft Snapshot ServerMenus und verwirft jedes Modell. Entfernt keine automatischen Menü-Hooks und schließt keine beliebigen Gump-/Schnittstellenfenster.

<a name="uo-closemenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-closemenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CloseMenu");
UO.CloseMenu();
```

<a name="uo-closemenu-1-offene-menüs-abbrechen--direktes-skript"></a>
#### 1. Offene Menüs abbrechen – direktes Skript

**Parameter und Ablauf:**

- Die Stornierung gilt für alte MenuGump/Server-Menüs.

```csharp
UO.CloseMenu();
```

<a name="uo-closemenu-2-haken-entfernen-und-menü-abbrechen--skriptfunktion"></a>
#### 2. Haken entfernen und Menü abbrechen – Skriptfunktion

**Parameter und Ablauf:**

- Die automatische Auswahl und das Öffnen von Menüs werden durch separate Befehle verwaltet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

<a name="uo-closemenu-3-nach-ansicht-abbrechen--skriptklasse"></a>
#### 3. Nach Ansicht abbrechen – Skriptklasse

**Parameter und Ablauf:**

- Ein Schnappschuss der Liste wird auch nach dem Abbrechen des Menüs in den Elementen gespeichert.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-consoleentryreply"></a>
## UO.ConsoleEntryReply

[Українська](UO-Topic-menus-context-menus#uo-consoleentryreply) · [Русский](RU-UO-Topic-menus-context-menus#uo-consoleentryreply) · [English](EN-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Français](FR-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Italiano](IT-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Español](ES-UO-Topic-menus-context-menus#uo-consoleentryreply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-consoleentryreply) · [日本語](JA-UO-Topic-menus-context-menus#uo-consoleentryreply) · [한국어](KO-UO-Topic-menus-context-menus#uo-consoleentryreply)

<a name="uo-consoleentryreply-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ConsoleEntryReply(object? arg0);
```

Antwortet mit Text auf die Eingabeaufforderung des aktiven Servers über MessageManager.SendServerPromptResponse.

<a name="uo-consoleentryreply-parameter"></a>
### Parameter

- `Text` – Der Wert, der in eine Zeichenfolge konvertiert werden soll. Als leere Antwort wird ein leerer String gesendet.

<a name="uo-consoleentryreply-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-consoleentryreply-verhalten"></a>
### Verhalten

- Beide Teams gehen zu ReplyServerPrompt. Der Pakettyp ASCII/Unicode wird basierend auf dem gespeicherten Server-Prompt-Status ausgewählt; Der Befehlsname erzwingt keine separate Kodierung. Wenn keine aktive Eingabeaufforderung vorliegt, sendet der Manager keine Antwort.

<a name="uo-consoleentryreply-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-consoleentryreply-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ConsoleEntryReply");
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-1-antwort-auf-die-eingabeaufforderung--direktes-skript"></a>
#### 1. Antwort auf die Eingabeaufforderung – direktes Skript

**Parameter und Ablauf:**

- Das Senden bezieht sich auf die aktuelle Server-Eingabeanforderung.

```csharp
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-2-leere-antwort--skriptfunktion"></a>
#### 2. Leere Antwort – Skriptfunktion

**Parameter und Ablauf:**

- Leerer Text wird als leere Antwort an den Manager gesendet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

<a name="uo-consoleentryreply-3-antwort-von-variable--skriptklasse"></a>
#### 3. Antwort von Variable – Skriptklasse

**Parameter und Ablauf:**

- Der Variablenname hat keinen Einfluss auf das ausgewählte Server-Eingabeaufforderungsformat.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```

---

<a name="uo-consoleentryunicodereply"></a>
## UO.ConsoleEntryUnicodeReply

[Українська](UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Русский](RU-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [English](EN-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Français](FR-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Italiano](IT-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Español](ES-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [日本語](JA-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [한국어](KO-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

<a name="uo-consoleentryunicodereply-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ConsoleEntryUnicodeReply(object? arg0);
```

Antwortet mit Text auf die Eingabeaufforderung des aktiven Servers über MessageManager.SendServerPromptResponse.

<a name="uo-consoleentryunicodereply-parameter"></a>
### Parameter

- `Text` – Der Wert, der in eine Zeichenfolge konvertiert werden soll. Als leere Antwort wird ein leerer String gesendet.

<a name="uo-consoleentryunicodereply-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-consoleentryunicodereply-verhalten"></a>
### Verhalten

- Beide Teams gehen zu ReplyServerPrompt. Der Pakettyp ASCII/Unicode wird basierend auf dem gespeicherten Server-Prompt-Status ausgewählt; Der Befehlsname erzwingt keine separate Kodierung. Wenn keine aktive Eingabeaufforderung vorliegt, sendet der Manager keine Antwort.

<a name="uo-consoleentryunicodereply-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-consoleentryunicodereply-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ConsoleEntryUnicodeReply");
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-1-antwort-auf-die-eingabeaufforderung--direktes-skript"></a>
#### 1. Antwort auf die Eingabeaufforderung – direktes Skript

**Parameter und Ablauf:**

- Das Senden bezieht sich auf die aktuelle Server-Eingabeanforderung.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-2-leere-antwort--skriptfunktion"></a>
#### 2. Leere Antwort – Skriptfunktion

**Parameter und Ablauf:**

- Leerer Text wird als leere Antwort an den Manager gesendet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

<a name="uo-consoleentryunicodereply-3-antwort-von-variable--skriptklasse"></a>
#### 3. Antwort von Variable – Skriptklasse

**Parameter und Ablauf:**

- Der Variablenname hat keinen Einfluss auf das ausgewählte Server-Eingabeaufforderungsformat.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```

---

<a name="uo-getcontextmenu"></a>
## UO.GetContextMenu

[Українська](UO-Topic-menus-context-menus#uo-getcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-getcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-getcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-getcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-getcontextmenu)

<a name="uo-getcontextmenu-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetContextMenu();
```

Liest die Elementzeichenfolgen des aktuellen Kontextmenümodells.

<a name="uo-getcontextmenu-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getcontextmenu-rückgabewert"></a>
### Rückgabewert

Array von Strings aus ServerMenus.Context.GetYokoItems(); Wenn kein Modell vorhanden ist, ein leeres Array.

<a name="uo-getcontextmenu-verhalten"></a>
### Verhalten

- Sendet kein RequestContextMenu und wartet nicht auf eine Serverantwort. Um ein neues Menü zu erhalten, fordern Sie es zunächst separat an und warten Sie, bis das Modell angezeigt wird. ClearContextMenu löscht das Modell nach dem Lesen.

<a name="uo-getcontextmenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getcontextmenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetContextMenu();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcontextmenu-1-aktuelles-menü-lesen--direktskript"></a>
#### 1. Aktuelles Menü lesen – Direktskript

**Parameter und Ablauf:**

- Das vorhandene Modell wird gelesen.

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcontextmenu-2-anfordern-und-später-lesen--skriptfunktion"></a>
#### 2. Anfordern und später lesen – Skriptfunktion

**Parameter und Ablauf:**

- 500 ms – Beispielpause, keine Garantie für eine Serverantwort; Ein leeres Array ist akzeptabel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getcontextmenu-3-snapshot-vor-der-bereinigung--skriptklasse"></a>
#### 3. Snapshot vor der Bereinigung – Skriptklasse

**Parameter und Ablauf:**

- Das gespeicherte Array verschwindet nach dem Löschen des Menümodells nicht.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-getlastmenuitems"></a>
## UO.GetLastMenuItems

[Українська](UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [English](EN-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uo-getlastmenuitems)

<a name="uo-getlastmenuitems-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetLastMenuItems();
```

Liest die Elemente des bereits geöffneten alten Servermenüs.

<a name="uo-getlastmenuitems-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getlastmenuitems-rückgabewert"></a>
### Rückgabewert

Array von Strings. Artikelname/Beschreibungszeilen GetYokoItems. Das Fehlen eines geeigneten Menüs führt zu einem leeren Array.

<a name="uo-getlastmenuitems-verhalten"></a>
### Verhalten

- Das letzte Fotomenü ServerMenus ist ausgewählt. Der Befehl öffnet das Menü nicht, setzt keinen Haken und wählt kein Element aus. Dies ist kein Kontextmenü oder ein normales Server-Gump.
- Die Reihenfolge entspricht den Punkten des Modells. Die Liste ist eine Momentaufnahme; Nachfolgende Menüänderungen aktualisieren das gespeicherte Array nicht.

<a name="uo-getlastmenuitems-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getlastmenuitems-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetLastMenuItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlastmenuitems-1-alle-elemente-anzeigen--direktes-skript"></a>
#### 1. Alle Elemente anzeigen – direktes Skript

**Parameter und Ablauf:**

- Ein leeres Array ist schleifensicher.

```csharp
var items = UO.GetLastMenuItems();
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlastmenuitems-2-der-erste-punkt-ist-die-skriptfunktion"></a>
#### 2. Der erste Punkt ist die Skriptfunktion

**Parameter und Ablauf:**

- Der Index 0 wird erst nach Überprüfung der Größe gelesen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetLastMenuItems();
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlastmenuitems-3-snapshot-vor-dem-schließen-speichern--skriptklasse"></a>
#### 3. Snapshot vor dem Schließen speichern – Skriptklasse

**Parameter und Ablauf:**

- Das Array bleibt auch nach Abbruch des Servermenüs verfügbar.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var items = UO.GetLastMenuItems();
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-getmenuitems"></a>
## UO.GetMenuItems

[Українська](UO-Topic-menus-context-menus#uo-getmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uo-getmenuitems) · [English](EN-UO-Topic-menus-context-menus#uo-getmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uo-getmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uo-getmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uo-getmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uo-getmenuitems)

<a name="uo-getmenuitems-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetMenuItems(object? arg0);
```

Liest die Elemente des bereits geöffneten alten Servermenüs.

<a name="uo-getmenuitems-parameter"></a>
### Parameter

- `Caption` – Teilzeichenfolge des Titels des alten Servermenüs; Suche OrdinalIgnoreCase. Eine leere Zeile entspricht einer beliebigen Überschrift.

<a name="uo-getmenuitems-rückgabewert"></a>
### Rückgabewert

Array von Strings. Artikelname/Beschreibungszeilen GetYokoItems. Das Fehlen eines geeigneten Menüs führt zu einem leeren Array.

<a name="uo-getmenuitems-verhalten"></a>
### Verhalten

- Das letzte nicht entsorgte Menü mit der passenden Titelteilzeichenfolge wird ausgewählt. Der Befehl öffnet das Menü nicht, setzt keinen Haken und wählt kein Element aus. Dies ist kein Kontextmenü oder ein normales Server-Gump.
- Die Reihenfolge entspricht den Punkten des Modells. Die Liste ist eine Momentaufnahme; Nachfolgende Menüänderungen aktualisieren das gespeicherte Array nicht.

<a name="uo-getmenuitems-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getmenuitems-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetMenuItems("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitems-1-alle-elemente-anzeigen--direktes-skript"></a>
#### 1. Alle Elemente anzeigen – direktes Skript

**Parameter und Ablauf:**

- Ein leeres Array ist schleifensicher.

```csharp
var items = UO.GetMenuItems("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitems-2-der-erste-punkt-ist-die-skriptfunktion"></a>
#### 2. Der erste Punkt ist die Skriptfunktion

**Parameter und Ablauf:**

- Der Index 0 wird erst nach Überprüfung der Größe gelesen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMenuItems("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitems-3-snapshot-vor-dem-schließen-speichern--skriptklasse"></a>
#### 3. Snapshot vor dem Schließen speichern – Skriptklasse

**Parameter und Ablauf:**

- Das Array bleibt auch nach Abbruch des Servermenüs verfügbar.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var items = UO.GetMenuItems("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-getmenuitemsex"></a>
## UO.GetMenuItemsEx

[Українська](UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Русский](RU-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [English](EN-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Français](FR-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Español](ES-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [日本語](JA-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [한국어](KO-UO-Topic-menus-context-menus#uo-getmenuitemsex)

<a name="uo-getmenuitemsex-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetMenuItemsEx(object? arg0);
```

Liest die Elemente des bereits geöffneten alten Servermenüs.

<a name="uo-getmenuitemsex-parameter"></a>
### Parameter

- `Caption` – Teilzeichenfolge des Titels des alten Servermenüs; Suche OrdinalIgnoreCase. Eine leere Zeile entspricht einer beliebigen Überschrift.

<a name="uo-getmenuitemsex-rückgabewert"></a>
### Rückgabewert

Array von Strings. Zeichenfolgen graphicHex|hueHex|index|name, zum Beispiel 0x0001|0x0000|1|choice. Das Fehlen eines geeigneten Menüs führt zu einem leeren Array.

<a name="uo-getmenuitemsex-verhalten"></a>
### Verhalten

- Das letzte nicht entsorgte Menü mit der passenden Titelteilzeichenfolge wird ausgewählt. Der Befehl öffnet das Menü nicht, setzt keinen Haken und wählt kein Element aus. Dies ist kein Kontextmenü oder ein normales Server-Gump.
- Die Reihenfolge entspricht den Punkten des Modells. Die Liste ist eine Momentaufnahme; Nachfolgende Menüänderungen aktualisieren das gespeicherte Array nicht.

<a name="uo-getmenuitemsex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getmenuitemsex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetMenuItemsEx("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitemsex-1-alle-elemente-anzeigen--direktes-skript"></a>
#### 1. Alle Elemente anzeigen – direktes Skript

**Parameter und Ablauf:**

- Ein leeres Array ist schleifensicher.

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitemsex-2-der-erste-punkt-ist-die-skriptfunktion"></a>
#### 2. Der erste Punkt ist die Skriptfunktion

**Parameter und Ablauf:**

- Der Index 0 wird erst nach Überprüfung der Größe gelesen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitemsex-3-snapshot-vor-dem-schließen-speichern--skriptklasse"></a>
#### 3. Snapshot vor dem Schließen speichern – Skriptklasse

**Parameter und Ablauf:**

- Das Array bleibt auch nach Abbruch des Servermenüs verfügbar.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-menuhookpresent"></a>
## UO.MenuHookPresent

[Українська](UO-Topic-menus-context-menus#uo-menuhookpresent) · [Русский](RU-UO-Topic-menus-context-menus#uo-menuhookpresent) · [English](EN-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Français](FR-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Italiano](IT-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Español](ES-UO-Topic-menus-context-menus#uo-menuhookpresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-menuhookpresent) · [日本語](JA-UO-Topic-menus-context-menus#uo-menuhookpresent) · [한국어](KO-UO-Topic-menus-context-menus#uo-menuhookpresent)

<a name="uo-menuhookpresent-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.MenuHookPresent();
```

Liest das Vorhandensein registrierter Menü-Hooks.

<a name="uo-menuhookpresent-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-menuhookpresent-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – _manager.HasMenuHooks, 0 – keine Haken. Möglicherweise fehlt noch das Menü selbst.

<a name="uo-menuhookpresent-verhalten"></a>
### Verhalten

- Liest das Vorhandensein registrierter Menü-Hooks. Wartet nicht auf ein Menü, prüft nicht auf Serverprobleme und verbraucht keinen Hook.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="uo-menuhookpresent-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-menuhookpresent-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MenuHookPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menuhookpresent-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest das Vorhandensein registrierter Menü-Hooks.

```csharp
UO.Print(UO.MenuHookPresent());
```

<a name="uo-menuhookpresent-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Liest das Vorhandensein registrierter Menü-Hooks. Wartet nicht auf ein Menü, prüft nicht auf Serverprobleme und verbraucht keinen Hook.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    return null;
}
```

<a name="uo-menuhookpresent-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

---

<a name="uo-menupresent"></a>
## UO.MenuPresent

[Українська](UO-Topic-menus-context-menus#uo-menupresent) · [Русский](RU-UO-Topic-menus-context-menus#uo-menupresent) · [English](EN-UO-Topic-menus-context-menus#uo-menupresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-menupresent) · [Français](FR-UO-Topic-menus-context-menus#uo-menupresent) · [Italiano](IT-UO-Topic-menus-context-menus#uo-menupresent) · [Español](ES-UO-Topic-menus-context-menus#uo-menupresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-menupresent) · [日本語](JA-UO-Topic-menus-context-menus#uo-menupresent) · [한국어](KO-UO-Topic-menus-context-menus#uo-menupresent)

<a name="uo-menupresent-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.MenuPresent();
```

MenuPresent ruft direkt WaitingMenu auf.

<a name="uo-menupresent-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-menupresent-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – es gibt ein Servermenü, 0 – nein.

<a name="uo-menupresent-verhalten"></a>
### Verhalten

- MenuPresent ruft direkt WaitingMenu auf. Überprüft nicht GetGumpsCount, Kontextmenüs oder registrierte Hooks.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="uo-menupresent-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-menupresent-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MenuPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menupresent-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- MenuPresent ruft direkt WaitingMenu auf.

```csharp
UO.Print(UO.MenuPresent());
```

<a name="uo-menupresent-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- MenuPresent ruft direkt WaitingMenu auf. Überprüft nicht GetGumpsCount, Kontextmenüs oder registrierte Hooks.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.MenuPresent()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-menupresent-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

---

<a name="uo-requestcontextmenu"></a>
## UO.RequestContextMenu

[Українська](UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-requestcontextmenu)

<a name="uo-requestcontextmenu-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RequestContextMenu(object? arg0);
```

Fordert das Kontextmenü des Objekts an.

<a name="uo-requestcontextmenu-parameter"></a>
### Parameter

- `id` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `ObjID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `serialOrName` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="uo-requestcontextmenu-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-requestcontextmenu-verhalten"></a>
### Verhalten

- Bridge-Aufrufe GameActions.OpenPopupMenu. Die Antwort wird separat gespeichert und lautet GetContextMenu; Der Befehl wählt die Menüleiste nicht aus.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="uo-requestcontextmenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-requestcontextmenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RequestContextMenu");
UO.RequestContextMenu(UO.GetSerial("lasttarget"));
```

<a name="uo-requestcontextmenu-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert das Kontextmenü des Objekts an.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge-Aufrufe GameActions.OpenPopupMenu. Die Antwort wird separat gespeichert und lautet GetContextMenu; Der Befehl wählt die Menüleiste nicht aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestContextMenu(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestContextMenu(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setcontextmenuhook"></a>
## UO.SetContextMenuHook

[Українська](UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Русский](RU-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [English](EN-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Français](FR-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Italiano](IT-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Español](ES-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [日本語](JA-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [한국어](KO-UO-Topic-menus-context-menus#uo-setcontextmenuhook)

<a name="uo-setcontextmenuhook-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

Registriert eine einmalige Auswahl eines Kontextmenüelements.

<a name="uo-setcontextmenuhook-parameter"></a>
### Parameter

- `MenuID` – Seriennummer des Menüobjekts, reduziert auf uint; 0 passt zu jedem serial. Das ist kein Serverfehler ID.
- `EntryNumber` — Nullpunktindex; Ein negativer Wert deaktiviert den ausstehenden Kontext-Hook. 0..GetArrayLength(UO.GetContextMenu())-1.

<a name="uo-setcontextmenuhook-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-setcontextmenuhook-verhalten"></a>
### Verhalten

- Bridge übergibt Daten an _manager.SetContextMenuHook, wo _contextMenuSerial/_contextMenuEntry gespeichert ist. Der ProcessMenuHooks-Handler wartet auf ein vorhandenes passendes Kontextmenü.
- Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem Setter nicht angefordert: Verwenden Sie nur RequestContextMenu. Der Aufruf selbst blockiert oder bestätigt die Serveraktion nicht.

<a name="uo-setcontextmenuhook-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setcontextmenuhook-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetContextMenuHook");
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Registriert eine einmalige Auswahl eines Kontextmenüelements.

```csharp
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge übergibt Daten an _manager.SetContextMenuHook, wo _contextMenuSerial/_contextMenuEntry gespeichert ist. Der ProcessMenuHooks-Handler wartet auf ein vorhandenes passendes Kontextmenü.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

<a name="uo-setcontextmenuhook-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem Setter nicht angefordert: Verwenden Sie nur RequestContextMenu. Der Aufruf selbst blockiert oder bestätigt die Serveraktion nicht.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```

---

<a name="uo-waitmenu"></a>
## UO.WaitMenu

[Українська](UO-Topic-menus-context-menus#uo-waitmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-waitmenu) · [English](EN-UO-Topic-menus-context-menus#uo-waitmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waitmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-waitmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waitmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-waitmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waitmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-waitmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-waitmenu)

<a name="uo-waitmenu-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitMenu(object? arg0, object? arg1);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Registriert bis zu drei einmalige Menü-Hooks.

<a name="uo-waitmenu-parameter"></a>
### Parameter

- `prompt` – Vorlagenzeichenfolge für den Titel des Servermenüs. Paare werden in der Reihenfolge Header, Element übergeben.
- `MenuCaption` – Vorlagenzeichenfolge für den Titel des Servermenüs. Paare werden in der Reihenfolge Header, Element übergeben.
- `prompt1` – Vorlagenzeichenfolge für den Titel des Servermenüs. Paare werden in der Reihenfolge Header, Element übergeben.
- `prompt2` – Vorlagenzeichenfolge für den Titel des Servermenüs. Paare werden in der Reihenfolge Header, Element übergeben.
- `prompt3` – Vorlagenzeichenfolge für den Titel des Servermenüs. Paare werden in der Reihenfolge Header, Element übergeben.
- `choice` — Zeile zur Auswahl eines Elements für den entsprechenden Header. Nicht die normale Gump-Taste ID.
- `ElementCaption` — Zeile zur Auswahl eines Elements für den entsprechenden Header. Nicht die normale Gump-Taste ID.
- `choice1` — Zeile zur Auswahl eines Elements für den entsprechenden Header. Nicht die normale Gump-Taste ID.
- `choice2` — Zeile zur Auswahl eines Elements für den entsprechenden Header. Nicht die normale Gump-Taste ID.
- `choice3` — Zeile zur Auswahl eines Elements für den entsprechenden Header. Nicht die normale Gump-Taste ID.

<a name="uo-waitmenu-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-waitmenu-verhalten"></a>
### Verhalten

- Jedes Paar wird an _manager.AddMenuHook(prompt, choice, false) übergeben. Registrierte Formen sind 2/4/6-Argumente. false bezeichnet einen einmaligen Hook; AutoMenu/zwei Argumente VendorMenu verwenden einen konstanten Hook.
- Blockiert das Skript nicht, bis das Menü angezeigt wird. Hook wird vom Manager verbraucht, wenn das Menü geeignet ist; Das Ergebnis der Ausführung durch den Server wird nicht zurückgegeben. Für ein Menü verwenden Sie WaitingMenu, für Hooks - MenuHookPresent.
- Bei Menü-/Auswahlformularen wählt der Manager das erste Menü aus, dessen Titel Eingabeaufforderung enthält, ohne Berücksichtigung der Groß- und Kleinschreibung; SessionMenu wählt das erste Element aus, dessen Name eine Auswahl enthält, wobei die Groß- und Kleinschreibung ebenfalls nicht berücksichtigt wird. Leerer Text ist für jeden geeignet; Numerischer Text ist ein Fragment des Namens, kein Index. Bei erfolgreicher Auswahl wird eine Antwort gesendet und das lokale Menü geschlossen. Ein einmaliger Hook wird erst nach erfolgreicher Auswahl gelöscht; Es bleibt ein permanenter Haken übrig.

<a name="uo-waitmenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waitmenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitMenu");
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Registriert bis zu drei einmalige Menü-Hooks.

```csharp
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Jedes Paar wird an _manager.AddMenuHook(prompt, choice, false) übergeben. Registrierte Formen sind 2/4/6-Argumente. false bezeichnet einen einmaligen Hook; AutoMenu/zwei Argumente VendorMenu verwenden einen konstanten Hook.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

<a name="uo-waitmenu-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Blockiert das Skript nicht, bis das Menü angezeigt wird. Hook wird vom Manager verbraucht, wenn das Menü geeignet ist; Das Ergebnis der Ausführung durch den Server wird nicht zurückgegeben. Für ein Menü verwenden Sie WaitingMenu, für Hooks - MenuHookPresent.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```

---

<a name="uo-waittextentry"></a>
## UO.WaitTextEntry

[Українська](UO-Topic-menus-context-menus#uo-waittextentry) · [Русский](RU-UO-Topic-menus-context-menus#uo-waittextentry) · [English](EN-UO-Topic-menus-context-menus#uo-waittextentry) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waittextentry) · [Français](FR-UO-Topic-menus-context-menus#uo-waittextentry) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waittextentry) · [Español](ES-UO-Topic-menus-context-menus#uo-waittextentry) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waittextentry) · [日本語](JA-UO-Topic-menus-context-menus#uo-waittextentry) · [한국어](KO-UO-Topic-menus-context-menus#uo-waittextentry)

<a name="uo-waittextentry-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitTextEntry(object? arg0);
```

Versucht, Text in den Texteintrag des aktuellen Gumps zu schreiben.

<a name="uo-waittextentry-parameter"></a>
### Parameter

- `Value` – Text bis ToString; als übermittelt gespeichert.

<a name="uo-waittextentry-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-waittextentry-verhalten"></a>
### Verhalten

- ExecuteClientApiCompatibility ruft SetGumpValue(-1, „textentry“, -1, Text(0)) auf. key=-1 ist kein normaler Nullindex: Schreiben ist nur möglich, wenn ein vorhandenes Feld einem solchen ID in der Gump-Implementierung zugeordnet ist.
- Wartet nicht auf einen zukünftigen Gump, öffnet keine Eingabeaufforderung und registriert keinen Hook. Wenn kein passendes Feld vorhanden ist, zeigt SetGumpValue eine Meldung an. Verwenden Sie für ein bekanntes Feld SetGump mit einem expliziten ID/index.

<a name="uo-waittextentry-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waittextentry-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitTextEntry");
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Versucht, Text in den Texteintrag des aktuellen Gumps zu schreiben.

```csharp
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility ruft SetGumpValue(-1, „textentry“, -1, Text(0)) auf. key=-1 ist kein normaler Nullindex: Schreiben ist nur möglich, wenn ein vorhandenes Feld einem solchen ID in der Gump-Implementierung zugeordnet ist.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittextentry-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Wartet nicht auf einen zukünftigen Gump, öffnet keine Eingabeaufforderung und registriert keinen Hook. Wenn kein passendes Feld vorhanden ist, zeigt SetGumpValue eine Meldung an. Verwenden Sie für ein bekanntes Feld SetGump mit einem expliziten ID/index.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```

---

<a name="uo-waitingformenu"></a>
## UO.WaitingForMenu

[Українська](UO-Topic-menus-context-menus#uo-waitingformenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-waitingformenu) · [English](EN-UO-Topic-menus-context-menus#uo-waitingformenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waitingformenu) · [Français](FR-UO-Topic-menus-context-menus#uo-waitingformenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waitingformenu) · [Español](ES-UO-Topic-menus-context-menus#uo-waitingformenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waitingformenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-waitingformenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-waitingformenu)

<a name="uo-waitingformenu-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Die erforderliche Anzahl an Servermenüauftritten ist begrenzt.

<a name="uo-waitingformenu-parameter"></a>
### Parameter

- `delay` – int-Timeout in Millisekunden, negativ wird zu 0. Auch bei 0 wird eine Prüfung durchgeführt.
- `delayValue` – int-Timeout in Millisekunden, negativ wird zu 0. Auch bei 0 wird eine Prüfung durchgeführt.
- `menuCount` – Optionale Anzahl von Auftritten, mindestens 1; Der Standardwert ist 1. Dies ist nicht die Anzahl der Menüpunkte.
- `menuCountValue` – Optionale Anzahl von Auftritten, mindestens 1; Der Standardwert ist 1. Dies ist nicht die Anzahl der Menüpunkte.
- `blockMenu` – Eine optionale Zahl ungleich Null schließt das Menü, wenn die Bedingung erfüllt ist; 0 verlässt ihn.
- `blockMenuValue` – Eine optionale Zahl ungleich Null schließt das Menü, wenn die Bedingung erfüllt ist; 0 verlässt ihn.
- `menuName` – Optionaler genauer Titel, Groß- und Kleinschreibung beachten; leer erlaubt jedem.
- `menuNameValue` – Optionaler genauer Titel, Groß- und Kleinschreibung beachten; leer erlaubt jedem.
- `skillOrSerial` – Optionales letztes Argument: TriggerWaitAction kann zuerst die Fertigkeit mit dem Namen oder das Objekt mit dem Namen serial verwenden. Standardmäßig ist 0 keine Aktion.

<a name="uo-waitingformenu-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – mindestens menuCount verschiedene Vorkommen werden bemerkt und das letzte hat den gewünschten Titel; 0 – Zeitüberschreitung. Das vorhandene Menü kann sofort gezählt werden.

<a name="uo-waitingformenu-verhalten"></a>
### Verhalten

- Nach TriggerWaitAction steht GetLastMenuIdentity; Die neue Identität erhöht den Zähler. Eine leere Identität setzt den Speicher der vorherigen zurück, sodass dasselbe Menü nach dem Schließen/Neuöffnen erneut gezählt werden kann.
- Die Zählgrenze wird nur mit einer neuen Identität überprüft. Wenn und übereinstimmt, schließt blockMenu das Menü. Zwischen den Prüfungen UO.Wait bis 25 ms; Der Header wird anhand der Ordinalzahl überprüft, nicht anhand der Teilzeichenfolge.

<a name="uo-waitingformenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waitingformenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.WaitingForMenu(3000);
UO.Print("WaitingForMenu: " + Convert.ToString(result));
```

<a name="uo-waitingformenu-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Die erforderliche Anzahl an Servermenüauftritten ist begrenzt.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

<a name="uo-waitingformenu-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Nach TriggerWaitAction steht GetLastMenuIdentity; Die neue Identität erhöht den Zähler. Eine leere Identität setzt den Speicher der vorherigen zurück, sodass dasselbe Menü nach dem Schließen/Neuöffnen erneut gezählt werden kann.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

<a name="uo-waitingformenu-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Zählgrenze wird nur mit einer neuen Identität überprüft. Wenn und übereinstimmt, schließt blockMenu das Menü. Zwischen den Prüfungen UO.Wait bis 25 ms; Der Header wird anhand der Ordinalzahl überprüft, nicht anhand der Teilzeichenfolge.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waitingmenu"></a>
## UO.WaitingMenu

[Українська](UO-Topic-menus-context-menus#uo-waitingmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-waitingmenu) · [English](EN-UO-Topic-menus-context-menus#uo-waitingmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waitingmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-waitingmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waitingmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-waitingmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waitingmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-waitingmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-waitingmenu)

<a name="uo-waitingmenu-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.WaitingMenu();
```

Liest _world.ServerMenus.Snapshot().Length != 0.

<a name="uo-waitingmenu-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-waitingmenu-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – ServerMenus hat mindestens ein Menü, 0 – nicht. Hier geht es darum, ein Menü zu haben und nicht auf ein Skript zu warten.

<a name="uo-waitingmenu-verhalten"></a>
### Verhalten

- Liest _world.ServerMenus.Snapshot().Length != 0. Legacy-Servermenüs sind von regulären Server-Gumps und Kontextmenüs getrennt.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="uo-waitingmenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waitingmenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.WaitingMenu();
UO.Print("WaitingMenu: " + Convert.ToString(result));
```

<a name="uo-waitingmenu-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest _world.ServerMenus.Snapshot().Length != 0.

```csharp
UO.Print(UO.WaitingMenu());
```

<a name="uo-waitingmenu-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Liest _world.ServerMenus.Snapshot().Length != 0. Legacy-Servermenüs sind von regulären Server-Gumps und Kontextmenüs getrennt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitingmenu-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
