# UO.BookSetHeader

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Books](UO-Topic-books)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Définit le titre et l’auteur du livre modifiable ouvert.

## Syntaxe exacte

```text
UO.BookSetHeader(Title:Any, Author:Any) -> Unit
```

## Paramètres

- `Title` — Titre : la commande et l’éditeur gardent les 47 premiers caractères.
- `Author` — Auteur : seuls les 29 premiers caractères sont gardés.

## Retour

Unit : aucune valeur. Il s’agit d’une demande d’écriture, pas de TRUE/FALSE ni d’une confirmation serveur. Le serveur peut refuser.

## Comportement

- Ouvrez d’abord le livre voulu dans le jeu. La commande vise le dernier livre ouvert, sans paramètre ID. Vérifiez la sélection si plusieurs livres sont ouverts. Get lit les données reçues et ne demande pas de page manquante.
- Le gestionnaire conserve les livres dans la session, même sans affichage. Fermer et rouvrir la vue conserve livre et brouillon. Fermer le livre le retire des livres ouverts ; une déconnexion efface les livres serveur.
- Seuls les livres modifiables acceptent l’écriture. Page invalide et texte excessif sont refusés. BookSetText valide toutes les pages avant l’envoi : une erreur tardive ne produit pas d’écriture partielle.

### Fonctions internes : de l’appel au résultat

Le serveur envoie en-tête, nombre de pages et contenu. SessionBooks valide chaque paquet complet, conserve les données et actualise la vue. Basic sélectionne le dernier livre via le bridge ; SessionBook lit les lignes ou valide puis envoie les modifications. ModernBookGump affiche ces données et conserve les brouillons lors du détachement graphique.

#### 1. GetOpenBook

Ouvrez d’abord le livre voulu dans le jeu. La commande vise le dernier livre ouvert, sans paramètre ID. Vérifiez la sélection si plusieurs livres sont ouverts. Get lit les données reçues et ne demande pas de page manquante.

Le gestionnaire conserve les livres dans la session, même sans affichage. Fermer et rouvrir la vue conserve livre et brouillon. Fermer le livre le retire des livres ouverts ; une déconnexion efface les livres serveur.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetOpenBook`.

#### 2. SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*

Seuls les livres modifiables acceptent l’écriture. Page invalide et texte excessif sont refusés. BookSetText valide toutes les pages avant l’envoi : une erreur tardive ne produit pas d’écriture partielle.

Unit : aucune valeur. Il s’agit d’une demande d’écriture, pas de TRUE/FALSE ni d’une confirmation serveur. Le serveur peut refuser.

Source du projet: `src/ClassicUO.Client/Game/Managers/SessionBooks.cs`; fonction `SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*`.

La fonction auxiliaire est complète. Son TRUE indique seulement une vérification locale et un appel, sans confirmer l’enregistrement serveur.


## Exemples

### Utilisation directe

```vb
# Utilisation directe
#
# Définit le titre et l’auteur du livre modifiable ouvert.
#
# Unit : aucune valeur. Il s’agit d’une demande d’écriture, pas de TRUE/FALSE ni d’une
# confirmation serveur. Le serveur peut refuser.

SUB Main()
    # Le livre voulu doit être ouvert, ses pages reçues et modifiable pour écrire. 1, 2 et 3 sont
    # des numéros de page à vérifier. Noms et textes sont des exemples.

    UO.BookSetHeader("Mining route", "Alice")
END SUB
```

**Explication des paramètres et du déroulement:**

- Le livre voulu doit être ouvert, ses pages reçues et modifiable pour écrire. 1, 2 et 3 sont des numéros de page à vérifier. Noms et textes sont des exemples.

### Scénario pratique

```vb
# Scénario pratique
#
# Définit le titre et l’auteur du livre modifiable ouvert.
#
# Unit : aucune valeur. Il s’agit d’une demande d’écriture, pas de TRUE/FALSE ni d’une
# confirmation serveur. Le serveur peut refuser.

SUB Main()
    # Le livre voulu doit être ouvert, ses pages reçues et modifiable pour écrire. 1, 2 et 3 sont
    # des numéros de page à vérifier. Noms et textes sont des exemples.

    VAR route = "Northern mine"
    VAR author = "Alice"
    UO.BookSetHeader("Route: " + route, author)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le livre voulu doit être ouvert, ses pages reçues et modifiable pour écrire. 1, 2 et 3 sont des numéros de page à vérifier. Noms et textes sont des exemples.

### Fonction auxiliaire complète

```vb
# Fonction auxiliaire complète
#
# Définit le titre et l’auteur du livre modifiable ouvert.
#
# Unit : aucune valeur. Il s’agit d’une demande d’écriture, pas de TRUE/FALSE ni d’une
# confirmation serveur. Le serveur peut refuser.

SUB Main()
    # Le livre voulu doit être ouvert, ses pages reçues et modifiable pour écrire. 1, 2 et 3 sont
    # des numéros de page à vérifier. Noms et textes sont des exemples.
    # La fonction auxiliaire est complète. Son TRUE indique seulement une vérification locale et un
    # appel, sans confirmer l’enregistrement serveur.

    VAR requested = SetNotebookHeader("Supply list", "Alice")
END SUB

FUNCTION SetNotebookHeader(title, author)
    IF Len(title) > 47 OR Len(author) > 29 THEN
        RETURN FALSE
    END IF
    UO.BookSetHeader(title, author)
    RETURN TRUE
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- Le livre voulu doit être ouvert, ses pages reçues et modifiable pour écrire. 1, 2 et 3 sont des numéros de page à vérifier. Noms et textes sont des exemples.
- La fonction auxiliaire est complète. Son TRUE indique seulement une vérification locale et un appel, sans confirmer l’enregistrement serveur.

[Русский](API-UO-BookSetHeader) · [English](API-UO-BookSetHeader-en) · [Українська](API-UO-BookSetHeader-uk) · [Deutsch](API-UO-BookSetHeader-de) · [Français](API-UO-BookSetHeader-fr) · [Italiano](API-UO-BookSetHeader-it) · [Español](API-UO-BookSetHeader-es) · [繁體中文](API-UO-BookSetHeader-zh-tw) · [日本語](API-UO-BookSetHeader-ja) · [한국어](API-UO-BookSetHeader-ko)
