# UO.GetFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le masque de bits Entity.Flags à partir d'un objet local connu.

## Syntaxe exacte

```text
UO.GetFlags(id:Any) -> Integer
```

## Paramètres

- `id` — Objet Serial ou nom pris en charge self/backpack/lasttarget/objet enregistré ; les chaînes numériques et les chaînes 0x sont autorisées par runtime.

## Retour

Integer-Entity.Flags d'origine. Entity inconnu/manquant renvoie 0 ; c'est un masque, pas un résultat logique.

## Comportement

- GetObject résout le lien, puis bridge.World.Get lit Entity.Flags sur le flux de jeu. Une valeur nulle peut signifier un objet sans indicateur ou sans modèle ; Exists sépare ces cas. La commande ne demande pas de mise à jour de statut.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetFlags

Lit le masque de bits Entity.Flags à partir d'un objet local connu. A ce stade, les `GetFlags` sont appelés. GetObject résout le lien, puis bridge.World.Get lit Entity.Flags sur le flux de jeu. Une valeur nulle peut signifier un objet sans indicateur ou sans modèle ; Exists sépare ces cas. La commande ne demande pas de mise à jour de statut.

```csharp
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetFlags`.

#### 2. GetFlags

La méthode `GetFlags` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetFlags`.

Résultat de la commande externe : Integer - Entity.Flags d'origine. Entity inconnu/manquant renvoie 0 ; c'est un masque, pas un résultat logique.


## Exemples

### Marquez-vous

```vb
# Marquez-vous
#
# Lit le masque de bits Entity.Flags à partir d'un objet local connu.
#
# Integer-Entity.Flags d'origine. Entity inconnu/manquant renvoie 0 ; c'est un masque, pas un
# résultat logique.

SUB Main()
    # Le masque du personnage actuel s'affiche.

    # Le masque du personnage actuel s'affiche.
    VAR flags = UO.GetFlags('self')
    UO.Print(STR(flags))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le masque du personnage actuel s'affiche.

### Indicateurs cibles connus

```vb
# Indicateurs cibles connus
#
# Lit le masque de bits Entity.Flags à partir d'un objet local connu.
#
# Integer-Entity.Flags d'origine. Entity inconnu/manquant renvoie 0 ; c'est un masque, pas un
# résultat logique.

SUB Main()
    # Le contrôle Exists distingue le modèle manquant.

    # Le contrôle Exists distingue le modèle manquant.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        VAR flags = UO.GetFlags(id)
        UO.Print(STR(flags))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le contrôle Exists distingue le modèle manquant.

### serial manquant

```vb
# serial manquant
#
# Lit le masque de bits Entity.Flags à partir d'un objet local connu.
#
# Integer-Entity.Flags d'origine. Entity inconnu/manquant renvoie 0 ; c'est un masque, pas un
# résultat logique.

SUB Main()
    # Un serial nul ne correspond généralement pas à Entity et renvoie 0.

    # Un serial nul ne correspond généralement pas à Entity et renvoie 0.
    VAR flags = UO.GetFlags(0)
    UO.Print(STR(flags))
END SUB
```

**Explication des paramètres et du déroulement:**

- Un serial nul ne correspond généralement pas à Entity et renvoie 0.

---

[ru](API-UO-GetFlags) · [en](API-UO-GetFlags-en) · [uk](API-UO-GetFlags-uk) · [de](API-UO-GetFlags-de) · [fr](API-UO-GetFlags-fr) · [it](API-UO-GetFlags-it) · [es](API-UO-GetFlags-es) · [zh-tw](API-UO-GetFlags-zh-tw) · [ja](API-UO-GetFlags-ja) · [ko](API-UO-GetFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
