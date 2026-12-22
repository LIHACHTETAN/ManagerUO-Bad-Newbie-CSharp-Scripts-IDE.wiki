# UO.FollowAccuracyZ

[Implementazione del punto di ingresso](IT-Runtime-Entry-Points#entry-uo-followaccuracyz)

[Українська](API-UO-FollowAccuracyZ) · [English](EN-API-UO-FollowAccuracyZ) · [Русский](RU-API-UO-FollowAccuracyZ) · [Deutsch](DE-API-UO-FollowAccuracyZ) · [Français](FR-API-UO-FollowAccuracyZ) · [Italiano](IT-API-UO-FollowAccuracyZ) · [Español](ES-API-UO-FollowAccuracyZ) · [繁體中文](ZH-TW-API-UO-FollowAccuracyZ) · [日本語](JA-API-UO-FollowAccuracyZ) · [한국어](KO-API-UO-FollowAccuracyZ)

Legge o imposta la differenza di quota Z massima per `Follow` tramite l’ID di un personaggio o PNG.

```csharp
int UO.FollowAccuracyZ();
int UO.FollowAccuracyZ(int accuracyZ);
```

## Parametri

- `accuracyZ` — Un numero intero da `0` a `255`. Il valore `0` richiede la stessa quota. Il valore predefinito è `16`.

## Valore restituito

Senza argomenti il comando legge la tolleranza. Con un argomento la imposta e restituisce il nuovo valore.

## Comportamento

I successivi percorsi `Follow` per ID nella stessa esecuzione dello script usano questa tolleranza. Un percorso già attivo mantiene il valore iniziale. In `Follow` per coordinate, una Z numerica richiede la quota esatta e `"all"` accetta qualsiasi quota raggiungibile. L’argomento `distance` continua a regolare la tolleranza X/Y.

Per applicare una nuova tolleranza al bersaglio attuale, imposta il valore e chiama `UO.Follow(serial, distance, running)` una volta con lo stesso ID. Un valore al di fuori dell’intervallo da `0` a `255` genera un errore dello script. La tolleranza precedente rimane valida.

## Esempi

```csharp
// Read and temporarily set the maximum Z difference for Follow by ID.
int savedAccuracyZ = UO.FollowAccuracyZ();
try
{
    UO.Print($"FollowAccuracyZ = {UO.FollowAccuracyZ(5)}");
}
finally
{
    UO.FollowAccuracyZ(savedAccuracyZ);
}
```

Per avviare `Follow` con una tolleranza Z di 5, seleziona prima il personaggio o il PNG da seguire.

```csharp
int serial = UO.LastTarget();
if (serial != 0)
{
    UO.FollowAccuracyZ(5);
    UO.Print($"Follow = {UO.Follow(serial, 1, true)}");
}
```

[UO.Follow](IT-API-UO-Follow) · [UO.FollowState](IT-API-UO-FollowState)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

Estratto del codice sorgente `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.FollowAccuracyZ", 0,
                _ => new InjectionValue(state.FollowAccuracyZ), Array.Empty<string>(),
                new[] { "STATE -> InjectionRuntimeState.FollowAccuracyZ; default 16" },
                InjectionValueKind.Integer));
            metadata.Add(new NativeSubrutineDefinition("UO.FollowAccuracyZ", 1,
                values =>
                {
                    if (values[0].Kind != InjectionValueKind.Integer || values[0].Integer is < 0 or > 255)
                        throw new NativeSubrutineException("UO.FollowAccuracyZ requires an integer from 0 to 255.");
                    state.FollowAccuracyZ = values[0].Integer;
                    return new InjectionValue(state.FollowAccuracyZ);
                }, new[] { "accuracyZ" },
                new[] { "STATE -> InjectionRuntimeState.FollowAccuracyZ; applies to the next Follow by target ID" },
                InjectionValueKind.Integer));
```

- **Chiama o usa** · `InjectionRuntimeState.FollowAccuracyZ` → `NativeFollowController.Start`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
