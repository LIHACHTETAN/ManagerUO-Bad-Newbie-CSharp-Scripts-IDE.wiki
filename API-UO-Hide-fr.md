# UO.Hide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime un élément chargé ou un autre personnage de l'écran ClassicUO. Aide à supprimer les objets interférents ; fonctionne avec des objets à l'intérieur des conteneurs et du commerce, des objets équipés sur paperdoll et dans ses petits emplacements d'équipement.

## Syntaxe exacte

```text
UO.Hide() -> Unit
UO.Hide(serial:Any) -> Unit
```

## Paramètres

- `serial` — Numérique serial ou sa chaîne hex/décimale. Ce n'est pas type. Pour un objet nommé, obtenez d'abord la chaîne numérique via GetSerial(name). Sans argument, une cible locale apparaît.

## Retour

Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type, quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

## Comportement

- Hide() ouvre une vue locale et rend immédiatement le contrôle au script. Cliquez sur l'élément sur paperdoll, sur un élément dans un conteneur ouvert ou sur un objet dans le monde. Escape annule la sélection.
- Hide(serial) agit immédiatement sur un objet chargé connu. Transmettez serial d'une pile/un élément spécifique plutôt que graphic/type. La pile sélectionnée est entièrement masquée, quel que soit Amount.
- L'article reste dans le conteneur : la quantité, le propriétaire, le contenu et l'état du serveur ne changent pas. FindType/GetContent peut toujours le trouver. Le masquage n'est pas un filtre de recherche, un report, une suppression, une compétence Hiding ou une invisibilité du serveur.
- Le conteneur normal, la fenêtre d'échange et la grille de butin ne dessinent pas l'objet caché et n'acceptent pas les clics/glisser dessus. L'indicateur persiste lorsque la fenêtre est reconstruite et rouverte alors que le même objet chargé est en cours d'utilisation.
- L'objet équipé disparaît de paperdoll, du petit emplacement et de l'image du personnage. Il reste équipé : le layer, l'armure et l'état sur le serveur ne changent pas. La robe cachée ne chevauche plus les sous-vêtements. L'image du personnage dans le gestionnaire est mise à jour en utilisant le même indicateur ; la liste des équipements actuels reste disponible.
- Hide ne cache pas son propre caractère, terrestre et statique. Le serial, inexistant, donne un message. Masquer le sac lui-même ne ferme pas la fenêtre de contenu déjà ouverte et ne masque pas automatiquement chaque élément inclus.
- Il n'y a pas de commande distincte Unhide dans le API actuel. Le masquage appartient à l'instance d'objet chargée : la supprimer du monde client et la charger à nouveau (par exemple, lors de la reconnexion) réinitialise l'indicateur. Le simple fait de fermer/ouvrir un coffre ne constitue pas un moyen garanti de retourner un article.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. Hide

Appelle RequestInteractiveHideTarget sans argument ; avec serial appelle ClientHide.

Renvoie Unit. La commande n'appelle pas la compétence Hiding.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Hide`.

#### 2. ClientHide

Sur le fil du jeu, vérifie l'existence de l'objet et l'interdiction de self.

Définit IsLocallyHiddenByScript ; l'objet reste dans World.Items/World.Mobiles.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. RequestInteractiveHideTarget

Crée un réticule local avec un gestionnaire de sélection.

Après sélection, vérifie l'objet et définit le même indicateur ; l'appel lui-même ne bloque pas le script.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequestInteractiveHideTarget`.

#### 4. Contains

La fenêtre du conteneur lit le drapeau de l'objet actuel lors de la vérification d'un clic de souris.

L'élément masqué n'est pas sélectionné. Les gestionnaires individuels rejettent également les double-click tardifs et les capturent.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 5. AddToRenderLists

Vérifie le masquage local avant de générer des commandes de dessin.

Lorsqu'il est masqué, renvoie false ; World Clipping AllowedToDraw n’est pas utilisé comme filtre de conteneur.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

#### 6. Contains

L'élément de la grille de butin vérifie le même drapeau et l'existence de l'élément.

Un objet masqué ou supprimé n'accepte pas les clics ; AddToRenderLists utilise la même vérification pour le rendu.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Gumps/GridLootGump.cs`; функция `Contains`.

#### 7. HideLocally

Définit un drapeau local et demande une mise à jour à paperdoll du propriétaire de l'objet équipé.

L'élément masqué n'est plus sélectionné par la souris. Les données de l'équipement et du serveur ne changent pas.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `HideLocally`.

#### 8. AddToRenderLists

L'image de l'objet équipé vérifie un drapeau local avant de dessiner et de manipuler la souris.

L'élément masqué n'est pas dessiné, sélectionné ou déplacé ; la petite fente utilise le même chèque.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/PaperDollInteractable.cs`; функция `AddToRenderLists`.

#### 9. IsCovered

Détermine quels vêtements chevauchent les couches inférieures.

Un élément masqué localement n’est pas considéré comme occultant. FindItemByLayer renvoie toujours l'équipement réellement équipé.

Исходник проекта: `src/ClassicUO.Client/Game/GameObjects/Views/MobileView.cs`; функция `IsCovered`.

Windows ne conserve pas de liste obsolète distincte de serial masqués. L'indicateur est lu à partir de l'objet à chaque accès.


## Exemples

### Cacher un objet dans un coffre ouvert

```vb
# Cacher un objet dans un coffre ouvert
#
# Supprime un élément chargé ou un autre personnage de l'écran ClassicUO. Aide à éliminer le désordre
# objet; fonctionne avec des objets à l'intérieur de conteneurs et du commerce, des objets équipés sur paperdoll et dans
# ses emplacements pour petits équipements.
#
# Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type,
# Quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

