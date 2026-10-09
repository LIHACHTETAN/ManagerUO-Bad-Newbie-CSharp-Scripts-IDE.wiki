# UO.GetStaticArt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Obtient une image d'un Graphic à partir des fichiers graphiques installés Ultima Online et la renvoie en mémoire au format BMP. Utile pour vérifier vos ressources de jeu, la taille des icônes, lire la couleur des pixels et comparer les versions colorées d'un élément. La commande elle-même n'ouvre pas de fenêtre, n'enregistre pas de fichier et ne recherche pas d'éléments dans le monde.

## Syntaxe exacte

```text
UO.GetStaticArt(ObjType:Any, Hue:Any) -> Any
```

## Paramètres

- `ObjType` — Obligatoire Graphic/type de la section static art : entier 0..65535, chaîne avec le même numéro ou nom stocké AddType. Par exemple, 0x0EED est l’art d’une pile d’or. Il ne s'agit pas du serial de l'élément, ni de la coordonnée map/tile, ni du numéro d'animation du corps. Pour obtenir l'illustration d'un élément chargé, transmettez UO.GetType(item), où item est son serial. Lorsque le numérique type est hors plage, un tableau vide est obtenu ; un nom de chaîne inconnu provoque une erreur de conversion.
- `Hue` — Valeur de couleur entière obligatoire : 0 — couleurs originales de l'art ; une valeur positive est hue provenant des fichiers clients. Les chaînes numériques sont acceptables, y compris le résultat UO.GetColor(item). La valeur est limitée à la plage 0..65535 : le négatif se transforme en 0, trop grand - en 65535. Ici, -1 ne signifie AUCUNE couleur. L'art du drapeau PartialHue utilise une coloration partielle ; pour d'autres - complet. Le résultat d'un hue particulier dépend de la table des couleurs chargée.

## Retour

Array est un tableau unidimensionnel Integer, chaque élément 0..255 représente un octet du fichier BMP complet, en commençant par l'en-tête. Indexation avec 0. Ce n'est pas Boolean, ni ID, ni un chemin, ni un objet Bitmap, ni une matrice de couleurs RGB. Un tableau vide signifie que le numérique type n'est pas valide, que l'illustration est manquante ou que les fichiers de jeu requis ne sont pas chargés. Vérifiez GetArrayLength avant de lire le titre ; un tableau vide n'est pas égal au nombre 0.

## Comportement

- Exactement deux arguments sont requis. La lecture s'effectue depuis les ressources locales du client, sans requête au serveur. L'existence d'un objet dans le monde n'est pas requise. Pour mobile, un nombre de GetType signifie body ; ici, le même numéro concerne une section de ressources différente et ne fournit pas d'image de l'animation du personnage.
- Format du résultat : 24-bit BMP non compressé. Octets [0]=66 et [1]=77 - BM ; [2..5] - taille du fichier entier ; [10..13] - le début des pixels, maintenant 54 ; [14..17] - taille de l'en-tête DIB, maintenant 40 ; [18..21] - largeur ; [22..25] - hauteur positive ; [26..27] - avion 1 ; [28..29] - Bit 24. Les nombres multioctets s'écrivent little-endian.
- Chaque pixel occupe trois octets dans l'ordre B, G, R. Les lignes vont de bas en haut et sont complétées par zéro octet jusqu'à un multiple de 4. Longueur de chaîne = Int((width * 3 + 3) / 4) * 4. Pour les coordonnées x,y à partir du coin supérieur gauche, décalage = 54 + (height - 1 - y) * stride + x * 3. Vérifiez les limites et la taille du tableau avant d'y accéder.
- La transparence de l'art original n'est pas préservée : BMP ne contient pas ici alpha. Le fond transparent devient noir, et il est impossible de le distinguer du pixel noir d'origine par le résultat. La capture d'écran, la mise à l'échelle de la fenêtre de jeu, la lumière, la plage de visibilité et les coordonnées de l'objet ne sont pas impliqués.
- Pour chaque appel, un tableau d'images est généré. Si vous avez besoin d'art plusieurs fois, enregistrez le résultat dans une variable et traitez-le à nouveau. N'appelez pas le chargement/coloration pour chaque pixel à l'intérieur de la boucle. Les mêmes paramètres et fichiers inchangés donnent le même résultat ; différents hue ne sont pas nécessaires pour changer chaque pixel, en particulier avec PartialHue.
- Un vrai .bmp nécessite une sortie binaire d'octets exacts sans codage de texte. Un File.WriteLine ou un JsonSave standard ne crée pas un BMP. Les exemples ci-dessous traitent le tableau en mémoire et ne promettent pas la présence du File.WriteBytes inexistant.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteClientApiCompatibility

Convertit ObjType en ResolveType, Hue par conversion numérique. Appelle bridge.GetStaticArt.

Chaque résultat byte se transforme en un Integer à l'intérieur d'un BASIC Array.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticArt

Sur le flux du jeu, il vérifie type et le chargement des ressources. Ajoute le décalage de partition static art, puis lit ArtInfo.

S'il n'y a pas de pixels, renvoie un int[] vide. Les width/height positifs sont utilisés pour l'en-tête BMP.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

#### 3. GetStaticArt

Forme des en-têtes pour les octets 54 ; limite hue, prend en compte PartialHue. Il parcourt les lignes dans l'ordre inverse et écrit BGR avec alignement.

Renvoie le 24-bit BMP complet sous la forme int[] ; la transparence des pixels n'est pas transférée au format de sortie.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

