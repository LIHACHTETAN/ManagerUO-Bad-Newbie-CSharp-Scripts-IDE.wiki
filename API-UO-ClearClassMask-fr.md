# UO.ClearClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime une règle d'équipement personnalisée ou toutes les règles du script actuel runtime. Utile avant de reconfigurer des ensembles ou de désactiver la priorité temporaire.

## Syntaxe exacte

```text
UO.ClearClassMask() -> Integer
UO.ClearClassMask(name:Any) -> Integer
```

## Paramètres

- `name` — Nom facultatif transmis à SetClassMask. Le cas n'est pas important. Sans arguments, toutes les règles de ce runtime sont supprimées. Il ne s'agit pas d'une chaîne prioritaire : "mage|tank" n'est pas autorisé ici ; supprimez-en un à la fois ou appelez sans arguments.

## Retour

Integer — nombre de règles supprimées. Avec le nom 1 signifie supprimé, 0 - une telle règle n'existait pas. Renvoie 0..N sans arguments, pas un indicateur booléen. Par conséquent, comparez le résultat global avec > 0, et non avec true.

## Comportement

- N'annule pas une attaque déjà envoyée et n'arrête pas le script. Ne change pas l'équipement du personnage.
- Après suppression, le nom reste inconnu du prochain AttackNearest. Supprimez-le également de classMask ou enregistrez-vous à nouveau ; un nom inconnu bloque toute sélection.
- Le runtime des autres personnes et leurs règles ne sont pas affectés. Pour une recherche régulière sans classes, utilisez classMask=-1 plutôt que l'ensemble de vêtements obligatoire vide.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ClearClassMask

Supprime une entrée ou efface le dictionnaire de ce runtime sous verrouillage.

Renvoie le nombre d'enregistrements supprimés.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ClearClassMask`.

Un instantané des règles d'une sélection déjà en cours reste inchangé ; le prochain appel verra un nouvel ensemble.


## Exemples

### Supprimez la classe temporaire et utilisez la classe restante

```vb
SUB Main()
    UO.SetClassMask("временный", 0x13B2)
    UO.SetClassMask("основной", 0x1415)
    UO.ClearClassMask("временный")
    # La ligne ne contient plus le nom supprimé.
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("main_enemy", enemy)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La suppression ne change pas d’arme et ne met pas fin au combat. Cela ne fait que modifier la classification ultérieure.

### Recréer toutes les règles pour une autre tâche

```vb
SUB Main()
    # Nous supprimons les anciennes règles de ce runtime uniquement, puis en créons de nouvelles.
    UO.SetClassMask("старый_набор", 0x13B2)
    VAR removed = UO.ClearClassMask()
    UO.SetClassMask("новый_набор", 0x0F50)
    VAR enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("new_enemy", enemy)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- removed — nombre de règles supprimées. Un nouvel ensemble est créé dans le même runtime, sans redémarrer le client.

### Réinitialisez les règles et allez à la cible normale la plus proche

```vb
SUB Main()
    # La réinitialisation n’annule pas l’ancienne attaque ; cela influence les choix futurs.
    UO.SetClassMask("по_одежде", 0x13C4)
    UO.ClearClassMask()
    VAR classes = -1 # Désactivez explicitement le filtre vestimentaire.
    VAR enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_without_classes", enemy)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Ne transmettez pas le nom distant : le résultat serait 0. -1 désactive uniquement les vêtements ; d'autres filtres continuent de fonctionner.

---

[ru](API-UO-ClearClassMask) · [en](API-UO-ClearClassMask-en) · [uk](API-UO-ClearClassMask-uk) · [de](API-UO-ClearClassMask-de) · [fr](API-UO-ClearClassMask-fr) · [it](API-UO-ClearClassMask-it) · [es](API-UO-ClearClassMask-es) · [zh-tw](API-UO-ClearClassMask-zh-tw) · [ja](API-UO-ClearClassMask-ja) · [ko](API-UO-ClearClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
