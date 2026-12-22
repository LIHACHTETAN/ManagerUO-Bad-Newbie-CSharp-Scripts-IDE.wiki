# UO.FollowAccuracyZ

[Implementación del punto de entrada](ES-Runtime-Entry-Points#entry-uo-followaccuracyz)

[Українська](API-UO-FollowAccuracyZ) · [English](EN-API-UO-FollowAccuracyZ) · [Русский](RU-API-UO-FollowAccuracyZ) · [Deutsch](DE-API-UO-FollowAccuracyZ) · [Français](FR-API-UO-FollowAccuracyZ) · [Italiano](IT-API-UO-FollowAccuracyZ) · [Español](ES-API-UO-FollowAccuracyZ) · [繁體中文](ZH-TW-API-UO-FollowAccuracyZ) · [日本語](JA-API-UO-FollowAccuracyZ) · [한국어](KO-API-UO-FollowAccuracyZ)

Lee o establece la diferencia máxima de altura Z para `Follow` por ID de personaje o NPC.

```csharp
int UO.FollowAccuracyZ();
int UO.FollowAccuracyZ(int accuracyZ);
```

## Parámetros

- `accuracyZ` — Un entero de `0` a `255`. El valor `0` exige la misma altura. El valor predeterminado es `16`.

## Valor devuelto

Sin argumentos, el comando lee la tolerancia. Con un argumento la establece y devuelve el nuevo valor.

## Comportamiento

Los siguientes recorridos de `Follow` por ID de la misma ejecución del script usan esta tolerancia. Un recorrido activo conserva su valor inicial. En `Follow` por coordenadas, una Z numérica exige la altura exacta y `"all"` acepta cualquier altura alcanzable. El argumento `distance` sigue controlando la tolerancia X/Y.

Para aplicar una tolerancia nueva al objetivo actual, cambia el valor y llama a `UO.Follow(serial, distance, running)` una vez con el mismo ID. Un valor fuera del intervalo de `0` a `255` genera un error de script. La tolerancia anterior sigue vigente.

## Ejemplos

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

Para iniciar `Follow` con una tolerancia Z de 5, selecciona primero el personaje o PNJ al que quieres seguir.

```csharp
int serial = UO.LastTarget();
if (serial != 0)
{
    UO.FollowAccuracyZ(5);
    UO.Print($"Follow = {UO.Follow(serial, 1, true)}");
}
```

[UO.Follow](ES-API-UO-Follow) · [UO.FollowState](ES-API-UO-FollowState)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementación del comando

Extracto del código fuente `InjectionApiUO.cs`.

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

- **Llama o utiliza** · `InjectionRuntimeState.FollowAccuracyZ` → `NativeFollowController.Start`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
