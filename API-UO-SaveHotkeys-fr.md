# UO.SaveHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Enregistre les macros et les raccourcis clavier.

## Syntaxe exacte

```text
UO.SaveHotkeys() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- SaveHotkeys appelle _world.Macros.Save via Invoke. La table de macros locales du profil actuel est enregistrée.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Enregistre les macros et les raccourcis clavier.

SaveHotkeys appelle _world.Macros.Save via Invoke. La table de macros locales du profil actuel est enregistrée.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. SaveHotkeys

SaveHotkeys appelle _world.Macros.Save via Invoke. La table de macros locales du profil actuel est enregistrée.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SaveHotkeys`.

Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Enregistre les macros et les raccourcis clavier.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Enregistre les macros et les raccourcis clavier.

    # Enregistre les macros et les raccourcis clavier.
    UO.SaveHotkeys()
End Sub
```

**Explication des paramètres et du déroulement:**

- Enregistre les macros et les raccourcis clavier.

### Option explicite

```vb
# Option explicite
#
# Enregistre les macros et les raccourcis clavier.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # SaveHotkeys appelle _world.Macros.Save via Invoke. Le tableau des macros locales est enregistré
    # profil actuel.

    # SaveHotkeys appelle _world.Macros.Save via Invoke. La table de macros locales du profil actuel est enregistrée.
    UO.Print(UO.ProfileName())
    UO.SaveHotkeys()
End Sub
```

**Explication des paramètres et du déroulement:**

- SaveHotkeys appelle _world.Macros.Save via Invoke. La table de macros locales du profil actuel est enregistrée.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Enregistre les macros et les raccourcis clavier.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie ou affiche uniquement les données locales spécifiées. Confirmation du serveur à partir de ceci
    # il n'y a pas d'équipe.

    # Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
    UO.SaveHotkeys()
    UO.LoadHotkeys()
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

---

[ru](API-UO-SaveHotkeys) · [en](API-UO-SaveHotkeys-en) · [uk](API-UO-SaveHotkeys-uk) · [de](API-UO-SaveHotkeys-de) · [fr](API-UO-SaveHotkeys-fr) · [it](API-UO-SaveHotkeys-it) · [es](API-UO-SaveHotkeys-es) · [zh-tw](API-UO-SaveHotkeys-zh-tw) · [ja](API-UO-SaveHotkeys-ja) · [ko](API-UO-SaveHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
