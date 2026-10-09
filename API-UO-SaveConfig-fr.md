# UO.SaveConfig

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Enregistre le profil actuel ClassicUO.

## Syntaxe exacte

```text
UO.SaveConfig() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- SaveConfig appelle ProfileManager.SaveCurrentProfile via Invoke. La commande écrit les paramètres du profil local ; le chemin provient de ProfileManager.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. SaveConfig

Enregistre le profil actuel ClassicUO.

SaveConfig appelle ProfileManager.SaveCurrentProfile via Invoke. La commande écrit les paramètres du profil local ; le chemin provient de ProfileManager.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SaveConfig`.

#### 2. SaveConfig

SaveConfig appelle ProfileManager.SaveCurrentProfile via Invoke. La commande écrit les paramètres du profil local ; le chemin provient de ProfileManager.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SaveConfig`.

Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Enregistre le profil actuel ClassicUO.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Enregistre le profil actuel ClassicUO.

    # Enregistre le profil actuel ClassicUO.
    UO.SaveConfig()
End Sub
```

**Explication des paramètres et du déroulement:**

- Enregistre le profil actuel ClassicUO.

### Option explicite

```vb
# Option explicite
#
# Enregistre le profil actuel ClassicUO.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # SaveConfig appelle ProfileManager.SaveCurrentProfile via Invoke. La commande écrit
    # paramètres de profil local ; le chemin provient de ProfileManager.

    # SaveConfig appelle ProfileManager.SaveCurrentProfile via Invoke. La commande écrit les paramètres du profil local ; le chemin provient de ProfileManager.
    UO.Print(UO.ProfileName())
    UO.SaveConfig()
End Sub
```

**Explication des paramètres et du déroulement:**

- SaveConfig appelle ProfileManager.SaveCurrentProfile via Invoke. La commande écrit les paramètres du profil local ; le chemin provient de ProfileManager.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Enregistre le profil actuel ClassicUO.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie ou affiche uniquement les données locales spécifiées. Confirmation du serveur à partir de ceci
    # il n'y a pas d'équipe.

    # Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
    UO.SaveConfig()
    UO.Print(UO.ShardPath())
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

---

[ru](API-UO-SaveConfig) · [en](API-UO-SaveConfig-en) · [uk](API-UO-SaveConfig-uk) · [de](API-UO-SaveConfig-de) · [fr](API-UO-SaveConfig-fr) · [it](API-UO-SaveConfig-it) · [es](API-UO-SaveConfig-es) · [zh-tw](API-UO-SaveConfig-zh-tw) · [ja](API-UO-SaveConfig-ja) · [ko](API-UO-SaveConfig-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