Il s'agit d'une conversion locale d'une ressource en tableau d'octets. Ni l'affichage de la fenêtre ni l'enregistrement sur le disque ne font partie de la commande.


## Exemples

### Vérifiez la taille de l'icône avant de la traiter vous-même

```vb
FUNCTION ArtSizeField(bytes, offset)
    # Little-endian DWORD ; appelez uniquement pour l’en-tête vérifié.
    RETURN bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216
END FUNCTION

SUB Main()
    # 0x0EED - Graphic or ; 0-couleur d'origine.
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    IF GetArrayLength(bmp) < 54 THEN
        UO.Print("Gold art is unavailable")
        RETURN
    END IF
    VAR width = ArtSizeField(bmp, 18)
    VAR height = ArtSizeField(bmp, 22)
    # Par exemple, votre grille est conçue pour accueillir des images jusqu'à 64x64.
    IF width > 64 OR height > 64 THEN
        UO.Print("Use a larger cell for this icon")
        RETURN
    END IF
    UO.Print("Icon fits: " + CStr(width) + " x " + CStr(height))
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjType=0x0EED sélectionne la ressource, Hue=0 laisse les couleurs d'origine. Le tableau est vérifié avant de lire les offsets 18 et 22. 64 est la propre limite de l'exemple, pas une limite de commande.
- ArtSizeField est une fonction utilisateur BASIC, pas une commande UO. Ajoute quatre octets avec les poids 1, 256, 65536, 16777216. Le script vous aide à choisir la taille de votre cellule ; Ne crée pas automatiquement de gump.

### Calculer le pixel RGB en tenant compte des lignes inversées BMP

```vb
FUNCTION ArtPixelRGB(bmp, x, y)
    IF GetArrayLength(bmp) < 54 THEN
        RETURN -1
    END IF
    VAR width = bmp[18] + bmp[19]*256 + bmp[20]*65536 + bmp[21]*16777216
    VAR height = bmp[22] + bmp[23]*256 + bmp[24]*65536 + bmp[25]*16777216
    IF x < 0 OR y < 0 OR x >= width OR y >= height THEN
        RETURN -1
    END IF
    # Int arrondit à l'inférieur ; la ligne est complétée par un multiple d'octets 4.
    VAR stride = Int((width * 3 + 3) / 4) * 4
    VAR offset = 54 + (height - 1 - y) * stride + x * 3
    IF offset + 2 >= GetArrayLength(bmp) THEN
        RETURN -1
    END IF
    # Dans BMP, l'ordre est BGR et le résultat de la fonction est le nombre 0xRRGGBB.
    RETURN bmp[offset+2]*65536 + bmp[offset+1]*256 + bmp[offset]
END FUNCTION

SUB Main()
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    VAR rgb = ArtPixelRGB(bmp, 0, 0)
    IF rgb < 0 THEN
        UO.Print("No pixel at this position")
        RETURN
    END IF
    IF rgb = 0 THEN
        UO.Print("Black pixel: may also be the original transparent background")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- GetStaticArt renvoie BMP ; ArtPixelRGB est un exemple de fonction distinct pour ce format. x=0,y=0 désigne le pixel supérieur gauche de l'image, et non les coordonnées du monde. Le remplacement height-1-y est requis en raison de l'ordre des lignes de bas en haut.
- La fonction renvoie RGB Integer 0..16777215 et utilise -1 uniquement comme indicateur de l'absence de pixel. Le noir 0 est une couleur valide, pas False et pas une erreur. Par conséquent, le contrôle IF rgb < 0 est séparé de IF rgb = 0.

### Comparez la version originale et peinte du même art

```vb
SUB Main()
    # Nous chargeons deux tableaux une fois, et non dans une boucle.
    VAR original = UO.GetStaticArt(0x1F03, 0)
    VAR colored = UO.GetStaticArt(0x1F03, 0x0044)
    VAR size = GetArrayLength(original)
    IF size < 54 OR size <> GetArrayLength(colored) THEN
        UO.Print("Cannot compare these art resources")
        RETURN
    END IF
    VAR changed = 0
    # Nous sautons le titre ; comparer les données d’image.
    FOR offset = 54 TO size - 1
        IF original[offset] <> colored[offset] THEN
            changed = changed + 1
        END IF
    NEXT
    IF changed = 0 THEN
        UO.Print("This hue did not change the exported bytes")
    ELSE
        UO.Print("Changed color bytes: " + CStr(changed))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x1F03 - Peignoirs Graphic ; 0 et 0x0044 - hue originale et sélectionnée. Le même Graphic donne les mêmes dimensions. Si le résultat est vide, la comparaison ne démarre pas.
- changed compte différents octets de canaux de couleur, pas les objets ni le nombre de pixels. Un pixel peut changer jusqu'à trois octets. PartialHue, la table des couleurs et les couleurs d'origine peuvent laisser une partie ou la totalité de l'image identique ; ce n’est pas la preuve d’une erreur d’équipe.

---

[ru](API-UO-GetStaticArt) · [en](API-UO-GetStaticArt-en) · [uk](API-UO-GetStaticArt-uk) · [de](API-UO-GetStaticArt-de) · [fr](API-UO-GetStaticArt-fr) · [it](API-UO-GetStaticArt-it) · [es](API-UO-GetStaticArt-es) · [zh-tw](API-UO-GetStaticArt-zh-tw) · [ja](API-UO-GetStaticArt-ja) · [ko](API-UO-GetStaticArt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
