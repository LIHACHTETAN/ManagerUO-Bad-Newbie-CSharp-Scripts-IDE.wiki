[Українська](API-UO-SetEventProc) · [Русский](RU-API-UO-SetEventProc) · [English](EN-API-UO-SetEventProc) · [Deutsch](DE-API-UO-SetEventProc) · [Français](FR-API-UO-SetEventProc) · [Italiano](IT-API-UO-SetEventProc) · [Español](ES-API-UO-SetEventProc) · [繁體中文](ZH-TW-API-UO-SetEventProc) · [日本語](JA-API-UO-SetEventProc) · [한국어](KO-API-UO-SetEventProc)

# UO.SetEventProc

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetEventProc(object? arg0, object? arg1);
```

Bezeichnet eine Prozedur, die der Client ausführt, wenn sich ein beobachteter Zustand ändert: zum Beispiel wenn Gesundheit verloren geht, Mana sich ändert oder ein neues mobile erscheint. Ermöglicht die Trennung der Reaktion vom Hauptzyklus. Die Registrierung selbst führt nichts aus: Das Hauptskript muss aktiv bleiben; C#-Kontrollpunkte, WaitAsync und UO.Wait verarbeiten Ereignisse.

## Parameter

- `Eventname` – Eine Zeichenfolge mit einem von fünf Namen: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Der Fall ist nicht wichtig; das Präfix ev ist akzeptabel, zum Beispiel evChangeMana. Leerzeichen an den Rändern werden entfernt. Es gibt keinen numerischen Veranstaltungskatalog; Ein beliebiger Name erstellt kein neues Ereignis.

## Rückgabewert

void – kein Wert. Aufruf auf separater Leitung, ohne var-Ergebnis = und ohne Vergleich mit true/1. Durch den Abschluss der Registrierung wird nicht bestätigt, dass der Handler gefunden oder gestartet wurde oder dass der Server eine Aktion ausgeführt hat. Wenn der Prozedurname im Ereignis nicht gefunden wird, erfolgt der Aufruf nicht.

## Verhalten

- Beide Argumente sind erforderlich. Das Abonnement ist wiederkehrend: Neu erkannte Änderungen führen zu neuen Startversuchen. In einem laufenden Skript wird ein Handler einem normalisierten Ereignisnamen zugewiesen; Durch die erneute Registrierung wird dieser ersetzt und der ursprüngliche Snapshot aktualisiert. SetEventProc(event, "") meldet sich im selben Skript ab. Für eine einmalige Reaktion verwenden Sie SetEvent(Ereignis, true, false, „Handler“).
- ChangeHitPoints vergleicht den aktuellen HP self mit dem vorherigen Schnappschuss; Löst sowohl beim Verlust als auch bei der Wiederherstellung der Gesundheit aus. ChangeMana und ChangeStamina reagieren in beide Richtungen ähnlich. Es geht nicht nur um Schaden, Manaverbrauch oder Erschöpfung.
- Der Tod wird durch den Übergang lebendig → tot ausgelöst. Das Registrieren eines bereits toten Zeichens ruft nicht sofort den Handler auf; Ein erneutes Sterben nach der Auferstehung kann es erneut auslösen.
- SeeNewPlayer vergleicht die Menge der heruntergeladenen Mobiltelefone mit Ausnahme von 0 und self. Der Name bedeutet nicht, dass der tatsächliche Spieler getestet wird: Dazu gehören NPC und Kreaturen. Ein oder mehrere neue serial pro Prüfung verursachen einen Startversuch. Auch die Rückkehr des verstorbenen mobile aus dem geladenen Satz kann als Neuauftritt gewertet werden. ID wird nicht an den Handler übergeben – die notwendigen Objekte müssen separat gefunden werden.
- UO.Wait und WaitAsync unterteilen die Wartezeit in Intervalle bis zu 25 ms und prüfen nach jedem Ereignis auf Ereignisse; UO.Wait(0) führt auch die Prüfung durch. Hierbei wird der verfügbare Status abgefragt, anstatt jedes Netzwerkpaket abzufangen: Schnelle Änderungen und Rückgaben zwischen Überprüfungen können übersehen werden. In einem Rechenzyklus ohne UO.Wait oder nach Abschluss des Hauptskripts erfolgt keine ständige Überwachung.
- Der Handlername ist über RegisterRoutine dem C#-Delegierten vorab zugeordnet. Der Rückruf wird in dieser Sitzung asynchron ausgeführt. Eine Aufgabe überlagert sich nicht. Nach dem Ende des Hauptskripts sind ihr weitere Aktionen untersagt.
- Ein Abonnement bezieht sich auf eine Instanz eines laufenden Skripts. Entfernen Sie es in Main, das es erstellt hat: Der gleichnamige Befehl in einem separat gestarteten Handler ändert seine eigenen Abonnements. Durch das Aufheben der Registrierung wird ein bereits ausgeführter Handler nicht gestoppt. Verwenden Sie try/`finally` für einen normalen Exit oder einen behandelbaren Fehler. Force Stop stoppt auch die weitere Abfrage dieses Skripts.
- Ein unbekannter, nicht leerer Ereignisname wird bei der Registrierung mit einer Systemmeldung abgewiesen. Ein leerer Name bringt nichts. Das Vorhandensein eines Handlers wird nur bei Auslösung überprüft. Es ist besser, einen Fehler im Namen im Voraus über SubExists zu erkennen und das Skript in IDE zu überprüfen.

In C# muss der Handler explizit registriert werden: RegisterRoutine("Handler", Handler). Änderungen an HP, Mana und Ausdauer erfolgen über die native Ereigniswarteschlange; Tod und SeeNewPlayer werden anhand von Schnappschüssen der lokalen Welt überprüft. Direkte Abonnements mit Argumenten sind über SubscribeEvent("UO.JournalEntry", Handler) und ähnliche native Namen verfügbar. Alle Abonnements werden freigegeben, wenn diese Ausführung abgeschlossen oder storniert ist.

## Hochgeladene C#-Dateien

Zusätzlich zu lokalen Delegaten unterstützt der aktuelle Manager explizit geladene C#-Einträge mit einem Schlüssel wie Child.csx::Main. SubExists und FunRunning akzeptieren einen solchen Schlüssel; CallSub führt die Datei ohne Args aus und Exec("exec Child.csx::Main 'north gate' 42") übergibt Args. Der Schlüssel mit Leerzeichen ist in Anführungszeichen innerhalb von Exec eingeschlossen. Ein eindeutiger Kurzname ist akzeptabel, ein mehrdeutiger Name wählt keine zufällige Datei aus. Die örtliche Anmeldung hat Vorrang. Ein Dateistart erhält seinen eigenen Kontext und seine eigene Lebensdauer in der aktuellen Welt/im aktuellen Manager; Lokale Delegierte gehören zu der Ausführung, die sie registriert hat.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Überwachen Sie Gesundheitsänderungen 10 Sekunden lang – direktes Skript

**Parameter und Ablauf:**

- ChangeHitPoints beobachtet HP seines Charakters. OnHealthChanged – Name der Methode unter/über Main in derselben geladenen Datei. UO.Wait verarbeitet Ereignisse; Ein leeres zweites Argument verhindert die Wiederholung.
- Der Hundeführer warnt nur und wählt die Behandlung nicht automatisch aus. Beim Wechsel von HP 60 → 50 → 70 werden zwei Reaktionen durchgeführt; Dies ist kein Trefferzähler.

```csharp
var registrationOnHealthChanged = RegisterRoutine("OnHealthChanged", OnHealthChanged);
UO.SetEventProc("ChangeHitPoints", "OnHealthChanged");
try
{
    for (int tick = (int)(1); tick <= 40; tick += (int)(1))
    {
        UO.Wait(250);
    }
}
finally
{
    UO.SetEventProc("ChangeHitPoints", "");
}

