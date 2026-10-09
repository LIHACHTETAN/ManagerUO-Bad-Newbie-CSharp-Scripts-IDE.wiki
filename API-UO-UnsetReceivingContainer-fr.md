# UO.UnsetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Efface le conteneur de réception enregistré.

## Syntaxe exacte

```text
UO.UnsetReceivingContainer() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- UnsetReceivingContainer attribue ReceivingContainer=0. Le Grab suivant utilise un sac à dos sans but explicite. Les articles ne sont pas transférés.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. UnsetReceivingContainer

Efface le conteneur de réception enregistré.

UnsetReceivingContainer attribue ReceivingContainer=0. Le Grab suivant utilise un sac à dos sans but explicite. Les articles ne sont pas transférés.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

UnsetReceivingContainer attribue ReceivingContainer=0. Le Grab suivant utilise un sac à dos sans but explicite. Les articles ne sont pas transférés.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UnsetReceivingContainer`.

Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Efface le conteneur de réception enregistré.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Efface le conteneur de réception enregistré.

    # Efface le conteneur de réception enregistré.
    UO.UnsetReceivingContainer()
End Sub
```

**Explication des paramètres et du déroulement:**

- Efface le conteneur de réception enregistré.

### Option explicite

```vb
# Option explicite
#
# Efface le conteneur de réception enregistré.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # UnsetReceivingContainer attribue ReceivingContainer=0. Grab ultérieur sans explicite
    # la destination utilise un sac à dos. Les articles ne sont pas transférés.

    # UnsetReceivingContainer attribue ReceivingContainer=0. Le Grab suivant utilise un sac à dos sans but explicite. Les articles ne sont pas transférés.
    UO.SetReceivingContainer("backpack")
    UO.UnsetReceivingContainer()
End Sub
```

**Explication des paramètres et du déroulement:**

- UnsetReceivingContainer attribue ReceivingContainer=0. Le Grab suivant utilise un sac à dos sans but explicite. Les articles ne sont pas transférés.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Efface le conteneur de réception enregistré.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie ou affiche uniquement les données locales spécifiées. Confirmation du serveur à partir de ceci
    # il n'y a pas d'équipe.

    # Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
    UO.UnsetReceivingContainer()
    UO.Print(UO.Backpack())
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

---

[ru](API-UO-UnsetReceivingContainer) · [en](API-UO-UnsetReceivingContainer-en) · [uk](API-UO-UnsetReceivingContainer-uk) · [de](API-UO-UnsetReceivingContainer-de) · [fr](API-UO-UnsetReceivingContainer-fr) · [it](API-UO-UnsetReceivingContainer-it) · [es](API-UO-UnsetReceivingContainer-es) · [zh-tw](API-UO-UnsetReceivingContainer-zh-tw) · [ja](API-UO-UnsetReceivingContainer-ja) · [ko](API-UO-UnsetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
