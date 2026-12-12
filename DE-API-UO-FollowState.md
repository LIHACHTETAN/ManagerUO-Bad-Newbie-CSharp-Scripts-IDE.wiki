[Українська](API-UO-FollowState) · [Русский](RU-API-UO-FollowState) · [English](EN-API-UO-FollowState) · [Deutsch](DE-API-UO-FollowState) · [Français](FR-API-UO-FollowState) · [Italiano](IT-API-UO-FollowState) · [Español](ES-API-UO-FollowState) · [繁體中文](ZH-TW-API-UO-FollowState) · [日本語](JA-API-UO-FollowState) · [한국어](KO-API-UO-FollowState)

# UO.FollowState

[Interne Funktionen und Quellcode](DE-Runtime-Movement-Internals#follow-state)

[UO API](DE-Runtime-API-Alphabetical-Index) · [UO.Follow](DE-UO-Topic-movement#uo-follow)

Liest den Status der Follow-Route, die der aktuellen Skriptausführung gehört. Die Abfrage ist schreibgeschützt.

## C#-Signatur

```csharp
int UO.FollowState();
```

## Parameter

Keine Parameter.

## Rückgabewert

- `0` — Der aktuellen Skriptausführung ist keine aktive Follow-Route zugeordnet.
- `1` — Follow ist aktiv. Der Client kann sich bewegen, eine Route berechnen oder auf die Fortsetzung der Bewegung warten.
- `2` — Die aktuelle Route führt gerade um ein unsichtbares Hindernis herum.

Die Neuberechnung nach 2 Sekunden Sendebereitschaft ohne Schritt in der Ausgangswarteschlange bleibt im Status `1`. Status `2` zeigt an, dass ein unsichtbares Hindernis umgangen wird.

Prüfe bei Rückgabewert `0` die Position des Charakters separat, um festzustellen, ob er das Ziel erreicht hat.

## C#-Beispiele

`UO.Follow` startet die Bewegung im Hintergrund. Das Skript kann ihren Status mit `UO.FollowState()` abfragen.

### 1. Status ausgeben

```csharp
UO.Print("FollowState = " + UO.FollowState());
```

### 2. Route zu einem Punkt beobachten

Starte Follow zum Zielpunkt einmal. Frage den Status mit `UO.FollowState()` ab, solange die Route aktiv ist.

```csharp
if (UO.Follow(1430, 1660, "all", 1, false) == 0)
{
    UO.Print("Follow-Start wurde abgelehnt.");
    return;
}

int previous = 0;
for (int state = UO.FollowState(); state != 0; state = UO.FollowState())
{
    if (state == 2 && previous != 2)
        UO.Print("Follow umgeht ein unsichtbares Hindernis.");

    previous = state;
    UO.Wait(100);
}

UO.Print("Follow wurde beendet.");
```

### 3. Follow beenden

`UO.Follow(0)` beendet die Follow-Bewegung.

```csharp
if (UO.FollowState() != 0)
    UO.Follow(0);
```

## Verwandte Befehle

- [UO.Follow](DE-UO-Topic-movement#uo-follow)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

Ausschnitt aus dem Quellcode `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.FollowState", 0,
                _ => new InjectionValue(bridge is IApiFollowStateBridge follow ? follow.FollowState() : 0),
                Array.Empty<string>(),
                new[] { "BRIDGE CONTRACT -> IApiFollowStateBridge.FollowState",
                    "RESULT -> 0 if no owned follow is active, 1 while active, 2 during hidden obstacle recovery" },
                InjectionValueKind.Integer));
```

- **Ruft auf oder verwendet** · [`ClassicUOInjectionApiBridge.FollowState`](DE-Runtime-Movement-Internals#follow-bridge) → [`BadNewbieInjectionManager.GetFollowState`](DE-Runtime-Movement-Internals#follow-manager) → [`NativeFollowController.GetState`](DE-Runtime-Movement-Internals#follow-state)

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
