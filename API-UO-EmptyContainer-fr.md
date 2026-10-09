# UO.EmptyContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Transfère tout le contenu direct d'un coffre, d'un sac ou d'un cadavre vers le conteneur spécifié. Le premier paramètre est toujours le délai en millisecondes. Si aucune source n'est spécifiée, une portée locale apparaît : sélectionnez le conteneur source. La destination par défaut est le sac à dos du personnage actuel.

## Syntaxe exacte

```text
UO.EmptyContainer(delay:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any, destination:Any) -> Integer
```

## Paramètres

- `delay` — Premier paramètre obligatoire : délai entre transferts, en millisecondes. Par exemple 350 - 0,35 secondes. Des valeurs entières sont utilisées ; les négatifs sont réduits à 0. GrabDelay n’est pas ajouté séparément à ce délai. La dernière pause est enregistrée afin que la ligne suivante ne dépasse pas la dernière requête.
- `source` — Deuxième paramètre facultatif : serial du conteneur source, une chaîne numérique/hex ou le nom de l'objet enregistré. lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my sont pris en charge. Si le paramètre est manquant ou égal à 0, un réticule apparaît. Sélectionnez un objet conteneur ou un cadavre ; Esc annule l'action.
- `destination` — Le troisième paramètre facultatif est serial ou le nom enregistré du conteneur de destination. backpack/self/my sélectionnent le sac à dos du personnage. receiving/catchbag sélectionne le conteneur SetCatchBag installé (ou le sac à dos, s'il n'est pas installé). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides s'ils se résolvent en un conteneur accessible. Un alias inconnu ou non défini génère une erreur. Si le paramètre n'est pas précisé, le sac à dos est utilisé ; le réglage receiving container ne remplace pas ce choix. La destination doit exister et être différente de source. Ground/0 n'est pas un conteneur de destination valide ici.

## Retour

Integer : 1 si la source n'était pas vide et qu'une demande de transfert pouvait être envoyée pour chaque article direct sélectionné ; 0 sur source vide, annulation de portée, destination non valide, délai de chargement ou échec d'envoi partiel/total. Ceci est le résultat des demandes des clients et non une garantie de vidage confirmé par le serveur.

## Comportement

