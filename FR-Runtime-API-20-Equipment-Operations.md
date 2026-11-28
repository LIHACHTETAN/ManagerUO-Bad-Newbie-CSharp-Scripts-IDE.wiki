[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API - Opérations sur l'équipement

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-dress"></a>
### [UO.Dress](FR-UO-Topic-character#uo-dress)

[Personnage](FR-UO-Topic-character)

Restaure un ensemble de vêtements nommé précédemment enregistré.


<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](FR-UO-Topic-character#uo-dresssavedset)

[Personnage](FR-UO-Topic-character)

Restaure un ensemble de vêtements enregistré en appelant UO.SetDress() sans nom.


<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](FR-UO-Topic-character#uo-dressspeed)

[Personnage](FR-UO-Topic-character)

Lit ou définit la pause entre les opérations d'habillage/déshabillage dans l'exécution en cours. Permet d'éviter d'envoyer une série d'actions trop rapidement pour les règles du serveur.


<a id="api-uo-equip"></a>
### [UO.Equip](FR-UO-Topic-character#uo-equip)

[Personnage](FR-UO-Topic-character)

Équipe l'élément sélectionné au calque spécifié de votre personnage.


<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](FR-UO-Topic-character#uo-equipdressset)

[Personnage](FR-UO-Topic-character)

Autre nom DressSavedSet : restaure le même ensemble de vêtements sans nom.


<a id="api-uo-equipitems"></a>
### [UO.EquipItems](FR-UO-Topic-character#uo-equipitems)

[Personnage](FR-UO-Topic-character)

Équipez-vous d'un objet ou d'un ensemble d'objets. La couche de chaque article est déterminée par ses données portables, de sorte que l'article peut être enfilé à partir d'un sac à dos.


<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](FR-UO-Topic-character#uo-equiplastweapon)

[Personnage](FR-UO-Topic-character)

Demande le rééquipement des derniers éléments enregistrés de droite et de gauche.


<a id="api-uo-equipt"></a>
### [UO.EquipT](FR-UO-Topic-character#uo-equipt)

[Personnage](FR-UO-Topic-character)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](FR-UO-Topic-character-Part-2#uo-getequipment)

[Personnage](FR-UO-Topic-character)

Lit la liste des équipements sur les couches d'objets non nulles.


<a id="api-uo-getlayer"></a>
### [UO.GetLayer](FR-UO-Topic-items#uo-getlayer)

[Objets](FR-UO-Topic-items)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](FR-UO-Topic-world-geometry#uo-getlayercount)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Compte les enregistrements de géométrie non terrestre dans une cellule.


<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](FR-UO-Topic-character-Part-2#uo-getplayerstatustext)

[Personnage](FR-UO-Topic-character)

Génère un court texte du nom et de la santé de l'objet.


<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](FR-UO-Topic-world-geometry#uo-gettilelayer)

[Monde et géométrie](FR-UO-Topic-world-geometry)

Lit le numéro de couche d'équipement à partir de l'entrée de données de tuile.


<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](FR-UO-Topic-character-Part-4#uo-objatlayer)

[Personnage](FR-UO-Topic-character)

Trouve un élément sur la couche spécifiée de l'équipement de votre propre personnage.


<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](FR-UO-Topic-character-Part-4#uo-objatlayerex)

Lit un élément/conteneur dans le calque spécifié pour le caractère chargé spécifié.

Renvoie le numéro de série (ID) de l'élément équipé dans la couche spécifiée du mobile donné.

<a id="api-uo-setdress"></a>
### [UO.SetDress](FR-UO-Topic-character-Part-4#uo-setdress)

[Personnage](FR-UO-Topic-character)

Se souvient des vêtements et armures actuellement portés pour une restauration ultérieure.


<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](FR-UO-Topic-character-Part-4#uo-setdressspeed)

[Personnage](FR-UO-Topic-character)

Définit une pause entre les demandes de changement de vêtements.


<a id="api-uo-undress"></a>
### [UO.Undress](FR-UO-Topic-character-Part-5#uo-undress)

[Personnage](FR-UO-Topic-character)

Supprime les vêtements et les armures des calques 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Les mains, les cheveux, la barbe, le sac à dos, la monture et la banque ne sont pas concernés.


<a id="api-uo-unequip"></a>
### [UO.Unequip](FR-UO-Topic-character-Part-5#uo-unequip)

[Personnage](FR-UO-Topic-character)

Supprime son objet du calque spécifié dans son propre sac à dos.


<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](FR-UO-Topic-character-Part-5#uo-unequipitems)

[Personnage](FR-UO-Topic-character)

Prend les objets personnels répertoriés dans le sac à dos. ID de l'élément de quelqu'un d'autre ne supprime pas votre élément du même calque.


<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](FR-UO-Topic-character-Part-5#uo-unsetdress)

[Personnage](FR-UO-Topic-character)

Supprime une entrée pour un ensemble de vêtements nommé sans supprimer les éléments.


<a id="api-uo-wearitem"></a>
### [UO.WearItem](FR-UO-Topic-character-Part-5#uo-wearitem)

[Personnage](FR-UO-Topic-character)

Équipe l'élément sélectionné sur la couche numérique de votre personnage.
