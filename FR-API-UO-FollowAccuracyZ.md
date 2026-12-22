# UO.FollowAccuracyZ

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-followaccuracyz)

[Українська](API-UO-FollowAccuracyZ) · [English](EN-API-UO-FollowAccuracyZ) · [Русский](RU-API-UO-FollowAccuracyZ) · [Deutsch](DE-API-UO-FollowAccuracyZ) · [Français](FR-API-UO-FollowAccuracyZ) · [Italiano](IT-API-UO-FollowAccuracyZ) · [Español](ES-API-UO-FollowAccuracyZ) · [繁體中文](ZH-TW-API-UO-FollowAccuracyZ) · [日本語](JA-API-UO-FollowAccuracyZ) · [한국어](KO-API-UO-FollowAccuracyZ)

Lit ou définit l’écart maximal de hauteur Z pour `Follow` à partir de l’identifiant d’un personnage ou d’un PNJ.

```csharp
int UO.FollowAccuracyZ();
int UO.FollowAccuracyZ(int accuracyZ);
```

## Paramètres

- `accuracyZ` — Un entier de `0` à `255`. La valeur `0` exige la même hauteur. La valeur par défaut est `16`.

## Valeur renvoyée

Sans argument, la commande lit la tolérance. Avec un argument, elle définit la tolérance et renvoie la nouvelle valeur.

## Comportement

Les prochains trajets `Follow` lancés par identifiant pendant la même exécution du script utilisent cette tolérance. Un trajet déjà actif garde sa valeur initiale. Avec des coordonnées, un Z numérique impose la hauteur exacte et `"all"` accepte toute hauteur accessible. L’argument `distance` règle toujours la tolérance X/Y.

Pour appliquer une nouvelle tolérance à la cible actuelle, définissez la valeur puis appelez `UO.Follow(serial, distance, running)` une seule fois avec le même ID. Une valeur hors de la plage de `0` à `255` provoque une erreur de script. La tolérance précédente reste en vigueur.

## Exemples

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

Pour démarrer `Follow` avec une tolérance Z de 5, sélectionnez d’abord le personnage ou le PNJ à suivre.

```csharp
int serial = UO.LastTarget();
if (serial != 0)
{
    UO.FollowAccuracyZ(5);
    UO.Print($"Follow = {UO.Follow(serial, 1, true)}");
}
```

[UO.Follow](FR-API-UO-Follow) · [UO.FollowState](FR-API-UO-FollowState)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implémentation de la commande

Extrait du code source `InjectionApiUO.cs`.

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

- **Appelle ou utilise** · `InjectionRuntimeState.FollowAccuracyZ` → `NativeFollowController.Start`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
