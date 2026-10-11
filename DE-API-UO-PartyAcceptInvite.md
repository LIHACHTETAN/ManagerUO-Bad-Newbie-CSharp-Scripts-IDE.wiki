[Українська](API-UO-PartyAcceptInvite) · [Русский](RU-API-UO-PartyAcceptInvite) · [English](EN-API-UO-PartyAcceptInvite) · [Deutsch](DE-API-UO-PartyAcceptInvite) · [Français](FR-API-UO-PartyAcceptInvite) · [Italiano](IT-API-UO-PartyAcceptInvite) · [Español](ES-API-UO-PartyAcceptInvite) · [繁體中文](ZH-TW-API-UO-PartyAcceptInvite) · [日本語](JA-API-UO-PartyAcceptInvite) · [한국어](KO-API-UO-PartyAcceptInvite)

# UO.PartyAcceptInvite

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.PartyAcceptInvite();
```

Akzeptiert die gespeicherte Einladung zur Gruppe.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- PartyAcceptInvite, wenn Party.Inviter ungleich Null ist, sendet RequestPartyAccept, weist lokal Leader=Inviter zu und löscht Inviter. Ohne Einladung gibt es keine Aktion.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Akzeptiert die gespeicherte Einladung zur Gruppe.

```csharp
UO.PartyAcceptInvite();
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- PartyAcceptInvite, wenn Party.Inviter ungleich Null ist, sendet RequestPartyAccept, weist lokal Leader=Inviter zu und löscht Inviter. Ohne Einladung gibt es keine Aktion.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyAcceptInvite();
    UO.Print(UO.InParty());
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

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
        UO.PartyAcceptInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```