void OnHealthChanged()
{
    var hp = UO.HP();
    if (Truth(hp < 40))
    {
        UO.Print("Low health: " + Convert.ToString(hp) + ". Check healing or retreat.");
    }
    else
    {
        UO.Print("Health changed: " + Convert.ToString(hp));
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Die Überwachung von Mana und Ausdauer während der Vorbereitung ist eine Skriptfunktion

**Parameter und Ablauf:**

- evChangeMana und ChangeMana sind ein Ereignis. Es gibt zwei unabhängige Abonnements und zwei verschiedene Handler, nicht zwei Handler mit demselben Namen. Die Schwellenwerte 20 und 10 können geändert werden.
- Die Wartezeit beträgt 5 Sekunden. Die Ressourcenwiederherstellung wird ebenfalls erkannt, es wird jedoch keine Warnung ausgegeben, wenn der Wert bereits über dem Schwellenwert liegt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnManaChanged = RegisterRoutine("OnManaChanged", OnManaChanged);
    var registrationOnStaminaChanged = RegisterRoutine("OnStaminaChanged", OnStaminaChanged);
    UO.SetEventProc("evChangeMana", "OnManaChanged");
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged");
    try
    {
        for (int tick = (int)(1); tick <= 20; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEventProc("ChangeMana", "");
        UO.SetEventProc("ChangeStamina", "");
    }

    return null;
}

void OnManaChanged()
{
    if (Truth(UO.Mana() < 20))
    {
        UO.Print("Mana below 20: postpone expensive spells");
    }
}

void OnStaminaChanged()
{
    if (Truth(UO.Stamina() < 10))
    {
        UO.Print("Stamina below 10: consider a movement break");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Beachten Sie neue Mobiltelefone und deaktivieren Sie dann die Überwachung – Skriptklasse

**Parameter und Ablauf:**

- SeeNewPlayer erkennt das Vorkommen von serial in der geladenen Gruppe von Mobiltelefonen, einschließlich NPC. Das gleichzeitige Laden von fünf Kreaturen garantiert nicht fünf Beschwörungen.
- GetMobiles() – separates Lesen des tatsächlichen Satzes, nicht ID vom Ereignis. Um einen Feind auszuwählen, sind explizite Bedingungen erforderlich. Das Beispiel greift niemanden absichtlich an.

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
        var registrationOnMobileAppeared = RegisterRoutine("OnMobileAppeared", OnMobileAppeared);
        UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared");
        try
        {
            UO.Wait(5000);
        }
        finally
        {
            UO.SetEventProc("SeeNewPlayer", "");
        }

        UO.Wait(1000);
        return null;
    }

    void OnMobileAppeared()
    {
        var mobiles = UO.GetMobiles();
        UO.Print("Loaded mobiles now: " + Convert.ToString(ArrayLength(mobiles)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
