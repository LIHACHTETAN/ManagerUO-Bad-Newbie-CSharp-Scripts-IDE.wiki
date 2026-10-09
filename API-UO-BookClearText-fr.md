# UO.BookClearText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Efface toutes les pages du livre modifiable ouvert, en gardant titre et auteur.

## Syntaxe exacte

```text
UO.BookClearText() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit : aucune valeur. Il s’agit d’une demande d’écriture, pas de TRUE/FALSE ni d’une confirmation serveur. Le serveur peut refuser.

## Comportement

- Ouvrez d’abord le livre voulu dans le jeu. La commande vise le dernier livre ouvert, sans paramètre ID. Vérifiez la sélection si plusieurs livres sont ouverts. Get lit les données reçues et ne demande pas de page manquante.
- Le gestionnaire conserve les livres dans la session, même sans affichage. Fermer et rouvrir la vue conserve livre et brouillon. Fermer le livre le retire des livres ouverts ; une déconnexion efface les livres serveur.
- Seuls les livres modifiables acceptent l’écriture. Page invalide et texte excessif sont refusés. BookSetText valide toutes les pages avant l’envoi : une erreur tardive ne produit pas d’écriture partielle.
- BookClearText envoie un texte vide pour chaque page et détruit le contenu précédent. Utilisez votre propre copie modifiable. Titre et auteur restent inchangés.

### Fonctions internes : de l’appel au résultat

Le serveur envoie en-tête, nombre de pages et contenu. SessionBooks valide chaque paquet complet, conserve les données et actualise la vue. Basic sélectionne le dernier livre via le bridge ; SessionBook lit les lignes ou valide puis envoie les modifications. ModernBookGump affiche ces données et conserve les brouillons lors du détachement graphique.

#### 1. GetOpenBook

Ouvrez d’abord le livre voulu dans le jeu. La commande vise le dernier livre ouvert, sans paramètre ID. Vérifiez la sélection si plusieurs livres sont ouverts. Get lit les données reçues et ne demande pas de page manquante.

Le gestionnaire conserve les livres dans la session, même sans affichage. Fermer et rouvrir la vue conserve livre et brouillon. Fermer le livre le retire des livres ouverts ; une déconnexion efface les livres serveur.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetOpenBook`.

#### 2. ReceiveHeader

Seuls les livres modifiables acceptent l’écriture. Page invalide et texte excessif sont refusés. BookSetText valide toutes les pages avant l’envoi : une erreur tardive ne produit pas d’écriture partielle.

Unit : aucune valeur. Il s’agit d’une demande d’écriture, pas de TRUE/FALSE ni d’une confirmation serveur. Le serveur peut refuser.

Source du projet: `src/ClassicUO.Client/Game/Managers/SessionBooks.cs`; fonction `ReceiveHeader`.

Ouvrez d’abord le livre voulu dans le jeu. La commande vise le dernier livre ouvert, sans paramètre ID. Vérifiez la sélection si plusieurs livres sont ouverts. Get lit les données reçues et ne demande pas de page manquante.


## Exemples

### Utilisation directe

```vb
# Utilisation directe
#
# Efface toutes les pages du livre modifiable ouvert, en gardant titre et auteur.
#
# Unit : aucune valeur. Il s’agit d’une demande d’écriture, pas de TRUE/FALSE ni d’une
# confirmation serveur. Le serveur peut refuser.

SUB Main()
    # Le livre voulu doit être ouvert, ses pages reçues et modifiable pour écrire. 1, 2 et 3 sont
    # des numéros de page à vérifier. Noms et textes sont des exemples.

    UO.BookClearText()
END SUB
```

**Explication des paramètres et du déroulement:**

- Le livre voulu doit être ouvert, ses pages reçues et modifiable pour écrire. 1, 2 et 3 sont des numéros de page à vérifier. Noms et textes sont des exemples.

### Scénario pratique

```vb
# Scénario pratique
#
# Efface toutes les pages du livre modifiable ouvert, en gardant titre et auteur.
#
# Unit : aucune valeur. Il s’agit d’une demande d’écriture, pas de TRUE/FALSE ni d’une
# confirmation serveur. Le serveur peut refuser.

SUB Main()
    # Le livre voulu doit être ouvert, ses pages reçues et modifiable pour écrire. 1, 2 et 3 sont
    # des numéros de page à vérifier. Noms et textes sont des exemples.

    UO.BookClearText()
    UO.BookSetHeader("New expedition", "Alice")
    UO.BookSetPageText(1, "Bring bandages")
END SUB
```

**Explication des paramètres et du déroulement:**

- Le livre voulu doit être ouvert, ses pages reçues et modifiable pour écrire. 1, 2 et 3 sont des numéros de page à vérifier. Noms et textes sont des exemples.

### Fonction auxiliaire complète

```vb
# Fonction auxiliaire complète
#
# Efface toutes les pages du livre modifiable ouvert, en gardant titre et auteur.
#
# Unit : aucune valeur. Il s’agit d’une demande d’écriture, pas de TRUE/FALSE ni d’une
# confirmation serveur. Le serveur peut refuser.

SUB Main()
    # Le livre voulu doit être ouvert, ses pages reçues et modifiable pour écrire. 1, 2 et 3 sont
    # des numéros de page à vérifier. Noms et textes sont des exemples.

    ResetNotebook("Supply list", "Alice", "Bandages" + Chr(10) + "Food")
END SUB

SUB ResetNotebook(title, author, firstPage)
    UO.BookClearText()
    UO.BookSetHeader(title, author)
    UO.BookSetPageText(1, firstPage)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le livre voulu doit être ouvert, ses pages reçues et modifiable pour écrire. 1, 2 et 3 sont des numéros de page à vérifier. Noms et textes sont des exemples.

---

[ru](API-UO-BookClearText) · [en](API-UO-BookClearText-en) · [uk](API-UO-BookClearText-uk) · [de](API-UO-BookClearText-de) · [fr](API-UO-BookClearText-fr) · [it](API-UO-BookClearText-it) · [es](API-UO-BookClearText-es) · [zh-tw](API-UO-BookClearText-zh-tw) · [ja](API-UO-BookClearText-ja) · [ko](API-UO-BookClearText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
