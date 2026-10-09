# UO.ContainerOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Réinitialise le conteneur de réception désigné runtime.

## Syntaxe exacte

```text
UO.ContainerOff() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Appelle UnsetReceivingContainer et écrit State.ReceivingContainer=0. Les opérations Grab suivantes sans affectation explicite utilisent le sac à dos s'il en existe un. Les objets ne bougent pas et la fenêtre du conteneur ne se ferme pas.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. UnsetReceivingContainer

Réinitialise le conteneur de réception désigné runtime. A ce stade, les `UnsetReceivingContainer` sont appelés. Appelle UnsetReceivingContainer et écrit State.ReceivingContainer=0. Les opérations Grab suivantes sans affectation explicite utilisent le sac à dos s'il en est un disponible. Les objets ne bougent pas et la fenêtre du conteneur ne se ferme pas.

```csharp
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

La méthode `UnsetReceivingContainer` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. L'état de `ReceivingContainer` est lu ou modifié.

```csharp
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UnsetReceivingContainer`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Réinitialiser l'affectation

```vb
# Réinitialiser l'affectation
#
# Réinitialise le conteneur de réception désigné runtime.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # L'état ReceivingContainer devient 0.

    # L'état ReceivingContainer devient 0.
    UO.ContainerOff()
END SUB
```

**Explication des paramètres et du déroulement:**

- L'état ReceivingContainer devient 0.

### Réinitialisation après affectation

```vb
# Réinitialisation après affectation
#
# Réinitialise le conteneur de réception désigné runtime.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # L'affectation est effacée ; l'action ne déplace pas le contenu.

    # L'affectation est effacée ; l'action ne déplace pas le contenu.
    UO.SetReceivingContainer('backpack')
    UO.ContainerOff()
END SUB
```

**Explication des paramètres et du déroulement:**

- L'affectation est effacée ; l'action ne déplace pas le contenu.

### Réinitialiser

```vb
# Réinitialiser
#
# Réinitialise le conteneur de réception désigné runtime.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # L'état nul permet une réinitialisation répétée.

    # L'état nul permet une réinitialisation répétée.
    UO.ContainerOff()
    UO.ContainerOff()
END SUB
```

**Explication des paramètres et du déroulement:**

- L'état nul permet une réinitialisation répétée.

---

[ru](API-UO-ContainerOff) · [en](API-UO-ContainerOff-en) · [uk](API-UO-ContainerOff-uk) · [de](API-UO-ContainerOff-de) · [fr](API-UO-ContainerOff-fr) · [it](API-UO-ContainerOff-it) · [es](API-UO-ContainerOff-es) · [zh-tw](API-UO-ContainerOff-zh-tw) · [ja](API-UO-ContainerOff-ja) · [ko](API-UO-ContainerOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
