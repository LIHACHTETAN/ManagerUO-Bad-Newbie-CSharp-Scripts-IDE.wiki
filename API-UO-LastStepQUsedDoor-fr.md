# UO.LastStepQUsedDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit ou modifie manuellement la marque de la tentative d'ouverture de la porte avec la dernière commande StepQ.

## Syntaxe exacte

```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

## Paramètres

- `value` — Entier facultatif. Exactement ce numéro est stocké avec l'argument ; sans argument, la lecture est effectuée.

## Retour

Integer — marque enregistrée. Le StepQ habituel le réinitialise à 0 et, lorsque moveOpenDoor est activé, écrit le résultat de TryOpenDoorForStep : 1 si une tentative est détectée, 0 sinon. Le formulaire manuel autorise d'autres numéros. Il ne s'agit pas d'une porte serial ni d'une confirmation de son ouverture.

## Comportement

- Le contrôle ne lit pas l'état de la porte sur le serveur. L'appel de secours OpenDoor ne modifie pas le top zéro.
- Si StepQ échoue prématurément en raison d'une connexion/endurance, la réinitialisation n'est pas encore effectuée, la valeur précédente peut donc rester.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit ou modifie manuellement la marque de la tentative d'ouverture de la porte avec la dernière commande StepQ.

Formulaires enregistrés :
```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

Le contrôle ne lit pas l'état de la porte sur le serveur. L'appel de secours OpenDoor ne modifie pas le top zéro.

Fragment testé C# :
```csharp
case "laststepquseddoor":
                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);
                    return new InjectionValue(state.LastStepUsedDoor);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer — marque enregistrée. Le StepQ habituel le réinitialise à 0 et, lorsque moveOpenDoor est activé, écrit le résultat de TryOpenDoorForStep : 1 si une tentative est détectée, 0 sinon. Le formulaire manuel autorise d'autres numéros. Il ne s'agit pas d'une porte serial ni d'une confirmation de son ouverture.


## Exemples

### Marque de lecture

```vb
# Marque de lecture
#
# Lit ou modifie manuellement la marque de la tentative d'ouverture de la porte avec la dernière commande StepQ.
#
# Integer — marque enregistrée. Le StepQ habituel le réinitialise à 0 et lorsque moveOpenDoor est allumé
# écrit le résultat TryOpenDoorForStep : 1 si une tentative est détectée, 0 sinon. Formulaire manuel
# autorise d'autres numéros. Il ne s'agit pas d'une porte serial ni d'une confirmation de son ouverture.

SUB Main()
    # Sans arguments, le numéro stocké est lu.
    # Ne l'utilisez pas comme ID pour UseObject.

    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Explication des paramètres et du déroulement:**

- Sans arguments, le numéro stocké est lu.
- Ne l'utilisez pas comme ID pour UseObject.

### Réinitialiser avant de tenter une étape

```vb
# Réinitialiser avant de tenter une étape
#
# Lit ou modifie manuellement la marque de la tentative d'ouverture de la porte avec la dernière commande StepQ.
#
# Integer — marque enregistrée. Le StepQ habituel le réinitialise à 0 et lorsque moveOpenDoor est allumé
# écrit le résultat TryOpenDoorForStep : 1 si une tentative est détectée, 0 sinon. Formulaire manuel
# autorise d'autres numéros. Il ne s'agit pas d'une porte serial ni d'une confirmation de son ouverture.

SUB Main()
    # value=0 efface la marque précédente. direction=2 - E ; run=FALSE.
    # Le résultat StepQ et le repère de porte ont des significations différentes.

    UO.LastStepQUsedDoor(0)
    VAR status = UO.StepQ(2, FALSE)
    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Explication des paramètres et du déroulement:**

- value=0 efface la marque précédente. direction=2 - E ; run=FALSE.
- Le résultat StepQ et le repère de porte ont des significations différentes.

### Enregistrer et restaurer la marque

```vb
# Enregistrer et restaurer la marque
#
# Lit ou modifie manuellement la marque de la tentative d'ouverture de la porte avec la dernière commande StepQ.
#
# Integer — marque enregistrée. Le StepQ habituel le réinitialise à 0 et lorsque moveOpenDoor est allumé
# écrit le résultat TryOpenDoorForStep : 1 si une tentative est détectée, 0 sinon. Formulaire manuel
# autorise d'autres numéros. Il ne s'agit pas d'une porte serial ni d'une confirmation de son ouverture.

SUB Main()
    # previous — valeur enregistrée.
    # La récupération manuelle n'effectue aucune action sur la porte.

    VAR previous = UO.LastStepQUsedDoor()
    UO.LastStepQUsedDoor(0)
    UO.Print(STR(UO.LastStepQUsedDoor()))
    UO.LastStepQUsedDoor(previous)
END SUB
```

**Explication des paramètres et du déroulement:**

- previous — valeur enregistrée.
- La récupération manuelle n'effectue aucune action sur la porte.

---

[ru](API-UO-LastStepQUsedDoor) · [en](API-UO-LastStepQUsedDoor-en) · [uk](API-UO-LastStepQUsedDoor-uk) · [de](API-UO-LastStepQUsedDoor-de) · [fr](API-UO-LastStepQUsedDoor-fr) · [it](API-UO-LastStepQUsedDoor-it) · [es](API-UO-LastStepQUsedDoor-es) · [zh-tw](API-UO-LastStepQUsedDoor-zh-tw) · [ja](API-UO-LastStepQUsedDoor-ja) · [ko](API-UO-LastStepQUsedDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
