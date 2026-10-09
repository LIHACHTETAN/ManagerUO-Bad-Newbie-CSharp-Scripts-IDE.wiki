# UO.SetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Désigne un conteneur de destination pour les transferts ultérieurs via Grab lorsqu'aucun autre conteneur n'est spécifié dans le transfert lui-même. C'est le réglage du Basic runtime actuel. L'équipe ne récupère rien elle-même et ne souscrit pas au transfert automatique des articles reçus.

## Syntaxe exacte

```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

## Paramètres

- `container` — Conteneur Serial, son nom enregistré, "backpack" ou "my". 0 annule l'affectation. Sans arguments, lastobject est utilisé - le dernier objet appliqué, non réinitialisé. Si le nom n’est pas résolu en serial positif, l’affectation est supprimée. L'installation elle-même ne vérifie pas la disponibilité du serveur ni l'adéquation de l'objet à la migration.

## Retour

Unit : aucune valeur de retour. Vous ne pouvez pas utiliser VAR result = UO.SetCatchBag(...), IF UO.SetCatchBag(...) ou attendre le numéro 1 comme confirmation. Le mouvement réel est effectué par une commande distincte, par exemple Grab.

## Comportement

- UO.SetCatchBag() et UO.SetReceivingContainer() ont des valeurs de forme différentes sans arguments : la première prend lastobject, la seconde réinitialise le conteneur.
- Réinitialisation explicite : UO.UnsetCatchBag(), UO.UnsetReceivingContainer() ou UO.SetCatchBag(0). Après la réinitialisation, Grab utilise son sac à dos sans but précis.
- L'installation de serial ne signifie pas que le serveur autorisera l'installation de l'élément à cet endroit. La distance, l'existence et la disponibilité sont vérifiées lors du transfert effectif.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Désigne un conteneur de destination pour les transferts ultérieurs via Grab lorsqu'aucun autre conteneur n'est spécifié dans le transfert lui-même. C'est le réglage du Basic runtime actuel. L'équipe ne récupère rien elle-même et ne souscrit pas au transfert automatique des articles reçus.

Formulaires enregistrés :
```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

UO.SetCatchBag() et UO.SetReceivingContainer() ont des valeurs de forme différentes sans arguments : la première prend lastobject, la seconde réinitialise le conteneur.

Fragment testé C# :
```csharp
case "setcatchbag":
                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");
                    break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Unit : aucune valeur de retour. Vous ne pouvez pas utiliser VAR result = UO.SetCatchBag(...), IF UO.SetCatchBag(...) ou attendre le numéro 1 comme confirmation. Le mouvement réel est effectué par une commande distincte, par exemple Grab.


## Exemples

### Attribuez explicitement votre sac à dos

```vb
# Attribuez explicitement votre sac à dos
#
# Attribue un conteneur de destination pour les transferts ultérieurs via Grab lorsqu'il n'y a pas de transfert dans le transfert lui-même
# un autre conteneur est spécifié. C'est le réglage du Basic runtime actuel. L'équipe elle-même ne soulève rien
# et ne souscrit pas au transfert automatique de tout article reçu.
#
# Unit : aucune valeur de retour. Vous ne pouvez pas utiliser VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) ou attendez le numéro 1 comme confirmation. Mouvement réel
# exécuté par une commande distincte, par exemple Grab.

SUB Main()
    # Le paramètre unique container reçoit la chaîne "backpack". Runtime le résout dans serial
    # votre sac à dos.
    # L'appel est écrit sur une ligne distincte sans VAR result car il renvoie Unit. Message Print
    # décrit le paramètre plutôt que de confirmer le transfert de l'élément.

    VAR destination = 'backpack'
    UO.SetCatchBag(destination)
    UO.Print('Receiving container: own backpack')
    # Ensuite, vous pouvez appeler Grab pour les éléments nécessaires.
    # Ce paramètre lui-même ne déplace pas les éléments.