SUB Main()
    # Il n'y a pas de paramètres. Après avoir cliqué, seul l'élément sélectionné disparaît ; contenu du coffre sur le serveur
    # ne change pas.

    # Ouvrez le coffre, puis ciblez une pile qui gêne.
    # L'appel n'attend pas un clic : les lignes suivantes sont exécutées immédiatement.
    UO.Hide()
    UO.Print("Select an item to hide locally")
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas de paramètres. Après avoir cliqué, seul l'élément sélectionné disparaît ; Le contenu du coffre sur le serveur ne change pas.

### Cacher une pile trouvée dans un sac à dos

```vb
# Cacher une pile trouvée dans un sac à dos
#
# Supprime un élément chargé ou un autre personnage de l'écran ClassicUO. Aide à éliminer le désordre
# objet; fonctionne avec des objets à l'intérieur de conteneurs et du commerce, des objets équipés sur paperdoll et dans
# ses emplacements pour petits équipements.
#
# Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type,
# Quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

SUB Main()
    # Hide obtient ID du résultat de la recherche, et non 0x0EED. S'il n'y a aucun résultat, l'appel n'est pas exécuté.
    # Unit de Hide ne peut pas être comparé à true/false.

    # 0x0EED - graphic or ; -1 - n'importe quelle couleur ; backpack - zone de recherche.
    # FindType renvoie serial sous forme de chaîne ; une chaîne vide signifie « introuvable ».
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item = "" THEN
        UO.Print("No loaded matching item")
        RETURN
    END IF
    UO.Hide(item)
    # Il s’agit d’un affichage local : la quantité d’or n’a pas diminué.
    UO.Print("Stack amount: " + CStr(UO.GetQuantity(item)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Hide obtient ID du résultat de la recherche, et non 0x0EED. S'il n'y a aucun résultat, l'appel n'est pas exécuté. Unit de Hide ne peut pas être comparé à true/false.

### Masquer un élément spécifique d'un objet enregistré

```vb
# Masquer un élément spécifique d'un objet enregistré
#
# Supprime un élément chargé ou un autre personnage de l'écran ClassicUO. Aide à éliminer le désordre
# objet; fonctionne avec des objets à l'intérieur de conteneurs et du commerce, des objets équipés sur paperdoll et dans
# ses emplacements pour petits équipements.
#
# Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type,
# Quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

SUB Main()
    # L'objet nommé est d'abord résolu via GetSerial. La vérification de Exists signifie la présence dans
    # mémoire plutôt que de dissimulation ou de transférabilité réussie.

    # Avant de commencer, enregistrez l'objet sous le nom decoration à AddObject.
    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # GetSerial donne la chaîne numérique hex. Hide l'accepte comme serial.
        UO.Hide(item)
    ELSE
        UO.Print("Select a loaded object other than self")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L'objet nommé est d'abord résolu via GetSerial. La vérification de Exists signifie la présence en mémoire, un masquage non réussi ou une disponibilité pour la migration.

### Retirez la robe de l'image et laissez-la en place.

```vb
# Retirez la robe de l'image et laissez-la en place.
#
# Supprime un élément chargé ou un autre personnage de l'écran ClassicUO. Aide à éliminer le désordre
# objet; fonctionne avec des objets à l'intérieur de conteneurs et du commerce, des objets équipés sur paperdoll et dans
# ses emplacements pour petits équipements.
#
# Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type,
# Quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

SUB Main()
    # 22 est le numéro de couche, et non serial ou type. D'abord ObjAtLayer obtient serial, puis Hide se cache
    # image de cette chose exacte. L'enlèvement et le transfert de l'article ne sont pas effectués ; réouverture
    # paperdoll n'annule pas le masquage.

    # 22 (0x16) - couche Robe pour votre personnage.
    # ObjAtLayer renvoie serial de l'élément équipé ou 0 si le calque est vide.
    VAR robe = UO.ObjAtLayer(22)
    IF robe = 0 THEN
        UO.Print("No robe equipped")
        RETURN
    END IF
    # Hide reçoit des objets ID. Le personnage lui-même et son équipement ne changent pas sur le serveur.
    UO.Hide(robe)
    # Sur paperdoll, vous pouvez désormais voir les sous-vêtements. La robe reste dans la couche 22.
END SUB
```

**Explication des paramètres et du déroulement:**

- 22 est le numéro de couche, et non serial ou type. ObjAtLayer reçoit d'abord serial, puis Hide cache l'image de cette chose particulière. L'enlèvement et le transfert de l'article ne sont pas effectués ; la réouverture de paperdoll ne l'affiche pas.

---

[ru](API-UO-Hide) · [en](API-UO-Hide-en) · [uk](API-UO-Hide-uk) · [de](API-UO-Hide-de) · [fr](API-UO-Hide-fr) · [it](API-UO-Hide-it) · [es](API-UO-Hide-es) · [zh-tw](API-UO-Hide-zh-tw) · [ja](API-UO-Hide-ja) · [ko](API-UO-Hide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
