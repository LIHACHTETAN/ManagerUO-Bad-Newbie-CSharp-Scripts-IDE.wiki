# RGB

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Regroupe trois composants de couleur dans un TColor entier compatible.

## Syntaxe exacte

```text
RGB(red:Integer, green:Integer, blue:Integer) -> Integer
```

## Paramètres

- `red` — Composant rouge 0..255 ; les sorties hors de portée sont limitées.
- `green` — Composant vert 0..255 ; les sorties hors de portée sont limitées.
- `blue` — Composant bleu 0..255 ; les sorties hors de portée sont limitées.

## Retour

Integer — red | green<<8 | blue<<16, c'est-à-dire 0x00BBGGRR. Il ne s'agit pas d'un index de palette UO hue ; ne le transmettez pas à la place de hue aux commandes qui attendent une palette.

## Comportement

- S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis.
- Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. BasicRgb

Regroupe trois composants de couleur dans un TColor entier compatible. S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis. Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

```csharp
private static int BasicRgb(int red, int green, int blue)
            => Math.Max(0, Math.Min(255, red))
                | (Math.Max(0, Math.Min(255, green)) << 8)
                | (Math.Max(0, Math.Min(255, blue)) << 16);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicRgb`.

Résultat de la commande externe : Integer - red | green<<8 | blue<<16, c'est-à-dire 0x00BBGGRR. Il ne s'agit pas d'un index de palette UO hue ; ne le transmettez pas à la place de hue aux commandes qui attendent une palette.


## Exemples

### Chiffre du carton rouge

```vb
# Chiffre du carton rouge
#
# Regroupe trois composants de couleur dans un TColor entier compatible.
#
# Integer — red | green<<8 | blue<<16, c'est-à-dire 0x00BBGGRR. Il ne s'agit pas d'un index de
# palette UO hue ; ne le transmettez pas à la place de hue aux commandes qui attendent une
# palette.

SUB Main()
    # red=255, green=0, blue=0. Le rouge est stocké dans l'octet de poids faible.
    # Résultat attendu : 255. result stocke le résultat de l'expression ; Print ne le montre que.

    # red=255, green=0, blue=0. Le rouge est stocké dans l'octet de poids faible.
    VAR result = RGB(255,0,0)
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- red=255, green=0, blue=0. Le rouge est stocké dans l'octet de poids faible.
- Résultat attendu : 255. result stocke le résultat de l'expression ; Print ne le montre que.

### Bleu en hex

```vb
# Bleu en hex
#
# Regroupe trois composants de couleur dans un TColor entier compatible.
#
# Integer — red | green<<8 | blue<<16, c'est-à-dire 0x00BBGGRR. Il ne s'agit pas d'un index de
# palette UO hue ; ne le transmettez pas à la place de hue aux commandes qui attendent une
# palette.

SUB Main()
    # Le bleu se trouve dans le plus haut des trois octets de couleur.
    # Résultat attendu : chaîne FF0000. result stocke le résultat de l'expression ; Print ne le
    # montre que.

    # Le bleu se trouve dans le plus haut des trois octets de couleur.
    VAR result = Hex(RGB(0,0,255))
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le bleu se trouve dans le plus haut des trois octets de couleur.
- Résultat attendu : chaîne FF0000. result stocke le résultat de l'expression ; Print ne le montre que.

### Limiter les composants invalides

```vb
# Limiter les composants invalides
#
# Regroupe trois composants de couleur dans un TColor entier compatible.
#
# Integer — red | green<<8 | blue<<16, c'est-à-dire 0x00BBGGRR. Il ne s'agit pas d'un index de
# palette UO hue ; ne le transmettez pas à la place de hue aux commandes qui attendent une
# palette.

SUB Main()
    # Le rouge est limité à 255, le vert à 0, le bleu reste 0.
    # Résultat attendu : 255. result stocke le résultat de l'expression ; Print ne le montre que.

    # Le rouge est limité à 255, le vert à 0, le bleu reste 0.
    VAR result = RGB(300,-10,0)
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le rouge est limité à 255, le vert à 0, le bleu reste 0.
- Résultat attendu : 255. result stocke le résultat de l'expression ; Print ne le montre que.

---

[ru](API-RGB) · [en](API-RGB-en) · [uk](API-RGB-uk) · [de](API-RGB-de) · [fr](API-RGB-fr) · [it](API-RGB-it) · [es](API-RGB-es) · [zh-tw](API-RGB-zh-tw) · [ja](API-RGB-ja) · [ko](API-RGB-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
