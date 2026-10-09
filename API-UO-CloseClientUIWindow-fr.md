# UO.CloseClientUIWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ferme la fenêtre client locale du type spécifié pour un objet spécifique. Par exemple, vous pouvez supprimer la poupée de papier du personnage, son statut ou la fenêtre du sac à dos. La commande ne ferme pas le client du jeu et ne répond pas aux boutons du serveur gump.

## Syntaxe exacte

```text
UO.CloseClientUIWindow(UIWindowType:Any, ID:Any) -> Unit
```

## Paramètres

- `UIWindowType` — Code fenêtre numérique obligatoire : 0 - paperdoll (équipement), 1 - statut du caractère, 2 - profil, 3 - conteneur. Il s'agit d'une liste distincte de quatre codes, non graphic/type du corps et non ID du serveur gump. Les autres numéros ne trouvent pas la fenêtre.
- `ID` — Serial de l'objet auquel appartient la fenêtre : self/serial du caractère pour les types 0..2, backpack/serial du conteneur pour le type 3. Accepte un nombre, une chaîne hex ou un alias d'objet résoluble. Ce n'est pas le numéro de fenêtre dans la liste InfoGumps. L'alias de l'objet inconnu est converti en 0.

## Retour

Unit - aucune valeur. L'appel est écrit sur une ligne distincte, sans VAR result = et sans IF UO.CloseClientUIWindow(...). S’il n’y a pas de fenêtre ouverte appropriée, rien ne se passe ; la commande ne renvoie pas TRUE/FALSE.

## Comportement

- Les deux paramètres sont obligatoires. La classe de fenêtre et LocalSerial sont comparées. Appeler avec (3, self) ne signifie pas un sac à dos : le sac à dos nécessite backpack.
- Le contournement concerne les fenêtres ouvertes de ce type qui n'ont pas encore été détruites/serial ; toutes les fenêtres correspondantes sont fermées sur le fil de jeu. Les fenêtres restantes restent ouvertes.
- L'interface se ferme, les éléments ne sont pas supprimés du conteneur et le personnage ne disparaît pas du monde. On peut le répéter sans risque : si la fenêtre est déjà fermée, il n'y a pas de correspondance.
- Pour les boîtes de dialogue du serveur, étudiez [UO.CloseSimpleGump](API-UO-CloseSimpleGump-fr) et [UO.NumGumpButton](API-UO-NumGumpButton-fr) ; Les codes 0..3 de cette commande ne s'y appliquent pas.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteClientApiCompatibility

Convertit le code de la fenêtre et serial, appelle bridge.CloseClientWindow.

Renvoie Unit, qu'il existe ou non une fenêtre.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CloseClientWindow

Dans le flux du jeu, sélectionne PaperDollGump, StatusGumpBase, ProfileGump ou ContainerGump avec le même LocalSerial.

Pour chaque match, appelez Dispose ; le code non pris en charge ne correspond à aucune fenêtre.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseClientWindow`.

Aucun retour interne ni nombre de fenêtres fermées ne résulte de l'appel BASIC.


## Exemples

### Range ta poupée en papier

```vb
SUB Main()
    # 0 - paperdoll, self - serial de votre personnage.
    UO.CloseClientUIWindow(0, self)
END SUB
```

**Explication des paramètres et du déroulement:**

- Seule la fenêtre de l'équipement de votre personnage se ferme ; son statut, son profil et son sac à dos restent des fenêtres séparées.

### Fermez la fenêtre du sac à dos après avoir travaillé avec des objets

```vb
SUB Main()
    IF UO.Connected() AndAlso UO.Exists(backpack) THEN
        # 3 - conteneur. Nous transférons ID du sac à dos, pas ID du personnage.
        UO.CloseClientUIWindow(3, backpack)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Si le sac à dos n’a pas été ouvert, l’action ne changera rien. Cette commande ne déplace pas les éléments et ne renvoie aucun résultat.

### Supprimer le statut et le profil du personnage sélectionné

```vb
SUB CloseMobilePanels(id)
    IF id = 0 OrElse NOT UO.Exists(id) THEN
        RETURN
    END IF
    # Même serial, mais différents types de fenêtres.
    UO.CloseClientUIWindow(1, id)
    UO.CloseClientUIWindow(2, id)
END SUB

SUB Main()
    # Tout d’abord, sélectionnez un personnage avec le target habituel dans le jeu.
    VAR selected = ASC(UO.GetSerial("lasttarget"), 0)
    CloseMobilePanels(selected)
END SUB
```

**Explication des paramètres et du déroulement:**

- 1 - statut, 2 - profil. id - serial du mobile sélectionné. ASC(text,0) analyse ici la chaîne serial en un nombre avec un 0 de rechange. La procédure utilisateur ne promet rien sur la présence d'une fenêtre ; les deux appels ont Unit.

---

[ru](API-UO-CloseClientUIWindow) · [en](API-UO-CloseClientUIWindow-en) · [uk](API-UO-CloseClientUIWindow-uk) · [de](API-UO-CloseClientUIWindow-de) · [fr](API-UO-CloseClientUIWindow-fr) · [it](API-UO-CloseClientUIWindow-it) · [es](API-UO-CloseClientUIWindow-es) · [zh-tw](API-UO-CloseClientUIWindow-zh-tw) · [ja](API-UO-CloseClientUIWindow-ja) · [ko](API-UO-CloseClientUIWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
