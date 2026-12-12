[Українська](API-UO-FollowState) · [Русский](RU-API-UO-FollowState) · [English](EN-API-UO-FollowState) · [Deutsch](DE-API-UO-FollowState) · [Français](FR-API-UO-FollowState) · [Italiano](IT-API-UO-FollowState) · [Español](ES-API-UO-FollowState) · [繁體中文](ZH-TW-API-UO-FollowState) · [日本語](JA-API-UO-FollowState) · [한국어](KO-API-UO-FollowState)

# UO.FollowState

[Fonctions internes et code source](FR-Runtime-Movement-Internals#follow-state)

[UO API](FR-Runtime-API-Alphabetical-Index) · [UO.Follow](FR-UO-Topic-movement#uo-follow)

Renvoie l’état de l’itinéraire Follow qui appartient à l’exécution en cours du script.

## Signature C#

```csharp
int UO.FollowState();
```

## Paramètres

Cette commande ne prend aucun paramètre.

## Valeur de retour

- `0` — L’exécution en cours du script ne possède aucun itinéraire Follow actif.
- `1` — Follow est actif. Le moteur peut encore calculer l’itinéraire ou attendre le déplacement.
- `2` — Le moteur contourne un obstacle invisible sur l’itinéraire Follow en cours.

Le recalcul après 2 secondes sans mise en file d’un pas alors que l’envoi est possible conserve l’état `1`. L’état `2` indique le contournement d’un obstacle invisible.

La commande se contente de lire l’état de l’exécution en cours du script. Si elle renvoie 0, vérifiez la position du personnage pour confirmer son arrivée.

## Scripts C# autonomes

Vous pouvez enregistrer chacun des deux premiers exemples dans un fichier `.csx` distinct et l’exécuter dans l’IDE.

### 1. Afficher l’état actuel

```csharp
UO.Print("FollowState = " + UO.FollowState());
```

### 2. Lancer un itinéraire et consulter son état

Lancez Follow une seule fois vers la destination. Utilisez UO.FollowState() pour suivre l’itinéraire, y compris pendant le contournement d’un obstacle invisible.

```csharp
if (UO.Follow(1430, 1660, "all", 1, false) == 0)
{
    UO.Print("La demande Follow a été refusée.");
    return;
}

int previous = 0;
for (int state = UO.FollowState(); state != 0; state = UO.FollowState())
{
    if (state == 2 && previous != 2)
        UO.Print("Le contournement d’un obstacle invisible est en cours.");

    previous = state;
    UO.Wait(100);
}

UO.Print("Follow est terminé. Vérifiez la position pour confirmer l’arrivée.");
```

### 3. Arrêter Follow et consulter son état

Appelez UO.Follow(0) pour arrêter Follow, puis consultez son état avec UO.FollowState().

```csharp
if (UO.FollowState() != 0)
    UO.Follow(0);
```

## Commandes associées

- [UO.Follow](FR-UO-Topic-movement#uo-follow)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implémentation de la commande

Extrait du code source `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.FollowState", 0,
                _ => new InjectionValue(bridge is IApiFollowStateBridge follow ? follow.FollowState() : 0),
                Array.Empty<string>(),
                new[] { "BRIDGE CONTRACT -> IApiFollowStateBridge.FollowState",
                    "RESULT -> 0 if no owned follow is active, 1 while active, 2 during hidden obstacle recovery" },
                InjectionValueKind.Integer));
```

- **Appelle ou utilise** · [`ClassicUOInjectionApiBridge.FollowState`](FR-Runtime-Movement-Internals#follow-bridge) → [`BadNewbieInjectionManager.GetFollowState`](FR-Runtime-Movement-Internals#follow-manager) → [`NativeFollowController.GetState`](FR-Runtime-Movement-Internals#follow-state)

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
