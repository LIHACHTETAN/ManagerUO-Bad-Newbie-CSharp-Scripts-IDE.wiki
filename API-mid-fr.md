# mid

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Extrait une partie du texte, comme un paramètre ou un champ. Les deux formes du moteur ont des bases d’indice différentes.

## Syntaxe exacte

```text
mid(str:String, start:Integer, length:Integer) -> String
mid(value:String, start:Integer) -> String
```

## Paramètres

- `value` — Texte d’entrée, par exemple paramètre ou ligne de journal déjà lue. La fonction ne lit pas le journal elle-même.
- `str` — Texte d’entrée, par exemple paramètre ou ligne de journal déjà lue. La fonction ne lit pas le journal elle-même.
- `start` — Mid(value,start) commence à 1 ; start <= 1 signifie le début. Mid(str,start,length) commence à 0 ; start négatif donne "". Ajuster l’indice si le troisième argument est retiré.
- `length` — Seulement avec trois arguments : maximum d’unités UTF-16. length <= 0 donne "" ; longueur excessive limitée au reste. Deux arguments prennent tout le reste.

## Retour

String : texte choisi ou "" après la fin. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Pour p issu de InStr, inclure le caractère : Mid(text,p) ou Mid(text,p-1,length). Après lui : Mid(text,p+1) ou Mid(text,p,length).

## Comportement

- Traitement local sans paquet ni action de jeu ; entrée inchangée. Positions et longueurs comptent les unités UTF-16 : un emoji peut en utiliser deux, pas des octets UTF-8 ni des caractères visibles. Recherche exacte et sensible à la casse, sans argument supplémentaire de comparaison ou d’expression régulière.
- [InStr](API-InStr-fr) · [InStrRev](API-InStrRev-fr) · [mid](API-mid-fr)

### Fonctions internes : de l’appel au résultat

Traitement local sans paquet ni action de jeu ; entrée inchangée. Positions et longueurs comptent les unités UTF-16 : un emoji peut en utiliser deux, pas des octets UTF-8 ni des caractères visibles. Recherche exacte et sensible à la casse, sans argument supplémentaire de comparaison ou d’expression régulière.

#### 1. BasicMid

Texte d’entrée, par exemple paramètre ou ligne de journal déjà lue. La fonction ne lit pas le journal elle-même. Mid(value,start) commence à 1 ; start <= 1 signifie le début. Mid(str,start,length) commence à 0 ; start négatif donne "". Ajuster l’indice si le troisième argument est retiré.

String : texte choisi ou "" après la fin. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Pour p issu de InStr, inclure le caractère : Mid(text,p) ou Mid(text,p-1,length). Après lui : Mid(text,p+1) ou Mid(text,p,length).

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicMid`.

#### 2. Mid

Mid(value,start) commence à 1 ; start <= 1 signifie le début. Mid(str,start,length) commence à 0 ; start négatif donne "". Ajuster l’indice si le troisième argument est retiré. Seulement avec trois arguments : maximum d’unités UTF-16. length <= 0 donne "" ; longueur excessive limitée au reste. Deux arguments prennent tout le reste.

String : texte choisi ou "" après la fin. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Pour p issu de InStr, inclure le caractère : Mid(text,p) ou Mid(text,p-1,length). Après lui : Mid(text,p+1) ou Mid(text,p,length).

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; fonction `Mid`.




## Exemples

### mid — 1

```vb
# mid — 1
#
# Extrait une partie du texte, comme un paramètre ou un champ. Les deux formes du moteur ont des
# bases d’indice différentes.
#
# String : texte choisi ou "" après la fin. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Pour p
# issu de InStr, inclure le caractère : Mid(text,p) ou Mid(text,p-1,length). Après lui :
# Mid(text,p+1) ou Mid(text,p,length).

SUB Main()
    # ReadSetting reçoit "loot=gold". InStr trouve = à 5 ; p < 2 rejette absence de = ou nom vide.
    # Mid(text,p+1) part de 6 et renvoie gold. Valeur vide autorisée ; aucun paramètre sauvegardé.

    RETURN ReadSetting("loot=gold")
END SUB

SUB ReadSetting(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p + 1)
END SUB
```

**Explication des paramètres et du déroulement:**

- ReadSetting reçoit "loot=gold". InStr trouve = à 5 ; p < 2 rejette absence de = ou nom vide. Mid(text,p+1) part de 6 et renvoie gold. Valeur vide autorisée ; aucun paramètre sauvegardé.

### mid — 2

```vb
# mid — 2
#
# Extrait une partie du texte, comme un paramètre ou un champ. Les deux formes du moteur ont des
# bases d’indice différentes.
#
# String : texte choisi ou "" après la fin. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Pour p
# issu de InStr, inclure le caractère : Mid(text,p) ou Mid(text,p-1,length). Après lui :
# Mid(text,p+1) ou Mid(text,p,length).

SUB Main()
    # ReadField reçoit "qty=50;next". = à 4, ; suivant à 7. Mid à trois arguments utilise l’indice
    # zéro p=4 après =, longueur 7-4-1=2 : "50". Aucune conversion numérique. Délimiteurs absents ou
    # nom vide donnent "".

    RETURN ReadField("qty=50;next")
END SUB

SUB ReadField(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    VAR finish = InStr(p + 1, text, ";")
    IF finish = 0 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p, finish - p - 1)
END SUB
```

**Explication des paramètres et du déroulement:**

- ReadField reçoit "qty=50;next". = à 4, ; suivant à 7. Mid à trois arguments utilise l’indice zéro p=4 après =, longueur 7-4-1=2 : "50". Aucune conversion numérique. Délimiteurs absents ou nom vide donnent "".

### mid — 3

```vb
# mid — 3
#
# Extrait une partie du texte, comme un paramètre ou un champ. Les deux formes du moteur ont des
# bases d’indice différentes.
#
# String : texte choisi ou "" après la fin. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Pour p
# issu de InStr, inclure le caractère : Mid(text,p) ou Mid(text,p-1,length). Après lui :
# Mid(text,p+1) ou Mid(text,p,length).

SUB Main()
    # UnpackPoint reçoit "144516900", enregistrement fixe de neuf unités. Indices zéro 0,4,8 et
    # longueurs 4,4,1 extraient X,Y,Z : "1445,1690,0". Longueur incorrecte : "". Exemple avec Z sur
    # un chiffre sans signe, pas un format UO général ni une validation numérique.

    RETURN UnpackPoint("144516900")
END SUB

SUB UnpackPoint(record)
    IF Len(record) <> 9 THEN
        RETURN ""
    END IF
    VAR x = Mid(record, 0, 4)
    VAR y = Mid(record, 4, 4)
    VAR z = Mid(record, 8, 1)
    RETURN x + "," + y + "," + z
END SUB
```

**Explication des paramètres et du déroulement:**

- UnpackPoint reçoit "144516900", enregistrement fixe de neuf unités. Indices zéro 0,4,8 et longueurs 4,4,1 extraient X,Y,Z : "1445,1690,0". Longueur incorrecte : "". Exemple avec Z sur un chiffre sans signe, pas un format UO général ni une validation numérique.

---

[ru](API-mid) · [en](API-mid-en) · [uk](API-mid-uk) · [de](API-mid-de) · [fr](API-mid-fr) · [it](API-mid-it) · [es](API-mid-es) · [zh-tw](API-mid-zh-tw) · [ja](API-mid-ja) · [ko](API-mid-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
