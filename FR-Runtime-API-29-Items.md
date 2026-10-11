[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Runtime API - Articles

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-addtype"></a>
### [UO.AddType](FR-API-UO-AddType)

[Objets](FR-UO-Topic-items)

La liste des types se trouve dans l'onglet Types d'objet.

<a id="api-uo-count"></a>
### [UO.Count](FR-API-UO-Count)

[Rechercher](FR-UO-Topic-search)

Recherche les éléments de type ObjType dans le sac à dos du personnage (niveau supérieur uniquement, pas de sous-conteneurs) et renvoie le nombre total, piles comprises ( FindFullQuantity ).

<a id="api-uo-countex"></a>
### [UO.CountEx](FR-API-UO-CountEx)

[Rechercher](FR-UO-Topic-search)

Recherche les éléments de type ObjType et de couleur Color dans le conteneur spécifié (niveau supérieur uniquement, pas de sous-conteneurs) et renvoie le nombre total, y compris les piles ( FindFullQuantity ).

<a id="api-uo-countground"></a>
### [UO.CountGround](FR-API-UO-CountGround)

[Rechercher](FR-UO-Topic-search)

Recherche les éléments de type ObjType au sol et renvoie le nombre total, y compris les piles ( FindFullQuantity ).

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](FR-API-UO-DeleteObject)

[Objets](FR-UO-Topic-items)

Supprime le nom de l'objet stocké de la table d'exécution. Ne supprime pas l'objet du monde du jeu. S'il n'y a pas de nom, il le signale.

<a id="api-uo-dragitem"></a>
### [UO.DragItem](FR-API-UO-DragItem)

[Objets](FR-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](FR-API-UO-EUO2Type)

[Conversion et compatibilité](FR-UO-Topic-conversion-compatibility)

Décode l'entrée de lettre EasyUO en un identifiant numérique. Les deux commandes utilisent DecodeEasyUoId ; le résultat est int, pas une chaîne hexadécimale.

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](FR-API-UO-GetFoundItems)

[Rechercher](FR-UO-Topic-search)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](FR-API-UO-GetSerial)

[Objets](FR-UO-Topic-items)

Renvoie le paramètre objet (par défaut - le personnage du joueur) - série.

<a id="api-uo-gettype"></a>
### [UO.GetType](FR-API-UO-GetType)

[Objets](FR-UO-Topic-items)

Renvoie le type d'art (art ID) de l'objet avec l'ObjID spécifié.

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](FR-API-UO-GetWordCount)

[Fichiers / JSON / Données](FR-UO-Topic-files-json-data)

Renvoie le nombre de parties non vides d'une chaîne. Sans délimiteur, les délimiteurs sont des espaces ; une chaîne non vide explicitement spécifiée est utilisée comme délimiteur exact.

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](FR-API-UO-IsObjectExists)

[Objets](FR-UO-Topic-items)

Renvoie true si l'objet avec le ID spécifié existe dans le cache d'objets local, sinon false .

<a id="api-uo-lastobject"></a>
### [UO.LastObject](FR-API-UO-LastObject)

[Objets](FR-UO-Topic-items)

Renvoie le numéro de série (ID) du dernier objet utilisé via UseObject, UseType ou des méthodes similaires.

<a id="api-uo-linecount"></a>
### [UO.LineCount](FR-API-UO-LineCount)

[Journal](FR-UO-Topic-journal)

Renvoie le nombre de correspondances trouvées par le dernier appel à InJournal ou InJournalBetweenTimes .

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](FR-API-UO-LineMsgType)

[Journal](FR-UO-Topic-journal)

Renvoie le type de message de la dernière entrée de journal trouvée.

<a id="api-uo-linetype"></a>
### [UO.LineType](FR-API-UO-LineType)

[Journal](FR-UO-Topic-journal)

Renvoie le code de type de la dernière entrée de journal trouvée.

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](FR-API-UO-MakeFakeItem)

[Objets](FR-UO-Topic-items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, C# allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](FR-API-UO-ReceiveObjectName)

[Objets](FR-UO-Topic-items)

Envoie un simple clic sur un objet pour demander un nom. Si un délai d'attente est spécifié, attend qu'un nom non vide apparaisse jusqu'à cette période, en vérifiant au moins 25 ms ; délai d'attente en millisecondes. Sans le deuxième argument, il n’y a pas de longue attente. La commande ne renvoie rien ; lisez le nom avec GetName.

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](FR-API-UO-SetBadObject)

[Rechercher](FR-UO-Topic-search)

Marque les objets du type et de la couleur donnés comme infranchissables dans le rayon spécifié pour le système de recherche de chemin.