- Formes exactes : EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). Chat en jeu avec le préfixe standard : ,emptycontainer 350 ; à partir du script : UO.EmptyContainer(350).
- Lors de la visée, la commande attend la sélection, l'annulation ou l'arrêt d'urgence. Le client continue de mettre à jour l'image et le réseau. Esc n'envoie aucun report, n'utilise pas l'ancien objet et renvoie 0. Si un autre viseur remplace cette sélection, l'action est également annulée.
- Si le contenu n'a pas encore été téléchargé, le client ouvre la source et attend jusqu'à 3000 ms pour que le serveur réponde. Le contenu masqué au client ne peut pas être transféré sans obtenir les données du serveur. Un coffre inaccessible/trop éloigné ou un bannissement de serveur entraînera un échec plutôt que de sélectionner un autre conteneur.
- Après réception des données, une liste d'éléments directs est créée. Chaque pile est migrée dans son intégralité, avec une demande de capture et de réinitialisation à la fois. Le sac ci-joint est transporté entièrement ; son contenu n'est pas recherché séparément. Les nouveaux éléments ajoutés ultérieurement ne sont pas inclus dans la liste actuelle.
- Avant chaque demande, il est revérifié que l'article est toujours dans le contenant d'origine. Vous ne pouvez pas imbriquer un conteneur dans lui-même ou dans son propre enfant. Si le curseur est occupé par un autre élément, la commande ne le réinitialise pas à votre place.
- Un conteneur de destination manquant n'est pas remplacé par un sac à dos. Le résultat 1 ne signifie pas que le serveur a accepté toutes les actions : si nécessaire, vérifiez le contenu après la mise à jour du serveur. Un arrêt d'urgence interrompt l'attente ; Les actions déjà envoyées ne sont pas annulées.
- Un nom stocké inconnu ou un format d'argument non valide provoque l'erreur API plutôt que de renvoyer 0. Distinguez-le d'un objet manquant serial valide : pour cela, l'opération renvoie 0.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Transfère tout le contenu direct d'un coffre, d'un sac ou d'un cadavre vers le conteneur spécifié. Le premier paramètre est toujours le délai en millisecondes. Si aucune source n'est spécifiée, une portée locale apparaît : sélectionnez le conteneur source. La destination par défaut est le sac à dos du personnage actuel. Formes exactes : EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). Chat en jeu avec le préfixe standard : ,emptycontainer 350 ; à partir du script : UO.EmptyContainer(350). Lors de la visée, la commande attend la sélection, l'annulation ou l'arrêt d'urgence. Le client continue de mettre à jour l'image et le réseau. Esc n'envoie pas de transferts, n'utilise pas l'ancien objet et renvoie 0. Si un autre viseur remplace cette sélection, l'action est également annulée. Si le contenu n'a pas encore été téléchargé, le client ouvre la source et attend une réponse du serveur jusqu'à 3000 ms. Le contenu masqué au client ne peut pas être transféré sans obtenir les données du serveur. Un coffre inaccessible/trop éloigné ou un bannissement de serveur entraînera un échec plutôt que de sélectionner un autre conteneur. Après réception des données, une liste d'éléments directs est créée. Chaque pile est migrée dans son intégralité, avec une demande de capture et de réinitialisation à la fois. Le sac ci-joint est transporté entièrement ; son contenu n'est pas recherché séparément. Les nouveaux éléments ajoutés ultérieurement ne sont pas inclus dans la liste actuelle. Avant chaque demande, il est revérifié que l'article est toujours dans le contenant d'origine. Vous ne pouvez pas imbriquer un conteneur dans lui-même ou dans son propre enfant. Si le curseur est occupé par un autre élément, la commande ne le réinitialise pas en votre nom. Un conteneur de destination manquant n'est pas remplacé par un sac à dos. Le résultat 1 ne signifie pas que le serveur a accepté toutes les actions : si nécessaire, vérifiez le contenu après la mise à jour du serveur. Un arrêt d'urgence interrompt l'attente ; Les actions déjà envoyées ne sont pas annulées. Un nom stocké inconnu ou un format d'argument non valide provoque l'erreur API plutôt que de renvoyer 0. Distinguez-le d'un objet manquant serial valide : pour cela, l'opération renvoie 0.

```csharp
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Résultat de la commande externe : Integer : 1 si la source n'était pas vide et qu'une demande de transfert a pu être envoyée pour chaque article direct sélectionné ; 0 sur source vide, annulation de portée, destination non valide, délai de chargement ou échec d'envoi partiel/total. Ceci est le résultat des demandes des clients et non une garantie de vidage confirmé par le serveur.


## Exemples

### Sélectionnez un coffre ou un cadavre avec votre vue et transférez-le dans votre sac à dos

```vb
# Sélectionnez un coffre ou un cadavre avec votre vue et transférez-le dans votre sac à dos
#
# Transfère tout le contenu direct d'un coffre, d'un sac ou d'un cadavre vers le conteneur
# spécifié. Le premier paramètre est toujours le délai en millisecondes. Si aucune source n'est
# spécifiée, une portée locale apparaît : sélectionnez le conteneur source. La destination par
# défaut est le sac à dos du personnage actuel.
#
# Integer : 1 si la source n'était pas vide et qu'une demande de transfert pouvait être envoyée
# pour chaque article direct sélectionné ; 0 sur source vide, annulation de portée, destination
# non valide, délai de chargement ou échec d'envoi partiel/total. Ceci est le résultat des
# demandes des clients et non une garantie de vidage confirmé par le serveur.

# Le seul paramètre delay=350 définit l'intervalle 350 ms. source est manquant, donc le réticule
# apparaît.
# Il manque également destination : le contenu va dans le sac à dos du personnage. Choisissez le
# conteneur/cadavre lui-même, pas seulement un élément à l'intérieur.
# sent reçoit 1 ou 0. La signification de 0 combine annulation, vide et échec ; Voir aussi le
# magazine pour plus de détails.

SUB LootSelected()
    UO.Print('Select a chest or corpse')
    VAR sent = UO.EmptyContainer(350)
    IF sent == 0 THEN
        UO.Print('Cancelled, empty, unavailable, or a transfer failed')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le seul paramètre delay=350 définit l'intervalle 350 ms. source est manquant, donc le réticule apparaît.