END SUB
```

**Explication des paramètres et du déroulement:**

- Le paramètre unique container reçoit la chaîne "backpack". Runtime le permet dans le serial de son sac à dos.
- L'appel est écrit sur une ligne distincte sans VAR result car il renvoie Unit. Le message Print décrit le paramètre et ne confirme pas le transfert de l'élément.

### Sélectionnez le dernier conteneur utilisé

```vb
# Sélectionnez le dernier conteneur utilisé
#
# Attribue un conteneur de destination pour les transferts ultérieurs via Grab lorsqu'il n'y a pas de transfert dans le transfert lui-même
# un autre conteneur est spécifié. C'est le réglage du Basic runtime actuel. L'équipe elle-même ne soulève rien
# et ne souscrit pas au transfert automatique de tout article reçu.
#
# Unit : aucune valeur de retour. Vous ne pouvez pas utiliser VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) ou attendez le numéro 1 comme confirmation. Mouvement réel
# exécuté par une commande distincte, par exemple Grab.

SUB Main()
    # Cette surcharge n'a pas de paramètres : en interne le nom est lastobject.
    # Les parenthèses vides ne signifient pas une réinitialisation. Présélectionnez un conteneur adapté avec un double régulier
    # cliquez sur La disponibilité des sacs pour le transport réel dépend de l'état actuel du jeu.

    # Avant de commencer, double-cliquez sur le sac souhaité dans le jeu.
    # Le dernier objet utilisé doit être ce sac.
    UO.SetCatchBag()
    UO.Print('Destination taken from lastobject')
    # Les Grab suivants utilisent cette affectation.
END SUB
```

**Explication des paramètres et du déroulement:**

- Cette surcharge n'a pas de paramètres : en interne le nom est lastobject.
- Les parenthèses vides ne signifient pas une réinitialisation. Présélectionnez le conteneur approprié en double-cliquant simplement. La disponibilité des sacs pour le transport réel dépend de l'état actuel du jeu.

### Définir un serial spécifique, puis renvoyer l'affectation standard

```vb
# Définir un serial spécifique, puis renvoyer l'affectation standard
#
# Attribue un conteneur de destination pour les transferts ultérieurs via Grab lorsqu'il n'y a pas de transfert dans le transfert lui-même
# un autre conteneur est spécifié. C'est le réglage du Basic runtime actuel. L'équipe elle-même ne soulève rien
# et ne souscrit pas au transfert automatique de tout article reçu.
#
# Unit : aucune valeur de retour. Vous ne pouvez pas utiliser VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) ou attendez le numéro 1 comme confirmation. Mouvement réel
# exécuté par une commande distincte, par exemple Grab.

SUB Main()
    # Dans le premier appel, container=bag contient la chaîne hex serial. 0x40001234 - exemple, c'est obligatoire
    # remplacez par votre propre valeur.
    # Lors du deuxième appel, container=0 annule l'attribution. Le Grab suivant sans conteneur explicite
    # utilisez un sac à dos.
    # La réinitialisation est située après le bloc de report prévu. L'installation et la réinitialisation ne reviennent pas
    # résultat et ne déplacez pas les objets par eux-mêmes.

    # Remplacez le serial approximatif par le serial de votre sac disponible.
    VAR bag = '0x40001234'
    UO.SetCatchBag(bag)
    UO.Print('Configured destination: ' + bag)
    # C'est là que vont vos commandes de transfert.
    UO.SetCatchBag(0)
    UO.Print('Destination reset to the normal backpack fallback')
END SUB
```

**Explication des paramètres et du déroulement:**

- Dans le premier appel, container=bag contient la chaîne hex serial. 0x40001234 est un exemple ; vous devez le remplacer par votre propre valeur.
- Lors du deuxième appel, container=0 annule l'attribution. Le Grab suivant sans conteneur explicite utilise un sac à dos.
- La réinitialisation est située après le bloc de report prévu. La définition et la réinitialisation ne renvoient pas de résultat et ne déplacent pas les éléments d'elles-mêmes.

---

[ru](API-UO-SetCatchBag) · [en](API-UO-SetCatchBag-en) · [uk](API-UO-SetCatchBag-uk) · [de](API-UO-SetCatchBag-de) · [fr](API-UO-SetCatchBag-fr) · [it](API-UO-SetCatchBag-it) · [es](API-UO-SetCatchBag-es) · [zh-tw](API-UO-SetCatchBag-zh-tw) · [ja](API-UO-SetCatchBag-ja) · [ko](API-UO-SetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
