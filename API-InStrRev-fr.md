# InStrRev

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Trouve la dernière occurrence d’un texte, utile pour séparer nom de fichier, extension ou dernière partie d’une catégorie.

## Syntaxe exacte

```text
InStrRev(value:String, search:String) -> Integer
```

## Paramètres

- `value` — Texte d’entrée, par exemple paramètre ou ligne de journal déjà lue. La fonction ne lit pas le journal elle-même.
- `search` — Sous-chaîne recherchée, éventuellement "". Pour ignorer la casse, appliquer LCase aux deux textes au préalable ; ce n’est pas un mode de la fonction.

## Retour

Integer : dernière position trouvée à partir de 1, sinon 0. Recherche vide : Len(value)+1, même 1 pour texte vide. Deux arguments seulement, sans position initiale. Tester result > 0, pas l’égalité à True.

## Comportement

- Traitement local sans paquet ni action de jeu ; entrée inchangée. Positions et longueurs comptent les unités UTF-16 : un emoji peut en utiliser deux, pas des octets UTF-8 ni des caractères visibles. Recherche exacte et sensible à la casse, sans argument supplémentaire de comparaison ou d’expression régulière.
- [InStr](API-InStr-fr) · [InStrRev](API-InStrRev-fr) · [mid](API-mid-fr)

### Fonctions internes : de l’appel au résultat

Traitement local sans paquet ni action de jeu ; entrée inchangée. Positions et longueurs comptent les unités UTF-16 : un emoji peut en utiliser deux, pas des octets UTF-8 ni des caractères visibles. Recherche exacte et sensible à la casse, sans argument supplémentaire de comparaison ou d’expression régulière.

#### 1. BasicInStrRev

Texte d’entrée, par exemple paramètre ou ligne de journal déjà lue. La fonction ne lit pas le journal elle-même. Sous-chaîne recherchée, éventuellement "". Pour ignorer la casse, appliquer LCase aux deux textes au préalable ; ce n’est pas un mode de la fonction.

Integer : dernière position trouvée à partir de 1, sinon 0. Recherche vide : Len(value)+1, même 1 pour texte vide. Deux arguments seulement, sans position initiale. Tester result > 0, pas l’égalité à True.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicInStrRev`.




## Exemples

### InStrRev — 1

```vb
# InStrRev — 1
#
# Trouve la dernière occurrence d’un texte, utile pour séparer nom de fichier, extension ou
# dernière partie d’une catégorie.
#
# Integer : dernière position trouvée à partir de 1, sinon 0. Recherche vide : Len(value)+1,
# même 1 pour texte vide. Deux arguments seulement, sans position initiale. Tester result > 0,
# pas l’égalité à True.

SUB Main()
    # FileName reçoit "Scripts/harvest.sc", compare les dernières positions de / et de l’antislash
    # Chr(92), puis prend le texte après la plus tardive : harvest.sc. Sans séparateur : tout ;
    # séparateur final : "". Aucun fichier ouvert.

    RETURN FileName("Scripts/harvest.sc")
END SUB

SUB FileName(path)
    VAR p = InStrRev(path, "/")
    VAR other = InStrRev(path, Chr(92))
    IF other > p THEN
        p = other
    END IF
    RETURN Mid(path, p + 1)
END SUB
```

**Explication des paramètres et du déroulement:**

- FileName reçoit "Scripts/harvest.sc", compare les dernières positions de / et de l’antislash Chr(92), puis prend le texte après la plus tardive : harvest.sc. Sans séparateur : tout ; séparateur final : "". Aucun fichier ouvert.

### InStrRev — 2

```vb
# InStrRev — 2
#
# Trouve la dernière occurrence d’un texte, utile pour séparer nom de fichier, extension ou
# dernière partie d’une catégorie.
#
# Integer : dernière position trouvée à partir de 1, sinon 0. Recherche vide : Len(value)+1,
# même 1 pour texte vide. Deux arguments seulement, sans position initiale. Tester result > 0,
# pas l’égalité à True.

SUB Main()
    # FileStem reçoit seulement "harvest.logs.sc", sans chemin. Le dernier point sépare l’extension
    # : harvest.logs. Sans point le nom reste ; un point unique au début donne une base vide. Aucun
    # renommage de fichier.

    RETURN FileStem("harvest.logs.sc")
END SUB

SUB FileStem(name)
    VAR p = InStrRev(name, ".")
    IF p = 0 THEN
        RETURN name
    END IF
    RETURN Left(name, p - 1)
END SUB
```

**Explication des paramètres et du déroulement:**

- FileStem reçoit seulement "harvest.logs.sc", sans chemin. Le dernier point sépare l’extension : harvest.logs. Sans point le nom reste ; un point unique au début donne une base vide. Aucun renommage de fichier.

### InStrRev — 3

```vb
# InStrRev — 3
#
# Trouve la dernière occurrence d’un texte, utile pour séparer nom de fichier, extension ou
# dernière partie d’une catégorie.
#
# Integer : dernière position trouvée à partir de 1, sinon 0. Recherche vide : Len(value)+1,
# même 1 pour texte vide. Deux arguments seulement, sans position initiale. Tester result > 0,
# pas l’égalité à True.

SUB Main()
    # ParentCategory reçoit "craft/mining/logs". Dernier / à 13 ; Left(text,p-1) donne craft/mining.
    # Sans / le helper renvoie "". Aucun changement de groupe.

    RETURN ParentCategory("craft/mining/logs")
END SUB

SUB ParentCategory(text)
    VAR p = InStrRev(text, "/")
    IF p = 0 THEN
        RETURN ""
    END IF
    RETURN Left(text, p - 1)
END SUB
```

**Explication des paramètres et du déroulement:**

- ParentCategory reçoit "craft/mining/logs". Dernier / à 13 ; Left(text,p-1) donne craft/mining. Sans / le helper renvoie "". Aucun changement de groupe.

---

[ru](API-InStrRev) · [en](API-InStrRev-en) · [uk](API-InStrRev-uk) · [de](API-InStrRev-de) · [fr](API-InStrRev-fr) · [it](API-InStrRev-it) · [es](API-InStrRev-es) · [zh-tw](API-InStrRev-zh-tw) · [ja](API-InStrRev-ja) · [ko](API-InStrRev-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
