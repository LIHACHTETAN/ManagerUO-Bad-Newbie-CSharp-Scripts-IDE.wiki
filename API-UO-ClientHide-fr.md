# UO.ClientHide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Masque par serial un objet chargé ou un autre personnage uniquement dans l'affichage ClassicUO, y compris les conteneurs, paperdoll et les objets équipés.

## Syntaxe exacte

```text
UO.ClientHide(ObjID:Any) -> Any
```

## Paramètres

- `ObjID` — Serial de l'objet chargé spécifique : Integer ou hex/chaîne décimale. Ce n'est pas graphic/type. Pour le nom enregistré, utilisez GetSerial(name). Le paramètre est obligatoire ; la vue n'apparaît pas.

## Retour

Integer 1 après l'envoi de la commande bridge. Le résultat historique ne confirme pas la présence de l'objet : même pour un serial ou self inconnu, bridge génère un échec et runtime renvoie 1. N'utilisez pas cette valeur comme test de masquage réussi. Les métadonnées de compatibilité répertorient Any.

## Comportement

- Exactement un argument est requis. Pour la sélection avec la souris, utilisez UO.Hide().
- Hide(serial) agit immédiatement sur un objet chargé connu. Transmettez serial d'une pile/un élément spécifique plutôt que graphic/type. La pile sélectionnée est entièrement masquée, quel que soit Amount.
- L'article reste dans le conteneur : la quantité, le propriétaire, le contenu et l'état du serveur ne changent pas. FindType/GetContent peut toujours le trouver. Le masquage n'est pas un filtre de recherche, un report, une suppression, une compétence Hiding ou une invisibilité du serveur.
- Le conteneur normal, la fenêtre d'échange et la grille de butin ne dessinent pas l'objet caché et n'acceptent pas les clics/glisser dessus. L'indicateur persiste lorsque la fenêtre est reconstruite et rouverte alors que le même objet chargé est en cours d'utilisation.
- L'objet équipé disparaît de paperdoll, du petit emplacement et de l'image du personnage. Il reste équipé : le layer, l'armure et l'état sur le serveur ne changent pas. La robe cachée ne chevauche plus les sous-vêtements. L'image du personnage dans le gestionnaire est mise à jour en utilisant le même indicateur ; la liste des équipements actuels reste disponible.
- Hide ne cache pas son propre caractère, terrestre et statique. Le serial, inexistant, donne un message. Masquer le sac lui-même ne ferme pas la fenêtre de contenu déjà ouverte et ne masque pas automatiquement chaque élément inclus.
- Il n'y a pas de commande distincte Unhide dans le API actuel. Le masquage appartient à l'instance d'objet chargée : la supprimer du monde client et la charger à nouveau (par exemple, lors de la reconnexion) réinitialise l'indicateur. Le simple fait de fermer/ouvrir un coffre ne constitue pas un moyen garanti de retourner un article.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteClientApiCompatibility

La branche clienthide convertit ObjID et appelle bridge.ClientHide.

Après avoir transmis la demande, renvoie Integer 1 quel que soit l'échec de bridge ; Ce n’est pas la confirmation d’une dissimulation.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClientHide

Vérifie l'objet chargé et interdit de cacher votre propre personnage.

Définit un indicateur local pour un objet correspondant ; Les données de l'article restent dans le monde du client.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. Contains

Vérifie le drapeau lors de la sélection d'un élément avec la souris.

L'élément masqué n'intercepte pas les clics à l'intérieur du conteneur.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 4. AddToRenderLists

Lit le drapeau avant de dessiner l'élément.

L'élément masqué n'est pas ajouté aux commandes de dessin.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

L'action observée est la même que Hide(serial), mais le contrat de valeur de retour est différent : Hide renvoie Unit, ClientHide renvoie Integer 1 après l'envoi de la demande.


## Exemples

### Masquer l'élément par ID connu

```vb
# Masquer l'élément par ID connu
#
# Masque par serial un objet chargé ou un autre personnage uniquement dans l'affichage
# ClassicUO, y compris les conteneurs, paperdoll et les objets équipés.
#
# Integer 1 après l'envoi de la commande bridge. Le résultat historique ne confirme pas la
# présence de l'objet : même pour un serial ou self inconnu, bridge génère un échec et runtime
# renvoie 1. N'utilisez pas cette valeur comme test de masquage réussi. Les métadonnées de
# compatibilité répertorient Any.

SUB Main()
    # ObjID est un élément spécifique, pas son type. Il disparaît de l'écran et reste dans son
    # contenant.

    # Remplacez 0x40001234 par le serial réel de l'élément chargé.
    VAR item = 0x40001234
    IF UO.Exists(item) THEN
        UO.ClientHide(item)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjID est un élément spécifique, pas son type. Il disparaît de l'écran et reste dans son contenant.

### Masquer la pile trouvée

```vb
# Masquer la pile trouvée
#
# Masque par serial un objet chargé ou un autre personnage uniquement dans l'affichage
# ClassicUO, y compris les conteneurs, paperdoll et les objets équipés.
#
# Integer 1 après l'envoi de la commande bridge. Le résultat historique ne confirme pas la
# présence de l'objet : même pour un serial ou self inconnu, bridge génère un échec et runtime
# renvoie 1. N'utilisez pas cette valeur comme test de masquage réussi. Les métadonnées de
# compatibilité répertorient Any.

SUB Main()
    # FindType recherche des graphic 0x0EED de n'importe quelle couleur dans backpack. Le serial
    # renvoyé est transféré vers ClientHide ; la pile entière est entièrement masquée.

    # FindType recherche des graphic 0x0EED de n'importe quelle couleur dans backpack. Le serial renvoyé est transféré vers ClientHide ; la pile entière est entièrement masquée.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.ClientHide(item)
        UO.Print("Amount is still: " + CStr(UO.GetQuantity(item)))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- FindType recherche des graphic 0x0EED de n'importe quelle couleur dans backpack. Le serial renvoyé est transféré vers ClientHide ; la pile entière est entièrement masquée.

### Utiliser un objet nommé

```vb
# Utiliser un objet nommé
#
# Masque par serial un objet chargé ou un autre personnage uniquement dans l'affichage
# ClassicUO, y compris les conteneurs, paperdoll et les objets équipés.
#
# Integer 1 après l'envoi de la commande bridge. Le résultat historique ne confirme pas la
# présence de l'objet : même pour un serial ou self inconnu, bridge génère un échec et runtime
# renvoie 1. N'utilisez pas cette valeur comme test de masquage réussi. Les métadonnées de
# compatibilité répertorient Any.

SUB Main()
    # GetSerial résout le nom decoration précédemment enregistré. L'article doit d'abord être
    # chargé, par exemple en ouvrant son conteneur.

    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # On ne vérifie pas ClientHide(...) = 1 : ce n'est pas une confirmation de l'action.
        UO.ClientHide(item)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- GetSerial résout le nom decoration précédemment enregistré. L'article doit d'abord être chargé, par exemple en ouvrant son conteneur.

---

[ru](API-UO-ClientHide) · [en](API-UO-ClientHide-en) · [uk](API-UO-ClientHide-uk) · [de](API-UO-ClientHide-de) · [fr](API-UO-ClientHide-fr) · [it](API-UO-ClientHide-it) · [es](API-UO-ClientHide-es) · [zh-tw](API-UO-ClientHide-zh-tw) · [ja](API-UO-ClientHide-ja) · [ko](API-UO-ClientHide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
