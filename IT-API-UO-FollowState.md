[Українська](API-UO-FollowState) · [Русский](RU-API-UO-FollowState) · [English](EN-API-UO-FollowState) · [Deutsch](DE-API-UO-FollowState) · [Français](FR-API-UO-FollowState) · [Italiano](IT-API-UO-FollowState) · [Español](ES-API-UO-FollowState) · [繁體中文](ZH-TW-API-UO-FollowState) · [日本語](JA-API-UO-FollowState) · [한국어](KO-API-UO-FollowState)

# UO.FollowState

[Funzioni interne e codice sorgente](IT-Runtime-Movement-Internals#follow-state)

[UO API](IT-Runtime-API-Alphabetical-Index) · [UO.Follow](IT-UO-Topic-movement#uo-follow)

Legge lo stato del percorso Follow associato all’esecuzione corrente dello script. La chiamata è di sola lettura.

## Firma C#

```csharp
int UO.FollowState();
```

## Parametri

Nessun parametro.

## Valore restituito

- `0` — L’esecuzione corrente dello script non ha un percorso Follow attivo.
- `1` — Follow è attivo. Il client può essere in movimento, calcolare il percorso o attendere di riprendere il movimento.
- `2` — Il percorso corrente sta aggirando un ostacolo invisibile.

Il ricalcolo dopo 2 secondi in cui l’invio è possibile senza che alcun passo entri nella coda di invio mantiene lo stato `1`. Lo stato `2` indica l’aggiramento di un ostacolo invisibile.

Quando il valore restituito è `0`, controlla separatamente la posizione del personaggio per verificare se ha raggiunto la destinazione.

## Esempi in C#

`UO.Follow` avvia il movimento in background. Lo script può leggerne lo stato con `UO.FollowState()`.

### 1. Stampare lo stato

```csharp
UO.Print("FollowState = " + UO.FollowState());
```

### 2. Monitorare il percorso verso un punto

Avvia Follow verso la destinazione una sola volta. Leggi lo stato con `UO.FollowState()` finché il percorso è attivo.

```csharp
if (UO.Follow(1430, 1660, "all", 1, false) == 0)
{
    UO.Print("Avvio di Follow rifiutato.");
    return;
}

int previous = 0;
for (int state = UO.FollowState(); state != 0; state = UO.FollowState())
{
    if (state == 2 && previous != 2)
        UO.Print("Follow sta aggirando un ostacolo invisibile.");

    previous = state;
    UO.Wait(100);
}

UO.Print("Movimento Follow terminato.");
```

### 3. Interrompere Follow

`UO.Follow(0)` interrompe il movimento Follow.

```csharp
if (UO.FollowState() != 0)
    UO.Follow(0);
```

## Comandi correlati

- [UO.Follow](IT-UO-Topic-movement#uo-follow)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

Estratto del codice sorgente `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.FollowState", 0,
                _ => new InjectionValue(bridge is IApiFollowStateBridge follow ? follow.FollowState() : 0),
                Array.Empty<string>(),
                new[] { "BRIDGE CONTRACT -> IApiFollowStateBridge.FollowState",
                    "RESULT -> 0 if no owned follow is active, 1 while active, 2 during hidden obstacle recovery" },
                InjectionValueKind.Integer));
```

- **Chiama o usa** · [`ClassicUOInjectionApiBridge.FollowState`](IT-Runtime-Movement-Internals#follow-bridge) → [`BadNewbieInjectionManager.GetFollowState`](IT-Runtime-Movement-Internals#follow-manager) → [`NativeFollowController.GetState`](IT-Runtime-Movement-Internals#follow-state)

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
