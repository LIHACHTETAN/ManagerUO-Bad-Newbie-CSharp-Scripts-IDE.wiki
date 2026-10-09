# UO.SetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Spécifie le conteneur de réception pour le futur Grab.

## Syntaxe exacte

```text
UO.SetReceivingContainer() -> Unit
UO.SetReceivingContainer(id:Integer) -> Unit
UO.SetReceivingContainer(id:String) -> Unit
```

## Paramètres

- `id` — serial/alias en option. "my"/"backpack" - sac à dos actuel. Un ID positif est stocké sans vérification de son existence ; 0/negative/no argument efface le paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- La chaîne GetObject est autorisée, sauf pour les my/backpack spéciaux. Bridge.SetReceivingContainer attribue State.ReceivingContainer. L'élément n'est pas transféré par cet appel.
- Après le nettoyage, Grab utilise un sac à dos sans but explicite. Un ID positif ne confirme pas à lui seul que le conteneur est chargé ou accessible au serveur.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. SetReceivingContainer

Spécifie le conteneur de réception pour le futur Grab.

La chaîne GetObject est autorisée, sauf pour les my/backpack spéciaux. Bridge.SetReceivingContainer attribue State.ReceivingContainer. L'élément n'est pas transféré par cet appel.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SetReceivingContainer`.

#### 2. SetReceivingContainer

La chaîne GetObject est autorisée, sauf pour les my/backpack spéciaux. Bridge.SetReceivingContainer attribue State.ReceivingContainer. L'élément n'est pas transféré par cet appel.

Après le nettoyage, Grab utilise un sac à dos sans but explicite. Un ID positif ne confirme pas à lui seul que le conteneur est chargé ou accessible au serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetReceivingContainer`.

#### 3. UnsetReceivingContainer

Après le nettoyage, Grab utilise un sac à dos sans but explicite. Un ID positif ne confirme pas à lui seul que le conteneur est chargé ou accessible au serveur.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UnsetReceivingContainer`.

Après le nettoyage, Grab utilise un sac à dos sans but explicite. Un ID positif ne confirme pas à lui seul que le conteneur est chargé ou accessible au serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Spécifie le conteneur de réception pour le futur Grab.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Spécifie le conteneur de réception pour le futur Grab.

    # Spécifie le conteneur de réception pour le futur Grab.
    UO.SetReceivingContainer("backpack")
End Sub
```

**Explication des paramètres et du déroulement:**

- Spécifie le conteneur de réception pour le futur Grab.

### Option explicite

```vb
# Option explicite
#
# Spécifie le conteneur de réception pour le futur Grab.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # La chaîne GetObject est autorisée, sauf pour les my/backpack spéciaux. Bridge.SetReceivingContainer
    # attribue State.ReceivingContainer. L'élément n'est pas transféré par cet appel.

    # La chaîne GetObject est autorisée, sauf pour les my/backpack spéciaux. Bridge.SetReceivingContainer attribue State.ReceivingContainer. L'élément n'est pas transféré par cet appel.
    UO.SetReceivingContainer()
End Sub
```

**Explication des paramètres et du déroulement:**

- La chaîne GetObject est autorisée, sauf pour les my/backpack spéciaux. Bridge.SetReceivingContainer attribue State.ReceivingContainer. L'élément n'est pas transféré par cet appel.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Spécifie le conteneur de réception pour le futur Grab.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Après le nettoyage, Grab utilise un sac à dos sans but explicite. Un ID positif en lui-même n'est pas
    # confirme que le conteneur est chargé ou accessible au serveur.

    # Après le nettoyage, Grab utilise un sac à dos sans but explicite. Un ID positif ne confirme pas à lui seul que le conteneur est chargé ou accessible au serveur.
    Dim bag = UO.GetSerial("lastcontainer")
    If UO.IsContainer(bag) Then
        UO.SetReceivingContainer(bag)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Après le nettoyage, Grab utilise un sac à dos sans but explicite. Un ID positif ne confirme pas à lui seul que le conteneur est chargé ou accessible au serveur.

---

[ru](API-UO-SetReceivingContainer) · [en](API-UO-SetReceivingContainer-en) · [uk](API-UO-SetReceivingContainer-uk) · [de](API-UO-SetReceivingContainer-de) · [fr](API-UO-SetReceivingContainer-fr) · [it](API-UO-SetReceivingContainer-it) · [es](API-UO-SetReceivingContainer-es) · [zh-tw](API-UO-SetReceivingContainer-zh-tw) · [ja](API-UO-SetReceivingContainer-ja) · [ko](API-UO-SetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
