# UO.Grab

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.

## Syntaxe exacte

```text
UO.Grab() -> Integer
UO.Grab(Count:Any, ObjID:Any) -> Any
UO.Grab(amount:Any, item:Any, container:Any) -> Integer
UO.Grab(amount:Any, item:Any, container:Any, timeout:Any) -> Integer
UO.Grab(amount:Integer, id:Integer) -> Integer
UO.Grab(amount:Integer, id:String) -> Integer
UO.Grab(amount:String, id:String) -> Integer
UO.Grab(id:Any) -> Integer
```

## Paramètres

- `id` — Alias Serial/article. Sans arguments, la sélection interactive commence ; avec un argument, exactement l'unité 1 de cet élément est prise.
- `item` — Alias Serial/article. Sans arguments, la sélection interactive commence ; avec un argument, exactement l'unité 1 de cet élément est prise.
- `ObjID` — Alias Serial/article. Sans arguments, la sélection interactive commence ; avec un argument, exactement l'unité 1 de cet élément est prise.
- `amount` — Dans les formes 2..4, la quantité est le premier argument, puis item. 0 désigne la pile entière selon les règles de MoveItem ; ne modifiez pas la commande avec le formulaire Grab(item).
- `Count` — Dans les formes 2..4, la quantité est le premier argument, puis item. 0 désigne la pile entière selon les règles de MoveItem ; ne modifiez pas la commande avec le formulaire Grab(item).
- `container` — Formulaires 3/4 uniquement : affectation explicite. Sans cela - state.ReceivingContainer, si >0, sinon backpack. Les lignes self/my/backpack dans la destination désignent un sac à dos ; ground - masse.
- `timeout` — Uniquement la forme 4, millisecondes. Envoyé à CompactMoveItem en attente de confirmation ; les coordonnées ground proviennent de self, conteneur - 0xFFFF/0xFFFF/0.

## Retour

Integer Boolean : 1 - le choix interactif est accepté, ou le transfert est accepté/confirmé selon le formulaire sélectionné ; 0 - échec/aucun article approprié. Un résultat sans argument ne signifie pas que l'élément a déjà été transféré.

## Comportement

- CompactGrab conserve la forme historique Grab(item)=1 unité. Les formulaires sans timeout utilisent CompactMoveItem sans forcer une attente de confirmation ; le formulaire avec timeout précise wait=true.
- Serial 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem. Les règles du serveur, stack amount et le conteneur actuel affectent le résultat. Trois/quatre arguments ne sont pas des coordonnées drop.
- amount<=0 demande toute la pile. Avec timeout, une valeur négative devient 0 et une observation locale est toujours effectuée ; les sondages attendent 10 ms. Un transfert partiel vérifie la baisse de quantité source ; un transfert entier vérifie la destination et, au sol, X/Y/Z. Ce sont des observations du monde, pas un nouvel accusé de réception corrélé ; un état déjà conforme peut réussir immédiatement. Le délai expiré renvoie 0 après un envoi possible.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. CompactGrab

Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.

CompactGrab conserve la forme historique Grab(item)=1 unité. Les formulaires sans timeout utilisent CompactMoveItem sans forcer une attente de confirmation ; le formulaire avec timeout précise wait=true.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CompactGrab`.

#### 2. CompactMoveItem

CompactGrab conserve la forme historique Grab(item)=1 unité. Les formulaires sans timeout utilisent CompactMoveItem sans forcer une attente de confirmation ; le formulaire avec timeout précise wait=true.

Serial 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem. Les règles du serveur, stack amount et le conteneur actuel affectent le résultat. Trois/quatre arguments ne sont pas des coordonnées drop.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CompactMoveItem`.

#### 3. RequestInteractiveGrabTarget

Serial 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem. Les règles du serveur, stack amount et le conteneur actuel affectent le résultat. Trois/quatre arguments ne sont pas des coordonnées drop.

