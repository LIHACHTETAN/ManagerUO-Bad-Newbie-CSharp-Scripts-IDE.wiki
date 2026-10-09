# UO.SetDressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Définit une pause entre les demandes de changement de vêtements.

## Syntaxe exacte

```text
UO.SetDressSpeed(delayms:Integer) -> Unit
```

## Paramètres

- `delayms` — Integer, millisecondes. La valeur est limitée à 10..10000 inclus.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- SetDressSpeed enregistre state.DressSpeed = max(10, min(10000, delayms)). Les opérations sur les ensembles sauvegardés en profitent ; la vitesse des actions autorisées par le serveur ne change pas.
- Une valeur inférieure à 10 devient 10, une valeur supérieure à 10000 devient 10000. L’équipe ne met ni n’enlève d’objets.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. SetDressSpeed

Définit une pause entre les demandes de changement de vêtements.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SetDressSpeed`.

Une valeur inférieure à 10 devient 10, une valeur supérieure à 10000 devient 10000. L’équipe ne met ni n’enlève d’objets.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Définit une pause entre les demandes de changement de vêtements.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Définit une pause entre les demandes de changement de vêtements.

    # Définit une pause entre les demandes de changement de vêtements.
    UO.SetDressSpeed(250)
End Sub
```

**Explication des paramètres et du déroulement:**

- Définit une pause entre les demandes de changement de vêtements.

### Option explicite

```vb
# Option explicite
#
# Définit une pause entre les demandes de changement de vêtements.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # SetDressSpeed enregistre state.DressSpeed = max(10, min(10000, delayms)). Ils en profitent
    # opérations sur les ensembles sauvegardés ; la vitesse des actions autorisées par le serveur ne change pas.

    # SetDressSpeed enregistre state.DressSpeed = max(10, min(10000, delayms)). Les opérations sur les ensembles sauvegardés en profitent ; la vitesse des actions autorisées par le serveur ne change pas.
    UO.SetDressSpeed(0)
    UO.Print(UO.DressSpeed())
End Sub
```

**Explication des paramètres et du déroulement:**

- SetDressSpeed enregistre state.DressSpeed = max(10, min(10000, delayms)). Les opérations sur les ensembles sauvegardés en profitent ; la vitesse des actions autorisées par le serveur ne change pas.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Définit une pause entre les demandes de changement de vêtements.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Une valeur inférieure à 10 devient 10, une valeur supérieure à 10000 devient 10000. L'équipe ne s'enfile ni ne s'enlève
    # articles.

    # Une valeur inférieure à 10 devient 10, une valeur supérieure à 10000 devient 10000. L’équipe ne met ni n’enlève d’objets.
    UO.SetDressSpeed(20000)
    UO.Print(UO.DressSpeed())
End Sub
```

**Explication des paramètres et du déroulement:**

- Une valeur inférieure à 10 devient 10, une valeur supérieure à 10000 devient 10000. L’équipe ne met ni n’enlève d’objets.

---

[ru](API-UO-SetDressSpeed) · [en](API-UO-SetDressSpeed-en) · [uk](API-UO-SetDressSpeed-uk) · [de](API-UO-SetDressSpeed-de) · [fr](API-UO-SetDressSpeed-fr) · [it](API-UO-SetDressSpeed-it) · [es](API-UO-SetDressSpeed-es) · [zh-tw](API-UO-SetDressSpeed-zh-tw) · [ja](API-UO-SetDressSpeed-ja) · [ko](API-UO-SetDressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
