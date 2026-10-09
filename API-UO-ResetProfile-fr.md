# UO.ResetProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Réinitialise le profil actif aux valeurs par défaut.

## Syntaxe exacte

```text
UO.ResetProfile() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ResetProfile appelle ProfileManager.ResetCurrentProfileToDefault ; s'il n'y a pas de profil actif, une erreur s'affiche. Modifie les paramètres locaux, de sorte que les valeurs utilisateur enregistrées peuvent être perdues.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Réinitialise le profil actif aux valeurs par défaut.

ResetProfile appelle ProfileManager.ResetCurrentProfileToDefault ; s'il n'y a pas de profil actif, une erreur s'affiche. Modifie les paramètres locaux, de sorte que les valeurs utilisateur enregistrées peuvent être perdues.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. ResetProfile

ResetProfile appelle ProfileManager.ResetCurrentProfileToDefault ; s'il n'y a pas de profil actif, une erreur s'affiche. Modifie les paramètres locaux, de sorte que les valeurs utilisateur enregistrées peuvent être perdues.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ResetProfile`.

Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Réinitialise le profil actif aux valeurs par défaut.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Réinitialise le profil actif aux valeurs par défaut.

    # Réinitialise le profil actif aux valeurs par défaut.
    UO.ResetProfile()
End Sub
```

**Explication des paramètres et du déroulement:**

- Réinitialise le profil actif aux valeurs par défaut.

### Option explicite

```vb
# Option explicite
#
# Réinitialise le profil actif aux valeurs par défaut.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ResetProfile appelle ProfileManager.ResetCurrentProfileToDefault ; s'il n'y a pas de profil actif,
    # une erreur s'affiche. Modifie les paramètres locaux, donc les valeurs utilisateur enregistrées
    # peut être perdu.

    # ResetProfile appelle ProfileManager.ResetCurrentProfileToDefault ; s'il n'y a pas de profil actif, une erreur s'affiche. Modifie les paramètres locaux, de sorte que les valeurs utilisateur enregistrées peuvent être perdues.
    UO.Print(UO.ProfileName())
    UO.ResetProfile()
End Sub
```

**Explication des paramètres et du déroulement:**

- ResetProfile appelle ProfileManager.ResetCurrentProfileToDefault ; s'il n'y a pas de profil actif, une erreur s'affiche. Modifie les paramètres locaux, de sorte que les valeurs utilisateur enregistrées peuvent être perdues.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Réinitialise le profil actif aux valeurs par défaut.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie ou affiche uniquement les données locales spécifiées. Confirmation du serveur à partir de ceci
    # il n'y a pas d'équipe.

    # Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
    UO.ResetProfile()
    UO.SaveConfig()
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

---

[ru](API-UO-ResetProfile) · [en](API-UO-ResetProfile-en) · [uk](API-UO-ResetProfile-uk) · [de](API-UO-ResetProfile-de) · [fr](API-UO-ResetProfile-fr) · [it](API-UO-ResetProfile-it) · [es](API-UO-ResetProfile-es) · [zh-tw](API-UO-ResetProfile-zh-tw) · [ja](API-UO-ResetProfile-ja) · [ko](API-UO-ResetProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
