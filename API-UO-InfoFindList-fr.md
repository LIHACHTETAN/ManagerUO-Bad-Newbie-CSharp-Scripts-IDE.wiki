# UO.InfoFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Les sorties ont enregistré les définitions AddFindList dans le journal local du client. Utile pour vérifier le nom, la commande, type et hue après avoir ajouté ou supprimé des règles. Ne montre pas les objets trouvés dans le monde.

## Syntaxe exacte

```text
UO.InfoFindList() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit : aucune valeur de retour. N'attribuez pas l'appel à une variable et ne le testez pas par rapport à TRUE/1. L'état des définitions peut être déduit par UO.InfoFindList(); la recherche elle-même est lancée séparément via UO.FindList().

## Comportement

- N'accepte pas les arguments ; imprime tous les ensembles du runtime actuel sur une seule ligne.
- L'entrée list|type|color n'a pas de couleur si AddFindList a été appelée avec deux arguments. " | " est utilisé entre les enregistrements. Les littéraux numériques sont affichés sous forme de texte décimal ; l'ordre correspond à l'addition.
- N'exécute pas FindList et ne modifie pas FindItem/FindCount. Pour un magasin vide, une chaîne vide est transmise au canal de message ; ce n'est pas un message explicite "la liste est vide".
- Les définitions sont dans l'état de script donné runtime. Indépendant autre runtime a son propre ensemble ; La fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre poste, appelez d'abord ClearFindList("name"). La modification des définitions n’efface pas les FindItem/FindCount/GetFoundItems déjà reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare exactement le texte enregistré. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteLegacyManualAlias

Connecte les lignes enregistrées du groupe AddFindList à " | ".

Le texte reçu est envoyé à SystemMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SystemMessage

Envoie du texte via bridge.Print avec systemMessageColor.

FontColor est utilisé par une autre commande, UO.UOAMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SystemMessage`.

Pour le traitement automatique des résultats de recherche, utilisez l'analyse de texte GetFoundItems plutôt que InfoFindList.


## Exemples

### Vérifier les règles créées

```vb
SUB BuildLoot()
    # Effacer uniquement notre ensemble évite les doublons lors d’un nouvel appel.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Explication des paramètres et du déroulement:**

- Pour cela, définissez la ligne loot|3821|-1 | loot|3962|-1 : 3821 = 0x0EED, 3962 = 0x0F7A. Il s'agit du type, et non du serial de l'élément trouvé.

### Comparez les définitions avant et après la suppression

```vb
SUB Main()
    UO.ClearFindList("check")
    UO.AddFindList("check", 0x0EED, 0)
    UO.AddFindList("check", 0x0EED, 0x0044)
    UO.Print("Before:")
    # Les définitions sont dérivées ici, même si de telles choses n'existent pas dans le monde.
    UO.InfoFindList()
    UO.DeleteFindList("check", 0x0EED, 0x0044)
    UO.Print("After:")
    UO.InfoFindList()
END SUB
```

**Explication des paramètres et du déroulement:**

- La sortie Before/After permet de voir la suppression d'une seule couleur ; d'autres ensembles nommés seront également affichés s'ils existent.

### Distinguer les règles et l'existence réelle des choses

```vb
SUB Main()
    UO.ClearFindList("stock")
    UO.AddFindList("stock", 0x0EED)
    # Tout d'abord, une description des règles, puis une recherche séparée dans le sac à dos.
    UO.InfoFindList()
    VAR first = UO.FindList("stock", "backpack")
    IF first = "" THEN
        UO.Print("Rule exists, but no matching item is loaded")
    ELSE
        UO.Print("Objects: " + CStr(UO.FindCount()))
        UO.Print("Units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La présence de la ligne stock|3821 confirme la règle, mais pas la présence de l'or. La quantité serial et la somme des unités sont lues après une recherche réussie.

---

[ru](API-UO-InfoFindList) · [en](API-UO-InfoFindList-en) · [uk](API-UO-InfoFindList-uk) · [de](API-UO-InfoFindList-de) · [fr](API-UO-InfoFindList-fr) · [it](API-UO-InfoFindList-it) · [es](API-UO-InfoFindList-es) · [zh-tw](API-UO-InfoFindList-zh-tw) · [ja](API-UO-InfoFindList-ja) · [ko](API-UO-InfoFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
