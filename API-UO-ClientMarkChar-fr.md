# UO.ClientMarkChar

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Met à jour les étiquettes client LastTarget et/ou LastAttack.

## Syntaxe exacte

```text
UO.ClientMarkChar(actionIndex:Any, id:Any) -> Unit
```

## Paramètres

- `actionIndex` — Integer : 1 - LastTarget ; 2 - LastAttack ; 3 - les deux. D'autres valeurs impriment une erreur.
- `id` — Objet Serial ou nom pris en charge self/backpack/lasttarget/objet enregistré ; les chaînes numériques et les chaînes 0x sont autorisées par runtime.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- ClientMarkChar modifie les cibles enregistrées sans envoyer d'attaque ni répondre au serveur target. Les commandes suivantes peuvent utiliser la nouvelle étiquette.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ClientMarkChar

Met à jour les étiquettes client LastTarget et/ou LastAttack. A ce stade, les `ClientMarkChar` sont appelés. ClientMarkChar modifie les cibles enregistrées sans envoyer d'attaque ni répondre au serveur target. Les commandes suivantes peuvent utiliser la nouvelle étiquette.

```csharp
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)
            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ClientMarkChar`.

#### 2. ClientMarkChar

La méthode `ClientMarkChar` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>
        {
            if (actionIndex is 1 or 3)
            {
                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);
            }
            if (actionIndex is 2 or 3)
            {
                _world.TargetManager.LastAttack = (uint)id;
            }
            if (actionIndex < 1 || actionIndex > 3)
            {
                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");
            }
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ClientMarkChar`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Mettre à jour LastTarget

```vb
# Mettre à jour LastTarget
#
# Met à jour les étiquettes client LastTarget et/ou LastAttack.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La cible enregistrée devient votre propre personnage.

    # La cible enregistrée devient votre propre personnage.
    UO.ClientMarkChar(1,'self')
END SUB
```

**Explication des paramètres et du déroulement:**

- La cible enregistrée devient votre propre personnage.

### Mettre à jour les deux étiquettes

```vb
# Mettre à jour les deux étiquettes
#
# Met à jour les étiquettes client LastTarget et/ou LastAttack.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Cette dernière cible est utilisée pour les deux balises client.

    # Cette dernière cible est utilisée pour les deux balises client.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClientMarkChar(3,target)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Cette dernière cible est utilisée pour les deux balises client.

### Mauvaise action

```vb
# Mauvaise action
#
# Met à jour les étiquettes client LastTarget et/ou LastAttack.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Zéro ne fait pas partie de l'ensemble d'actions et génère un message d'erreur.

    # Zéro ne fait pas partie de l'ensemble d'actions et génère un message d'erreur.
    UO.ClientMarkChar(0,'self')
END SUB
```

**Explication des paramètres et du déroulement:**

- Zéro ne fait pas partie de l'ensemble d'actions et génère un message d'erreur.

---

[ru](API-UO-ClientMarkChar) · [en](API-UO-ClientMarkChar-en) · [uk](API-UO-ClientMarkChar-uk) · [de](API-UO-ClientMarkChar-de) · [fr](API-UO-ClientMarkChar-fr) · [it](API-UO-ClientMarkChar-it) · [es](API-UO-ClientMarkChar-es) · [zh-tw](API-UO-ClientMarkChar-zh-tw) · [ja](API-UO-ClientMarkChar-ja) · [ko](API-UO-ClientMarkChar-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
