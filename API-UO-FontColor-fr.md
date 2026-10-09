# UO.FontColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Définit le hue du UO.UOAMessage local suivant de ce script. Ne change pas la couleur de la parole du personnage, ni le thème normal des UO.Print, InfoFindList ou IDE.

## Syntaxe exacte

```text
UO.FontColor(color:Any) -> Unit
```

## Paramètres

- `color` — Index numérique obligatoire hue 0..65535, par exemple 0x0044. Ce n'est pas RGB. Integer est stocké à l'intérieur et lorsque la sortie est convertie en ushort ; -1 ne signifie PAS réinitialisation et devient 65535. La valeur de départ du nouveau runtime est 0x03B2. Il n’y a pas de forme sans argument.

## Retour

Unit : aucun résultat, ancienne couleur ou signe de réussite. Pour rétablir votre paramètre ultérieurement, stockez le hue sélectionné dans une variable de script.

## Comportement

- Modifie uniquement state.FontColor, n'imprime pas de message et n'envoie pas de paquet réseau.
- Valable jusqu'au prochain FontColor dans le même runtime. Un autre script indépendant possède son propre état. UO.Print(text,color) définit directement la couleur et ne lit pas FontColor.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteLegacyManualAlias

FontColor stocke la valeur numérique dans state.FontColor ; UOAMessage le lit et transmet le texte à bridge.Print.

Le paramètre appartient au runtime actuel ; le résultat des deux commandes Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Print

La surcharge Print(color,msg) amène la couleur au bit 16 hue.

Il s'agit de la sortie locale du client, pas de la parole du serveur du personnage.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Print`.

#### 3. PrintClientMessage

Transmet le texte à la ligne de résultat/journal standard et duplique le message vers la sortie IDE.

La présence d'une entrée dans IDE ne vérifie pas en soi la couleur réelle du rendu.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PrintClientMessage`.

Pour un message sans changement d'état, vous pouvez utiliser UO.Print(text,color).


## Exemples

### Alerte stock en surbrillance

```vb
SUB Main()
    # Hue est utilisé par le UOAMessage suivant uniquement dans ce script.
    UO.FontColor(0x0021)
    VAR first = UO.FindList("0x0EED", "backpack")
    IF first = "" THEN
        UO.UOAMessage("No gold in the loaded backpack")
    ELSE
        UO.UOAMessage("Gold units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0021 — indice hue ; la teinte finale dépend des fichiers hues du client. Le message est visible localement ; ce n'est pas prononcé par le personnage.

### Procédure générale de notification des couleurs

```vb
SUB Main()
    Notice("Supplies checked", 0x0044)
    Notice("Restock needed", 0x0021)
END SUB

SUB Notice(text, hue)
    # hue - index de couleurs, text - message local, pas vocal sur le serveur.
    UO.FontColor(hue)
    UO.UOAMessage(text)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le Notice complet accepte le texte et le hue. Le dernier hue installé reste pour le prochain UOAMessage de ce runtime. Il n'y a pas de FontColor() intégré à lire ici.

### Revenir à une couleur de base connue

```vb
SUB Main()
    VAR baseHue = 0x03B2
    TRY
        UO.FontColor(0x0021)
        UO.UOAMessage("Check the route before moving")
    FINALLY
        # Il s'agit d'un paramètre de base donné et non d'une lecture de la couleur précédente.
        UO.FontColor(baseHue)
    END TRY
    UO.UOAMessage("Ready")
    UO.Print("Regular Print keeps its own color")
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x03B2 est la valeur initiale de FontColor du nouveau runtime. Finally renvoie exactement la base sélectionnée lors de l'achèvement normal/erreur gérée ; il ne restaure pas la valeur précédente inconnue.

---

[ru](API-UO-FontColor) · [en](API-UO-FontColor-en) · [uk](API-UO-FontColor-uk) · [de](API-UO-FontColor-de) · [fr](API-UO-FontColor-fr) · [it](API-UO-FontColor-it) · [es](API-UO-FontColor-es) · [zh-tw](API-UO-FontColor-zh-tw) · [ja](API-UO-FontColor-ja) · [ko](API-UO-FontColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
