# UO.MoveOn

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Permet les étapes clés compatibles PMove.

## Syntaxe exacte

```text
UO.MoveOn() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.

## Comportement

- Modifie l'indicateur MoveEnabled dans l'état runtime. Il ne s'agit pas d'un verrouillage de caractères universel : NewMoveXY, MoveXYZ, Step et la souris ne sont pas contrôlés par ce drapeau.
- MoveOff n'arrête pas un Pathfinder déjà en cours d'exécution ; cela nécessite MoverStop.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. MoveOn

Permet les étapes clés compatibles PMove.

Formulaires enregistrés :
```text
UO.MoveOn() -> Unit
```

Modifie l'indicateur MoveEnabled dans l'état runtime. Il ne s'agit pas d'un verrouillage de caractères universel : NewMoveXY, MoveXYZ, Step et la souris ne sont pas contrôlés par ce drapeau.

Fragment testé C# :
```csharp
public void MoveOn() => bridge.EnableMove(true);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `MoveOn`.

#### 2. EnableMove

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

MoveOff n'arrête pas un Pathfinder déjà en cours d'exécution ; cela nécessite MoverStop.

Fragment testé C# :
```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `EnableMove`.

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.


## Exemples

### Modifier la résolution des étapes clés

```vb
# Modifier la résolution des étapes clés
#
# Permet les étapes clés compatibles PMove.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # Il n'y a pas d'arguments.
    # L'indicateur PMove est modifié, sans valeur de retour.

    UO.MoveOn()
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments.
- L'indicateur PMove est modifié, sans valeur de retour.

### Autoriser explicitement le PMove suivant

```vb
# Autoriser explicitement le PMove suivant
#
# Permet les étapes clés compatibles PMove.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # MoveOn comprend les étapes clés avant PMove ; MoveOff s'arrête après son achèvement normal.
    # Ce sont des commandes séquentielles ; un indicateur désactivé ne signifie pas un arrêt d'urgence pour toutes les procédures.

    UO.MoveOn()
    UO.PMove(UO.GetX() + 1, UO.GetY())
    UO.MoveOff()
END SUB
```

**Explication des paramètres et du déroulement:**

- MoveOn comprend les étapes clés avant PMove ; MoveOff s'arrête après son achèvement normal.
- Ce sont des commandes séquentielles ; un indicateur désactivé ne signifie pas un arrêt d'urgence pour toutes les procédures.

### Désactivez les étapes et supprimez l'itinéraire automatique séparément

```vb
# Désactivez les étapes et supprimez l'itinéraire automatique séparément
#
# Permet les étapes clés compatibles PMove.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # Les deux équipes contrôlent des mécanismes de mouvement différents.
    # Move() lit l'itinéraire automatique ; ne considérez pas cela comme un test de MoveEnabled.

    UO.MoveOff()
    UO.MoverStop()
    UO.Print(STR(UO.Move()))
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux équipes contrôlent des mécanismes de mouvement différents.
- Move() lit l'itinéraire automatique ; ne considérez pas cela comme un test de MoveEnabled.

---

[ru](API-UO-MoveOn) · [en](API-UO-MoveOn-en) · [uk](API-UO-MoveOn-uk) · [de](API-UO-MoveOn-de) · [fr](API-UO-MoveOn-fr) · [it](API-UO-MoveOn-it) · [es](API-UO-MoveOn-es) · [zh-tw](API-UO-MoveOn-zh-tw) · [ja](API-UO-MoveOn-ja) · [ko](API-UO-MoveOn-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
