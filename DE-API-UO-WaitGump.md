[Українська](API-UO-WaitGump) · [Русский](RU-API-UO-WaitGump) · [English](EN-API-UO-WaitGump) · [Deutsch](DE-API-UO-WaitGump) · [Français](FR-API-UO-WaitGump) · [Italiano](IT-API-UO-WaitGump) · [Español](ES-API-UO-WaitGump) · [繁體中文](ZH-TW-API-UO-WaitGump) · [日本語](JA-API-UO-WaitGump) · [한국어](KO-API-UO-WaitGump)

# UO.WaitGump

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.WaitGump(object? arg0);
void UO.WaitGump(object? arg0, object? arg1);
void UO.WaitGump(object? arg0, object? arg1, object? arg2);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Registriert eine Folge einmaliger Reaktionen auf Schaltflächen. Das Skript läuft sofort weiter; Das Fehlen eines Fensters führt nicht zu einer Verzögerung von 30 Sekunden.

## Parameter

- `triggerId` - int ButtonID oder numerisch string. Eine Zeile kann eine Sequenz bis | enthalten oder ein Komma. Formen mit 2..16-Argumenten nehmen eine Sequenz an; Sie erlauben auch Arrays und verschachtelte Sequenzen. Alle ID werden vor der Anmeldung geklärt. Eine leere Sequenz, mehr als 256 an ausstehenden Client-Schaltflächen oder eine Verschachtelung von mehr als 32 Ebenen führen zu einem Fehler ohne teilweise Registrierung.
- `Value` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger1` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger2` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger3` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger4` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger5` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger6` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger7` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger8` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger9` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger10` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger11` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger12` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger13` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger14` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger15` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger16` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.

## Rückgabewert

void – gibt nichts zurück: weder Erfolg, noch einen neuen Wert, noch Serverbestätigung.

## Verhalten

- Sucht nach einem echten Activate-Button mit der gewünschten ButtonID; Schaltflächen zum Wechseln von Seiten und Fenstern ohne die erforderliche Schaltfläche werden übersprungen. Nachfolgende ID umgehen nicht das erste Warten. Für eine Markup-Übermittlung – nicht mehr als eine Antwort in einem Fenster. Das aktualisierte Markup kann dasselbe Fensterobjekt verwenden.
- Der nächste WaitGump desselben Skripts schließt seine ausstehende Sequenz ab. Die Suche ist nicht auf GumpID beschränkt: Verwenden Sie NumGumpButton oder SendGumpSelect für eine genaue Auswahl. ButtonID=0 funktioniert nur, wenn eine vorhandene Aktivierungsschaltfläche mit ID 0 vorhanden ist; Dies ist kein universeller Verschluss.
- Der normale Abschluss des Vorgangs erspart das Warten. Wenn Sie den Eigentümer oder Terminate mit seinem Namen stornieren, werden seine Wartezeiten entfernt; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Eine Antwort: direktes Drehbuch

**Parameter und Ablauf:**

- 100 – ButtonID der Antwort. WaitGump registriert es vor UseObject; Eine weitere Ausführung bedeutet nicht, dass der Server die Antwort bereits akzeptiert hat.

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

### 2. Mehrere Schritte – Skriptfunktion

**Parameter und Ablauf:**

- 7, 22 und 1 sind die ButtonIDs der sequentiellen Formulare. Diese ID werden der Reihe nach überprüft. Die Anzahl der Argumente gibt nicht die Verzögerung an; Der Anruf protokolliert die gesamte Sequenz.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. Erwartungen abbrechen – Skriptklasse

**Parameter und Ablauf:**

- Die Zeile 7|22|1 gibt die gleiche Reihenfolge an. TerminateAll löscht dann alle ausstehenden Gumps und stoppt alle Vorgänge; Dies ist eine globale Aktion.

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
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```
