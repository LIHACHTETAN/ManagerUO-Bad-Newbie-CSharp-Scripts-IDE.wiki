# UO.GetQuestArrow

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Commands](Runtime-API-Alphabetical-Index)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la position de la flèche de quête du serveur, pas celle de Track.

## Syntaxe exacte

```text
UO.GetQuestArrow() -> Array
UO.GetQuestArrow(point:Any) -> Array
```

## Paramètres

- `point` — Ancien paramètre facultatif : UO.GetQuestArrow(point) ne lit ni modifie point. Préférer UO.GetQuestArrow() et son tableau.

## Retour

Array [exists,x,y], trois entiers. [0] vaut 1/true si une flèche existe, sinon 0/false ; [1] X, [2] Y. Sans flèche [0,0,0]. Seul [0] est logique, pas le tableau. Plusieurs flèches : première conservée, sans choix par ID.

## Comportement

- Track(0) laisse la flèche serveur. Les marqueurs persistent sans graphiques et apparaissent à l’ouverture. Fermer les graphiques les conserve ; déconnecter les efface. Le serveur peut déplacer/retirer sa flèche. Les coordonnées ne prouvent pas l’accessibilité.
- Coordonnées de case sur la carte actuelle, pas pixels. Aucun Z ni carte. Choisir un point valide ; ni praticabilité, ni trajet, ni cible mobile ne sont vérifiés.
- Ancien paramètre facultatif : UO.GetQuestArrow(point) ne lit ni modifie point. Préférer UO.GetQuestArrow() et son tableau.

### Fonctions internes : de l’appel au résultat

SessionCharacterPanels valide les paquets complets et conserve les données dans le thread de session. Le bridge lit sans graphiques. GetProfile envoie 0xB8 et attend jusqu’à 3 secondes par pas de 25 ms. Track change un marqueur distinct. ProfileGump/QuestArrowGump affichent ces données. Les flèches sont exclues de GetGumpsCount.

#### 1. GetQuestArrow

Lit la position de la flèche de quête du serveur, pas celle de Track.

Array [exists,x,y], trois entiers. [0] vaut 1/true si une flèche existe, sinon 0/false ; [1] X, [2] Y. Sans flèche [0,0,0]. Seul [0] est logique, pas le tableau. Plusieurs flèches : première conservée, sans choix par ID.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetQuestArrow`.

#### 2. SessionCharacterPanels

Track(0) laisse la flèche serveur. Les marqueurs persistent sans graphiques et apparaissent à l’ouverture. Fermer les graphiques les conserve ; déconnecter les efface. Le serveur peut déplacer/retirer sa flèche. Les coordonnées ne prouvent pas l’accessibilité.

SessionCharacterPanels valide les paquets complets et conserve les données dans le thread de session. Le bridge lit sans graphiques. GetProfile envoie 0xB8 et attend jusqu’à 3 secondes par pas de 25 ms. Track change un marqueur distinct. ProfileGump/QuestArrowGump affichent ces données. Les flèches sont exclues de GetGumpsCount.

Source du projet: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; fonction `SessionCharacterPanels`.

Array [exists,x,y], trois entiers. [0] vaut 1/true si une flèche existe, sinon 0/false ; [1] X, [2] Y. Sans flèche [0,0,0]. Seul [0] est logique, pas le tableau. Plusieurs flèches : première conservée, sans choix par ID.


## Exemples

### Utilisation directe

```vb
# Utilisation directe
#
# Lit la position de la flèche de quête du serveur, pas celle de Track.
#
# Array [exists,x,y], trois entiers. [0] vaut 1/true si une flèche existe, sinon 0/false ; [1]
# X, [2] Y. Sans flèche [0,0,0]. Seul [0] est logique, pas le tableau. Plusieurs flèches :
# première conservée, sans choix par ID.

SUB Main()
    # Vérifier [0], puis X/Y dans [1]/[2]. Le tableau n’est ni serial ni Boolean.

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = TRUE THEN
        UO.Print(CStr(arrow[1]) + ", " + CStr(arrow[2]))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Vérifier [0], puis X/Y dans [1]/[2]. Le tableau n’est ni serial ni Boolean.

### Condition de jeu

```vb
# Condition de jeu
#
# Lit la position de la flèche de quête du serveur, pas celle de Track.
#
# Array [exists,x,y], trois entiers. [0] vaut 1/true si une flèche existe, sinon 0/false ; [1]
# X, [2] Y. Sans flèche [0,0,0]. Seul [0] est logique, pas le tableau. Plusieurs flèches :
# première conservée, sans choix par ID.

SUB Main()
    # Copie le point serveur dans Track sans mouvement ; la copie ne suit pas les changements
    # serveur.

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 1 THEN
        UO.Track(1, arrow[1], arrow[2])
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Copie le point serveur dans Track sans mouvement ; la copie ne suit pas les changements serveur.

### Fonction auxiliaire complète

```vb
# Fonction auxiliaire complète
#
# Lit la position de la flèche de quête du serveur, pas celle de Track.
#
# Array [exists,x,y], trois entiers. [0] vaut 1/true si une flèche existe, sinon 0/false ; [1]
# X, [2] Y. Sans flèche [0,0,0]. Seul [0] est logique, pas le tableau. Plusieurs flèches :
# première conservée, sans choix par ID.

SUB Main()
    # ArrowDistance donne GetDistance(x,y) ou −1 sans flèche. À deux cases au plus, seul Track est
    # retiré.

    VAR distance = ArrowDistance()
    IF distance >= 0 AND distance <= 2 THEN
        UO.Track(0)
    END IF
END SUB

FUNCTION ArrowDistance()
    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(arrow[1], arrow[2])
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- ArrowDistance donne GetDistance(x,y) ou −1 sans flèche. À deux cases au plus, seul Track est retiré.

[Русский](API-UO-GetQuestArrow) · [English](API-UO-GetQuestArrow-en) · [Українська](API-UO-GetQuestArrow-uk) · [Deutsch](API-UO-GetQuestArrow-de) · [Français](API-UO-GetQuestArrow-fr) · [Italiano](API-UO-GetQuestArrow-it) · [Español](API-UO-GetQuestArrow-es) · [繁體中文](API-UO-GetQuestArrow-zh-tw) · [日本語](API-UO-GetQuestArrow-ja) · [한국어](API-UO-GetQuestArrow-ko)