Integer Boolean : 1 - le choix interactif est accepté, ou le transfert est accepté/confirmé selon le formulaire sélectionné ; 0 - échec/aucun article approprié. Un résultat sans argument ne signifie pas que l'élément a déjà été transféré.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RequestInteractiveGrabTarget`.

#### 4. WaitForMoveConfirmation

amount<=0 demande toute la pile. Avec timeout, une valeur négative devient 0 et une observation locale est toujours effectuée ; les sondages attendent 10 ms. Un transfert partiel vérifie la baisse de quantité source ; un transfert entier vérifie la destination et, au sol, X/Y/Z. Ce sont des observations du monde, pas un nouvel accusé de réception corrélé ; un état déjà conforme peut réussir immédiatement. Le délai expiré renvoie 0 après un envoi possible.

amount<=0 demande toute la pile. Avec timeout, une valeur négative devient 0 et une observation locale est toujours effectuée ; les sondages attendent 10 ms. Un transfert partiel vérifie la baisse de quantité source ; un transfert entier vérifie la destination et, au sol, X/Y/Z. Ce sont des observations du monde, pas un nouvel accusé de réception corrélé ; un état déjà conforme peut réussir immédiatement. Le délai expiré renvoie 0 après un envoi possible.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitForMoveConfirmation`.

Serial 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem. Les règles du serveur, stack amount et le conteneur actuel affectent le résultat. Trois/quatre arguments ne sont pas des coordonnées drop.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.
#
# Integer Boolean : 1 - sélection interactive acceptée, ou transfert accepté/confirmé selon
# forme sélectionnée ; 0 - échec/aucun article approprié. Un résultat non concluant ne signifie pas
# que l'article a déjà été transféré.

Sub Main()
    # Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.

    # Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.
    Dim accepted = UO.Grab()
    UO.Print(accepted)
End Sub
```

**Explication des paramètres et du déroulement:**

- Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.

### Option explicite

```vb
# Option explicite
#
# Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.
#
# Integer Boolean : 1 - sélection interactive acceptée, ou transfert accepté/confirmé selon
# forme sélectionnée ; 0 - échec/aucun article approprié. Un résultat non concluant ne signifie pas
# que l'article a déjà été transféré.

Sub Main()
    # CompactGrab conserve la forme historique Grab(item)=1 unité. Formulaires sans utilisation de timeout
    # CompactMoveItem sans attente forcée de confirmation ; le formulaire avec timeout précise wait=true.

    # CompactGrab conserve la forme historique Grab(item)=1 unité. Les formulaires sans timeout utilisent CompactMoveItem sans forcer une attente de confirmation ; le formulaire avec timeout précise wait=true.
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab("lastobject"))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- CompactGrab conserve la forme historique Grab(item)=1 unité. Les formulaires sans timeout utilisent CompactMoveItem sans forcer une attente de confirmation ; le formulaire avec timeout précise wait=true.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.
#
# Integer Boolean : 1 - sélection interactive acceptée, ou transfert accepté/confirmé selon
# forme sélectionnée ; 0 - échec/aucun article approprié. Un résultat non concluant ne signifie pas
# que l'article a déjà été transféré.

Sub Main()
    # Serial 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem.
    # Les règles du serveur, stack amount et le conteneur actuel affectent le résultat. Trois/quatre arguments
    # ne sont pas des coordonnées drop.

    # Serial 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem. Les règles du serveur, stack amount et le conteneur actuel affectent le résultat. Trois/quatre arguments ne sont pas des coordonnées drop.
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab(0, "lastobject", "backpack", 2000))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Serial 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem. Les règles du serveur, stack amount et le conteneur actuel affectent le résultat. Trois/quatre arguments ne sont pas des coordonnées drop.

---

[ru](API-UO-Grab) · [en](API-UO-Grab-en) · [uk](API-UO-Grab-uk) · [de](API-UO-Grab-de) · [fr](API-UO-Grab-fr) · [it](API-UO-Grab-it) · [es](API-UO-Grab-es) · [zh-tw](API-UO-Grab-zh-tw) · [ja](API-UO-Grab-ja) · [ko](API-UO-Grab-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
