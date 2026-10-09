# UO.ToggleFly

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande de basculer le vol de son propre Gargoyle : du sol au vol, du vol au sol. Il s'agit d'une action et UO.Flying() vérifie uniquement l'état. La commande sera utile avant un itinéraire qui nécessite un certain mode.

## Syntaxe exacte

```text
UO.ToggleFly() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Il ne s'agit pas de TRUE/FALSE ou d'une confirmation du serveur. Vérifiez le résultat réel à l'aide de UO.Flying() après avoir traité la réponse du serveur.

## Comportement

- La seule forme est UO.ToggleFly(), sans ID, les coordonnées et le paramètre TRUE/FALSE. Se rapporte à votre personnage ; le vol d'un autre mobile ne peut pas être modifié.
- Envoie la requête 0xBF avec la sous-commande 0x0032. L'appel lui-même ne vérifie pas la race, la version du protocole, les autorisations du serveur ou le mode actuel ; choisissez-le pour votre propre Gargoyle sur un serveur avec support de vol.
- Le serveur peut échouer et la mise à jour de l'état intervient plus tard. N'appelez pas ToggleFly dans une boucle d'attente : un nouvel appel peut annuler le commutateur précédent. Envoyez une demande et lisez Flying jusqu'à l'expiration du délai.
- La hauteur de Z et le signe de vol sont des données différentes. UO.Flying() renvoie Integer 1/TRUE ou 0/FALSE ; FALSE est également possible s'il n'y a pas de caractère ou l'ancien protocole.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteClientApiCompatibility

La branche togglefly appelle bridge.ToggleFly.

Renvoie Unit immédiatement sans attendre la confirmation du mode.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ToggleFly

Via Invoke, il envoie le flux du jeu.

N'attribue pas de nouvel indicateur Flying localement.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ToggleFly`.

#### 3. Send_ToggleGargoyleFlying

Génère le package 0xBF / 0x0032.

L'acceptation et le nouveau statut sont déterminés par le serveur ; API ne renvoie pas d'accusé de réception.

Исходник проекта: `src/ClassicUO.Client/Network/OutgoingPackets.cs`; функция `Send_ToggleGargoyleFlying`.

EnsureFlight ci-dessous se trouve la fonction complète BASIC : vérifie le mode initial, envoie une commande et attend l'état pendant un temps limité.


## Exemples

### Activez le vol si nécessaire et vérifiez le résultat

```vb
SUB Main()
    # timeoutMs = 2000; poll interval = 50 ms; at most one toggle request.
    IF EnsureFlight(2000) THEN
        UO.Print("Flight confirmed; ready for the next stage")
    ELSE
        UO.Print("Flight not confirmed; route was not started")
    END IF
END SUB

FUNCTION EnsureFlight(timeoutMs)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    IF UO.Flying() THEN
        RETURN TRUE
    END IF
    UO.ToggleFly()
    VAR waited = 0
    WHILE waited < timeoutMs
        IF NOT UO.Connected() THEN
            RETURN FALSE
        END IF
        IF UO.Flying() THEN
            RETURN TRUE
        END IF
        WAIT(50)
        waited += 50
    WEND
    RETURN UO.Flying()
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- L'exemple est destiné à son Gargoyle sur un serveur prenant en charge le vol. EnsureFlight(timeoutMs) renvoie 1/TRUE si un vol est observé, sinon 0/FALSE. 2000 — limite d'attente en millisecondes ; vérifie toutes les ms 50. Si vous volez déjà, ToggleFly n'est pas appelé. Au maximum une demande est envoyée, puis l'état de la réponse est vérifié. Le délai de pause/planification du script peut augmenter le temps réel.

### Demander l'embarquement uniquement pendant le vol

```vb
SUB Main()
    # Nous ne changeons pas de mode si le vol est déjà désactivé ou si le personnage est manquant.
    IF UO.Connected() AndAlso UO.Flying() THEN
        UO.ToggleFly()
        VAR checks = 0
        WHILE UO.Connected() AndAlso UO.Flying() AndAlso checks < 40
            WAIT(50)
            checks += 1
        WEND
        IF UO.Connected() AndAlso NOT UO.Flying() THEN
            UO.Print("Landing state observed")
        ELSE
            UO.Print("Landing not confirmed")
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Jusqu'à ce que 40 attende 50 ms, une seule requête. La vérification Connected empêche que l'arrêt soit accepté comme un atterrissage réussi. La mise en pause du script peut augmenter la durée réelle.

### Commande de commutation manuelle pour raccourci clavier

```vb
SUB Main()
    # Conscient toggle : l’état change dans le sens inverse.
    IF UO.Connected() AndAlso NOT UO.Dead() THEN
        UO.ToggleFly()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Attribuez Main à une clé pour une demande de commutation. Ce n'est pas EnsureFlight : un nouvel appui pendant le vol demande l'atterrissage. Une répétition de clé ou deux scripts parallèles peuvent envoyer plusieurs requêtes ; aucun limiteur n'est installé ici.

---

[ru](API-UO-ToggleFly) · [en](API-UO-ToggleFly-en) · [uk](API-UO-ToggleFly-uk) · [de](API-UO-ToggleFly-de) · [fr](API-UO-ToggleFly-fr) · [it](API-UO-ToggleFly-it) · [es](API-UO-ToggleFly-es) · [zh-tw](API-UO-ToggleFly-zh-tw) · [ja](API-UO-ToggleFly-ja) · [ko](API-UO-ToggleFly-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
