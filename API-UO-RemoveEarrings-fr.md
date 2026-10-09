# UO.RemoveEarrings

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande la suppression d’un élément de la couche Ear.

## Syntaxe exacte

```text
UO.RemoveEarrings() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias appelle Unequip("Ear"). ConvertLayer sélectionne la couche numérique, bridge.Unequip demande le transfert vers le sac à dos.
- Le résultat du Unequip interne (1/0) de la commande legacy est ignoré ; appeler sur une ligne séparée. S'il n'y a pas d'article/sac à dos, la demande ne pourra pas être exécutée. La vérification ObjAtLayer après l'appel lit uniquement l'état local.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Demande la suppression d’un élément de la couche Ear.

ExecuteLegacyManualAlias appelle Unequip("Ear"). ConvertLayer sélectionne la couche numérique, bridge.Unequip demande le transfert vers le sac à dos.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias appelle Unequip("Ear"). ConvertLayer sélectionne la couche numérique, bridge.Unequip demande le transfert vers le sac à dos.

Le résultat du Unequip interne (1/0) de la commande legacy est ignoré ; appeler sur une ligne séparée. S'il n'y a pas d'article/sac à dos, la demande ne pourra pas être exécutée. La vérification ObjAtLayer après l'appel lit uniquement l'état local.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Unequip`.

#### 3. Unequip

Le résultat du Unequip interne (1/0) de la commande legacy est ignoré ; appeler sur une ligne séparée. S'il n'y a pas d'article/sac à dos, la demande ne pourra pas être exécutée. La vérification ObjAtLayer après l'appel lit uniquement l'état local.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Unequip`.

Le résultat du Unequip interne (1/0) de la commande legacy est ignoré ; appeler sur une ligne séparée. S'il n'y a pas d'article/sac à dos, la demande ne pourra pas être exécutée. La vérification ObjAtLayer après l'appel lit uniquement l'état local.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande la suppression d’un élément de la couche Ear.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande la suppression d’un élément de la couche Ear.

    # Demande la suppression d’un élément de la couche Ear.
    UO.RemoveEarrings()
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande la suppression d’un élément de la couche Ear.

### Option explicite

```vb
# Option explicite
#
# Demande la suppression d’un élément de la couche Ear.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias appelle Unequip("Ear"). ConvertLayer sélectionne la couche numérique,
    # bridge.Unequip demande le transfert vers un sac à dos.

    # ExecuteLegacyManualAlias appelle Unequip("Ear"). ConvertLayer sélectionne la couche numérique, bridge.Unequip demande le transfert vers le sac à dos.
    UO.Print(UO.ObjAtLayer("Ear"))
    UO.RemoveEarrings()
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias appelle Unequip("Ear"). ConvertLayer sélectionne la couche numérique, bridge.Unequip demande le transfert vers le sac à dos.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande la suppression d’un élément de la couche Ear.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Le résultat du Unequip interne (1/0) de la commande legacy est ignoré ; appeler séparément
    # ligne. S'il n'y a pas d'article/sac à dos, la demande ne pourra pas être exécutée. Vérification de ObjAtLayer après
    # L'appel lit uniquement l'état local.

    # Le résultat du Unequip interne (1/0) de la commande legacy est ignoré ; appeler sur une ligne séparée. S'il n'y a pas d'article/sac à dos, la demande ne pourra pas être exécutée. La vérification ObjAtLayer après l'appel lit uniquement l'état local.
    UO.RemoveEarrings()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Ear"))
End Sub
```

**Explication des paramètres et du déroulement:**

- Le résultat du Unequip interne (1/0) de la commande legacy est ignoré ; appeler sur une ligne séparée. S'il n'y a pas d'article/sac à dos, la demande ne pourra pas être exécutée. La vérification ObjAtLayer après l'appel lit uniquement l'état local.

---

[ru](API-UO-RemoveEarrings) · [en](API-UO-RemoveEarrings-en) · [uk](API-UO-RemoveEarrings-uk) · [de](API-UO-RemoveEarrings-de) · [fr](API-UO-RemoveEarrings-fr) · [it](API-UO-RemoveEarrings-it) · [es](API-UO-RemoveEarrings-es) · [zh-tw](API-UO-RemoveEarrings-zh-tw) · [ja](API-UO-RemoveEarrings-ja) · [ko](API-UO-RemoveEarrings-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