- Il manque également destination : le contenu va dans le sac à dos du personnage. Choisissez le conteneur/cadavre lui-même, pas seulement un élément à l'intérieur.
- sent reçoit 1 ou 0. La signification de 0 combine annulation, vide et échec ; Voir aussi le magazine pour plus de détails.

### Du célèbre coffre au sac à dos sans lunette

```vb
# Du célèbre coffre au sac à dos sans lunette
#
# Transfère tout le contenu direct d'un coffre, d'un sac ou d'un cadavre vers le conteneur
# spécifié. Le premier paramètre est toujours le délai en millisecondes. Si aucune source n'est
# spécifiée, une portée locale apparaît : sélectionnez le conteneur source. La destination par
# défaut est le sac à dos du personnage actuel.
#
# Integer : 1 si la source n'était pas vide et qu'une demande de transfert pouvait être envoyée
# pour chaque article direct sélectionné ; 0 sur source vide, annulation de portée, destination
# non valide, délai de chargement ou échec d'envoi partiel/total. Ceci est le résultat des
# demandes des clients et non une garantie de vidage confirmé par le serveur.

# delay=350; source est le vrai serial de la poitrine, remplacez le ID approximatif par le
# vôtre. La vue n'apparaît pas.
# Le troisième paramètre n'est pas spécifié, donc destination=backpack. Tous les types
# d’articles directs et les piles complètes sont inclus dans le report.
# Print affiche le résultat de la soumission du client, pas le nombre d'éléments ou la
# confirmation du serveur.

SUB EmptyKnownChest()
    VAR source = '0x40001234'
    VAR sent = UO.EmptyContainer(350, source)
    UO.Print('Client request result: ' + STR(sent))
END SUB
```

**Explication des paramètres et du déroulement:**

- delay=350; source est le vrai serial de la poitrine, remplacez le ID approximatif par le vôtre. La vue n'apparaît pas.
- Le troisième paramètre n'est pas spécifié, donc destination=backpack. Tous les types d’articles directs et les piles complètes sont inclus dans le report.
- Print affiche le résultat de la soumission du client, pas le nombre d'éléments ou la confirmation du serveur.

### Entre deux conteneurs sélectionnés

```vb
# Entre deux conteneurs sélectionnés
#
# Transfère tout le contenu direct d'un coffre, d'un sac ou d'un cadavre vers le conteneur
# spécifié. Le premier paramètre est toujours le délai en millisecondes. Si aucune source n'est
# spécifiée, une portée locale apparaît : sélectionnez le conteneur source. La destination par
# défaut est le sac à dos du personnage actuel.
#
# Integer : 1 si la source n'était pas vide et qu'une demande de transfert pouvait être envoyée
# pour chaque article direct sélectionné ; 0 sur source vide, annulation de portée, destination
# non valide, délai de chargement ou échec d'envoi partiel/total. Ceci est le résultat des
# demandes des clients et non une garantie de vidage confirmé par le serveur.

# AddObject avec un paramètre vous invite à sélectionner un objet et enregistre son nom. Les
# deux sélections sont effectuées successivement.
# À EmptyContainer delay=350 ; source=source_bag; destination=destination_bag. Le troisième
# paramètre spécifie un sac spécifique au lieu d'un sac à dos.
# Les noms doivent faire référence à des conteneurs différents. Le AddObject annulé supprime la
# signification précédente de son nom, de sorte que l'ancien sac n'est pas utilisé
# accidentellement.

SUB MoveBetweenBags()
    UO.Print('Select source')
    UO.AddObject('source_bag')
    UO.Print('Select destination')
    UO.AddObject('destination_bag')
    VAR sent = UO.EmptyContainer(350, 'source_bag', 'destination_bag')
    UO.Print('Client request result: ' + STR(sent))
END SUB
```

**Explication des paramètres et du déroulement:**

- AddObject avec un paramètre vous invite à sélectionner un objet et enregistre son nom. Les deux sélections sont effectuées successivement.
- À EmptyContainer delay=350 ; source=source_bag; destination=destination_bag. Le troisième paramètre spécifie un sac spécifique au lieu d'un sac à dos.
- Les noms doivent faire référence à des conteneurs différents. Le AddObject annulé supprime la signification précédente de son nom, de sorte que l'ancien sac n'est pas utilisé accidentellement.

### Du dernier conteneur ouvert à un coffre donné

