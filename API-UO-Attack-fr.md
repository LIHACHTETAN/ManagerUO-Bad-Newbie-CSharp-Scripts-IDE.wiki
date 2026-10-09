# UO.Attack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Dirige une demande d’attaque vers un serial spécifique. Convient lorsque la cible a déjà été sélectionnée par l'utilisateur ou trouvée par une autre équipe ; Il n’y a pas de recherche indépendante par vêtements/distance ici.

## Syntaxe exacte

```text
UO.Attack(ObjID:Any) -> Unit
UO.Attack(id:Integer) -> Unit
UO.Attack(id:String) -> Unit
```

## Paramètres

- `id` — Serial mobile : Integer, une chaîne décimale/hex ou un nom d'objet résolvable (par exemple, lasttarget ou le nom AddObject). Pas graphic/type et pas le nom de la classe. Argument requis ; 0 n'est pas un ordre pour arrêter le combat. Pour sélectionner une cible sans son ID, utilisez la recherche ou le target dans le jeu.
- `ObjID` — Serial mobile : Integer, une chaîne décimale/hex ou un nom d'objet résolvable (par exemple, lasttarget ou le nom AddObject). Pas graphic/type et pas le nom de la classe. Argument requis ; 0 n'est pas un ordre pour arrêter le combat. Pour sélectionner une cible sans son ID, utilisez la recherche ou le target dans le jeu.

## Retour

Unit - aucune valeur. Écrivez UO.Attack(enemy) sur une ligne distincte, et non VAR result=UO.Attack(...). La fin d'un appel ne confirme pas l'atteinte, les dommages ou l'acceptation du serveur.

## Comportement

- Le défi lui-même ne repousse pas les morts, les lointains, les self, les alliés, les serial vides ou les objets. Vérifiez la cible sélectionnée ; de préférence filtré mobile à partir de GetMobiles/FindMan.
- Le standard GameActions.Attack est utilisé : il peut y avoir une question sur une attaque criminelle avec EnabledCriminalActionQuery. En fonctionnement normal, LastAttack/NewTargetSystemSerial est mis à jour et un paquet de demande d'attaque est envoyé.
- La commande n'active pas WarMode séparément, ne double-clique pas sur la souris, ne trace pas d'itinéraire ou ne démarre pas un cycle d'attaques répétées. La gestion du mode combat et des combats ultérieurs dépend du serveur.
- Une erreur de résolution peut se produire pour une chaîne avec un nom d'objet inconnu. Le test Exists prouve la présence de l'objet, mais pas qu'il s'agit de mobile ; GetMobiles produit exactement mobiles.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. Attack

La forme chaîne résout le nom en serial ; numérique envoie ID au client.

Il n'y a pas de valeur de retour.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Attack`.

#### 2. Attack

Appelle GameActions.Attack sur le fil de discussion du jeu.

La confirmation pénale standard et la soumission de la demande s'appliquent.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

Le pointage, le tri et la sélection de l'équipement par l'utilisateur ne font pas partie de cette commande.


## Exemples

### Attaquez la dernière cible vivante sélectionnée après avoir vérifié

```vb
SUB Main()
    VAR selected = UO.LastTarget()
    # LastTarget returns an Integer, matching the IDs in the array below.
    # Nous recherchons ce ID parmi les mobiles visibles vivants, résolus par notoriety.
    VAR allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(allowed)
        IF allowed[i] = selected THEN
            UO.Attack(selected)
            RETURN
        END IF
        i += 1
    WEND
    UO.Print("Selected target does not pass the filters")
END SUB
```

**Explication des paramètres et du déroulement:**

- lasttarget peut être un objet ou un personnage amical. La liste allowed exclut ces cas ; Attack est appelé au plus une fois.

### Trouvez d'abord Enemy, puis attaquez à la hauteur disponible

```vb
SUB Main()
    # FindMan : statut=5, rayon=6, nearest=true, maxZ=4, tout body/hue.
    VAR enemy = UO.FindMan(5, 6, true, 4, -1, -1, false)
    IF enemy = 0 THEN
        RETURN
    END IF
    IF UO.IsDead(enemy) = 0 THEN
        UO.AddObject("enemy", enemy)
        UO.Attack(enemy)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- FindMan renvoie serial et n'attaque pas. La vérification IsDead a été ajoutée séparément car FindMan n'a pas aliveOnly.

### Cible la plus proche avec vérification de géométrie séparée

```vb
SUB Main()
    VAR targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(targets)
        VAR enemy = targets[i]
        # Les sept arguments CheckLOS : de, à, numéro de carte.
        IF UO.CheckLOS(UO.GetX(self), UO.GetY(self), UO.GetZ(self), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum()) THEN
            UO.Attack(enemy)
            RETURN
        END IF
        i += 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- GetMobiles est déjà commandé par nearest=true. S'il y a un mur devant la première cible, la suivante est vérifiée ; la présence de visibleOnly ne remplace pas en soi CheckLOS. La vérification du serveur peut varier.

---

[ru](API-UO-Attack) · [en](API-UO-Attack-en) · [uk](API-UO-Attack-uk) · [de](API-UO-Attack-de) · [fr](API-UO-Attack-fr) · [it](API-UO-Attack-it) · [es](API-UO-Attack-es) · [zh-tw](API-UO-Attack-zh-tw) · [ja](API-UO-Attack-ja) · [ko](API-UO-Attack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
