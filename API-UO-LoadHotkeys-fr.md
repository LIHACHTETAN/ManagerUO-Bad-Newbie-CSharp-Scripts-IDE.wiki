# UO.LoadHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Charge les macros et les raccourcis clavier enregistrés.

## Syntaxe exacte

```text
UO.LoadHotkeys() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- LoadHotkeys appelle _world.Macros.Load via Invoke. La table de macros actuelle est remplacée par les données de profil local.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Charge les macros et les raccourcis clavier enregistrés.

LoadHotkeys appelle _world.Macros.Load via Invoke. La table de macros actuelle est remplacée par les données de profil local.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. LoadHotkeys

LoadHotkeys appelle _world.Macros.Load via Invoke. La table de macros actuelle est remplacée par les données de profil local.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `LoadHotkeys`.

Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Charge les macros et les raccourcis clavier enregistrés.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Charge les macros et les raccourcis clavier enregistrés.

    # Charge les macros et les raccourcis clavier enregistrés.
    UO.LoadHotkeys()
End Sub
```

**Explication des paramètres et du déroulement:**

- Charge les macros et les raccourcis clavier enregistrés.

### Option explicite

```vb
# Option explicite
#
# Charge les macros et les raccourcis clavier enregistrés.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # LoadHotkeys appelle _world.Macros.Load via Invoke. La table de macros actuelle est remplacée
    # données de profil local.

    # LoadHotkeys appelle _world.Macros.Load via Invoke. La table de macros actuelle est remplacée par les données de profil local.
    UO.Print(UO.ProfileName())
    UO.LoadHotkeys()
End Sub
```

**Explication des paramètres et du déroulement:**

- LoadHotkeys appelle _world.Macros.Load via Invoke. La table de macros actuelle est remplacée par les données de profil local.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Charge les macros et les raccourcis clavier enregistrés.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie ou affiche uniquement les données locales spécifiées. Confirmation du serveur à partir de ceci
    # il n'y a pas d'équipe.

    # Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
    UO.LoadHotkeys()
    UO.Print("Macros loaded")
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

---

[ru](API-UO-LoadHotkeys) · [en](API-UO-LoadHotkeys-en) · [uk](API-UO-LoadHotkeys-uk) · [de](API-UO-LoadHotkeys-de) · [fr](API-UO-LoadHotkeys-fr) · [it](API-UO-LoadHotkeys-it) · [es](API-UO-LoadHotkeys-es) · [zh-tw](API-UO-LoadHotkeys-zh-tw) · [ja](API-UO-LoadHotkeys-ja) · [ko](API-UO-LoadHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