```vb
# Du dernier conteneur ouvert à un coffre donné
#
# Transfère tout le contenu direct d'un coffre, d'un sac ou d'un cadavre vers le conteneur
# spécifié. Le premier paramètre est toujours le délai en millisecondes. Si aucune source n'est
# spécifiée, une portée locale apparaît : sélectionnez le conteneur source. La destination par
# défaut est le sac à dos du personnage actuel.
#
# Integer : 1 si la source n'était pas vide et qu'une demande de transfert pouvait être envoyée
# pour chaque article direct sélectionné ; 0 sur source vide, annulation de portée, destination
# non valide, délai de chargement ou échec d'envoi partiel/total. Ceci est le résultat des
# demandes des clients et non une garantie de vidage confirmé par le serveur.

# delay=500 - intervalle d'une demi-seconde. source=lastcontainer est le dernier conteneur
# ouvert par le serveur dans ce client.
# destination - ID explicite de votre poitrine ; remplacer l'exemple. lastcontainer et
# lastobject ont des significations différentes : le dernier conteneur ouvert et le dernier
# objet utilisé.
# Avant de commencer, assurez-vous que la dernière source que vous avez ouverte est celle dont
# vous avez besoin. Le carry n'ouvre pas ses sacs imbriqués de manière récursive.

SUB EmptyLastOpened()
    VAR destination = '0x40005678'
    UO.EmptyContainer(500, 'lastcontainer', destination)
END SUB
```

**Explication des paramètres et du déroulement:**

- delay=500 - intervalle d'une demi-seconde. source=lastcontainer est le dernier conteneur ouvert par le serveur dans ce client.
- destination - ID explicite de votre poitrine ; remplacer l'exemple. lastcontainer et lastobject ont des significations différentes : le dernier conteneur ouvert et le dernier objet utilisé.
- Avant de commencer, assurez-vous que la dernière source que vous avez ouverte est celle dont vous avez besoin. Le carry n'ouvre pas ses sacs imbriqués de manière récursive.

### Sélectionnez la source avec intention, précisez la destination à l'avance

```vb
# Sélectionnez la source avec intention, précisez la destination à l'avance
#
# Transfère tout le contenu direct d'un coffre, d'un sac ou d'un cadavre vers le conteneur
# spécifié. Le premier paramètre est toujours le délai en millisecondes. Si aucune source n'est
# spécifiée, une portée locale apparaît : sélectionnez le conteneur source. La destination par
# défaut est le sac à dos du personnage actuel.
#
# Integer : 1 si la source n'était pas vide et qu'une demande de transfert pouvait être envoyée
# pour chaque article direct sélectionné ; 0 sur source vide, annulation de portée, destination
# non valide, délai de chargement ou échec d'envoi partiel/total. Ceci est le résultat des
# demandes des clients et non une garantie de vidage confirmé par le serveur.

# delay=350; source=0 appelle spécifiquement le viseur, tout en conservant la possibilité de
# passer un troisième paramètre.
# destination=storage pointe vers un coffre précédemment enregistré. Une fois que vous avez
# sélectionné une source, le contenu y est transféré.
# Esc renvoie sent=0 sans report. Si storage est inconnu ou n'existe pas, un autre conteneur
# n'est pas automatiquement sélectionné.

SUB SelectSourceOnly()
    UO.AddObject('storage', '0x40005678')
    VAR sent = UO.EmptyContainer(350, 0, 'storage')
END SUB
```

**Explication des paramètres et du déroulement:**

- delay=350; source=0 appelle spécifiquement le viseur, tout en conservant la possibilité de passer un troisième paramètre.
- destination=storage pointe vers un coffre précédemment enregistré. Une fois que vous avez sélectionné une source, le contenu y est transféré.
- Esc renvoie sent=0 sans report. Si storage est inconnu ou n'existe pas, un autre conteneur n'est pas automatiquement sélectionné.

---

[ru](API-UO-EmptyContainer) · [en](API-UO-EmptyContainer-en) · [uk](API-UO-EmptyContainer-uk) · [de](API-UO-EmptyContainer-de) · [fr](API-UO-EmptyContainer-fr) · [it](API-UO-EmptyContainer-it) · [es](API-UO-EmptyContainer-es) · [zh-tw](API-UO-EmptyContainer-zh-tw) · [ja](API-UO-EmptyContainer-ja) · [ko](API-UO-EmptyContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
