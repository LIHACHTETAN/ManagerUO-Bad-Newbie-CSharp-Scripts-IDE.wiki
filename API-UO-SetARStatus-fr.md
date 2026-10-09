# UO.SetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Active ou désactive la reconnexion automatique.

## Syntaxe exacte

```text
UO.SetARStatus(Value:Any) -> Unit
```

## Paramètres

- `Value` — 0 s'éteint ; tout entier non nul inclut.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.SetAutoReconnect modifie le paramètre de reconnexion automatique. La valeur est interprétée comme enabled != 0 ; Il n’y a pas de connexion/déconnexion immédiate au serveur.
- Modifie le paramètre client. La valeur n'est pas le résultat d'un test de connexion et ne confirme pas le traitement par le serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Active ou désactive la reconnexion automatique.

Bridge.SetAutoReconnect modifie le paramètre de reconnexion automatique. La valeur est interprétée comme enabled != 0 ; Il n’y a pas de connexion/déconnexion immédiate au serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. SetAutoReconnect

Bridge.SetAutoReconnect modifie le paramètre de reconnexion automatique. La valeur est interprétée comme enabled != 0 ; Il n’y a pas de connexion/déconnexion immédiate au serveur.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetAutoReconnect`.

Modifie le paramètre client. La valeur n'est pas le résultat d'un test de connexion et ne confirme pas le traitement par le serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Active ou désactive la reconnexion automatique.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Active ou désactive la reconnexion automatique.

    # Active ou désactive la reconnexion automatique.
    UO.SetARStatus(1)
End Sub
```

**Explication des paramètres et du déroulement:**

- Active ou désactive la reconnexion automatique.

### Option explicite

```vb
# Option explicite
#
# Active ou désactive la reconnexion automatique.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge.SetAutoReconnect modifie le paramètre de reconnexion automatique. Le sens est interprété
    # comme enabled != 0 ; Il n’y a pas de connexion/déconnexion immédiate au serveur.

    # Bridge.SetAutoReconnect modifie le paramètre de reconnexion automatique. La valeur est interprétée comme enabled != 0 ; Il n’y a pas de connexion/déconnexion immédiate au serveur.
    UO.SetARStatus(0)
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge.SetAutoReconnect modifie le paramètre de reconnexion automatique. La valeur est interprétée comme enabled != 0 ; Il n’y a pas de connexion/déconnexion immédiate au serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Active ou désactive la reconnexion automatique.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie le paramètre client. La valeur n'est pas le résultat d'un test de connexion et n'est pas
    # confirme le traitement par le serveur.

    # Modifie le paramètre client. La valeur n'est pas le résultat d'un test de connexion et ne confirme pas le traitement par le serveur.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode est passé comme argument distinct
    UO.SetARStatus(mode)
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie le paramètre client. La valeur n'est pas le résultat d'un test de connexion et ne confirme pas le traitement par le serveur.

---

[ru](API-UO-SetARStatus) · [en](API-UO-SetARStatus-en) · [uk](API-UO-SetARStatus-uk) · [de](API-UO-SetARStatus-de) · [fr](API-UO-SetARStatus-fr) · [it](API-UO-SetARStatus-it) · [es](API-UO-SetARStatus-es) · [zh-tw](API-UO-SetARStatus-zh-tw) · [ja](API-UO-SetARStatus-ja) · [ko](API-UO-SetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
