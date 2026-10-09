# UO.RemoveHat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande la suppression d’un élément de la couche Hat.

## Syntaxe exacte

```text
UO.RemoveHat() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias appelle Unequip("Hat"). ConvertLayer sélectionne la couche numérique, bridge.Unequip demande le transfert vers le sac à dos.
- Le résultat du Unequip interne (1/0) de la commande legacy est ignoré ; appeler sur une ligne séparée. S'il n'y a pas d'article/sac à dos, la demande ne pourra pas être exécutée. La vérification ObjAtLayer après l'appel lit uniquement l'état local.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Demande la suppression d’un élément de la couche Hat.

ExecuteLegacyManualAlias appelle Unequip("Hat"). ConvertLayer sélectionne la couche numérique, bridge.Unequip demande le transfert vers le sac à dos.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias appelle Unequip("Hat"). ConvertLayer sélectionne la couche numérique, bridge.Unequip demande le transfert vers le sac à dos.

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
# Demande la suppression d’un élément de la couche Hat.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande la suppression d’un élément de la couche Hat.

    # Demande la suppression d’un élément de la couche Hat.
    UO.RemoveHat()
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande la suppression d’un élément de la couche Hat.

### Option explicite

```vb
# Option explicite
#
# Demande la suppression d’un élément de la couche Hat.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias appelle Unequip("Hat"). ConvertLayer sélectionne la couche numérique,
    # bridge.Unequip demande le transfert vers un sac à dos.

    # ExecuteLegacyManualAlias appelle Unequip("Hat"). ConvertLayer sélectionne la couche numérique, bridge.Unequip demande le transfert vers le sac à dos.
    UO.Print(UO.ObjAtLayer("Hat"))
    UO.RemoveHat()
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias appelle Unequip("Hat"). ConvertLayer sélectionne la couche numérique, bridge.Unequip demande le transfert vers le sac à dos.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande la suppression d’un élément de la couche Hat.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Le résultat du Unequip interne (1/0) de la commande legacy est ignoré ; appeler séparément
    # ligne. S'il n'y a pas d'article/sac à dos, la demande ne pourra pas être exécutée. Vérification de ObjAtLayer après
    # L'appel lit uniquement l'état local.

    # Le résultat du Unequip interne (1/0) de la commande legacy est ignoré ; appeler sur une ligne séparée. S'il n'y a pas d'article/sac à dos, la demande ne pourra pas être exécutée. La vérification ObjAtLayer après l'appel lit uniquement l'état local.
    UO.RemoveHat()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Hat"))
End Sub
```

**Explication des paramètres et du déroulement:**

- Le résultat du Unequip interne (1/0) de la commande legacy est ignoré ; appeler sur une ligne séparée. S'il n'y a pas d'article/sac à dos, la demande ne pourra pas être exécutée. La vérification ObjAtLayer après l'appel lit uniquement l'état local.

---

[ru](API-UO-RemoveHat) · [en](API-UO-RemoveHat-en) · [uk](API-UO-RemoveHat-uk) · [de](API-UO-RemoveHat-de) · [fr](API-UO-RemoveHat-fr) · [it](API-UO-RemoveHat-it) · [es](API-UO-RemoveHat-es) · [zh-tw](API-UO-RemoveHat-zh-tw) · [ja](API-UO-RemoveHat-ja) · [ko](API-UO-RemoveHat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
