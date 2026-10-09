# UO.UOAMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Imprime un message local sur ClassicUO avec hue défini sur UO.FontColor. Convient aux notifications de script concernant l'inventaire, l'état de l'itinéraire ou l'achèvement d'une étape.

## Syntaxe exacte

```text
UO.UOAMessage(text:Any) -> Unit
```

## Paramètres

- `text` — Texte obligatoire ; Any est converti en chaîne. Pour un message composé, utilisez les lignes et CStr(number). Il n'y a aucune option de destination ou de canal réseau ; une ligne vide n'indique pas le succès de l'opération.

## Retour

Unit : ne renvoie pas de texte, d'index de journal ou TRUE/FALSE. L'appel effectue une sortie locale ; Aucune confirmation d'affichage n'est renvoyée.

## Comportement

- Utilise le state.FontColor du runtime actuel, à l'origine 0x03B2. L'enregistrement passe par la zone de messages inférieure et le journal client, ainsi que par la sortie IDE.
- N'envoie pas de parole au serveur, ne provoque pas de fenêtre pop-up, n'envoie pas de message à un autre joueur. Le UO.Print régulier a sa propre couleur.
- Pour la couleur d'un message sans changer state.FontColor, vous pouvez utiliser UO.Print(text,color).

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

[ru](API-UO-UOAMessage) · [en](API-UO-UOAMessage-en) · [uk](API-UO-UOAMessage-uk) · [de](API-UO-UOAMessage-de) · [fr](API-UO-UOAMessage-fr) · [it](API-UO-UOAMessage-it) · [es](API-UO-UOAMessage-es) · [zh-tw](API-UO-UOAMessage-zh-tw) · [ja](API-UO-UOAMessage-ja) · [ko](API-UO-UOAMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
