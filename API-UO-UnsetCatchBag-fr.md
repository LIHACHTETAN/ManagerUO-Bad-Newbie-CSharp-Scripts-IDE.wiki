# UO.UnsetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Efface le conteneur de réception pour Grab.

## Syntaxe exacte

```text
UO.UnsetCatchBag() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias appelle UnsetReceivingContainer ; bridge attribue ReceivingContainer=0. Le Grab suivant utilise un sac à dos. Il ne s’agit pas d’un retrait de sac.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Efface le conteneur de réception pour Grab.

ExecuteLegacyManualAlias appelle UnsetReceivingContainer ; bridge attribue ReceivingContainer=0. Le Grab suivant utilise un sac à dos. Il ne s’agit pas d’un retrait de sac.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. UnsetReceivingContainer

ExecuteLegacyManualAlias appelle UnsetReceivingContainer ; bridge attribue ReceivingContainer=0. Le Grab suivant utilise un sac à dos. Il ne s’agit pas d’un retrait de sac.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UnsetReceivingContainer`.

Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Efface le conteneur de réception pour Grab.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Efface le conteneur de réception pour Grab.

    # Efface le conteneur de réception pour Grab.
    UO.UnsetCatchBag()
End Sub
```

**Explication des paramètres et du déroulement:**

- Efface le conteneur de réception pour Grab.

### Option explicite

```vb
# Option explicite
#
# Efface le conteneur de réception pour Grab.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias appelle UnsetReceivingContainer ; bridge attribue
    # ReceivingContainer=0. Le Grab suivant utilise un sac à dos. Il ne s’agit pas d’un retrait de sac.

    # ExecuteLegacyManualAlias appelle UnsetReceivingContainer ; bridge attribue ReceivingContainer=0. Le Grab suivant utilise un sac à dos. Il ne s’agit pas d’un retrait de sac.
    UO.SetCatchBag("backpack")
    UO.UnsetCatchBag()
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias appelle UnsetReceivingContainer ; bridge attribue ReceivingContainer=0. Le Grab suivant utilise un sac à dos. Il ne s’agit pas d’un retrait de sac.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Efface le conteneur de réception pour Grab.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie ou affiche uniquement les données locales spécifiées. Confirmation du serveur à partir de ceci
    # il n'y a pas d'équipe.

    # Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
    UO.UnsetCatchBag()
    UO.Print(UO.Backpack())
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

---

[ru](API-UO-UnsetCatchBag) · [en](API-UO-UnsetCatchBag-en) · [uk](API-UO-UnsetCatchBag-uk) · [de](API-UO-UnsetCatchBag-de) · [fr](API-UO-UnsetCatchBag-fr) · [it](API-UO-UnsetCatchBag-it) · [es](API-UO-UnsetCatchBag-es) · [zh-tw](API-UO-UnsetCatchBag-zh-tw) · [ja](API-UO-UnsetCatchBag-ja) · [ko](API-UO-UnsetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
