# UO.ReadStaticsXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit les enregistrements plats static de la carte actuelle dans la cellule.

## Syntaxe exacte

```text
UO.ReadStaticsXY(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Paramètres

- `X` — Coordonnées mondiales Integer de la cellule.
- `Y` — Coordonnées mondiales Integer de la cellule.
- `WorldNum` — Numéro de carte actuel Integer. Une autre carte ne se charge pas et donne un tableau vide.

## Retour

Array Integer, triplés [graphic, Z, hue, graphic, Z, hue, ...]. Aucune carte/incompatibilité WorldNum est un tableau vide.

## Comportement

- Bridge.GetStaticTiles comprend Static, Multi et Item de la chaîne TNext de la cellule ; Land est exclu. Il ne s'agit pas d'un enregistrement Pascal ou d'un tableau d'enregistrements imbriqués à trois éléments.
- Nombre d'enregistrements = GetArrayLength(result)/3. Seules les données téléchargées sont lues ; il n'y a aucune demande de géométrie inconnue au serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit les enregistrements plats static de la carte actuelle dans la cellule.

Bridge.GetStaticTiles comprend Static, Multi et Item de la chaîne TNext de la cellule ; Land est exclu. Il ne s'agit pas d'un enregistrement Pascal ou d'un tableau d'enregistrements imbriqués à trois éléments.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Bridge.GetStaticTiles comprend Static, Multi et Item de la chaîne TNext de la cellule ; Land est exclu. Il ne s'agit pas d'un enregistrement Pascal ou d'un tableau d'enregistrements imbriqués à trois éléments.

Array Integer, triplés [graphic, Z, hue, graphic, Z, hue, ...]. Aucune carte/incompatibilité WorldNum est un tableau vide.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetStaticTiles`.

Nombre d'enregistrements = GetArrayLength(result)/3. Seules les données téléchargées sont lues ; il n'y a aucune demande de géométrie inconnue au serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit les enregistrements plats static de la carte actuelle dans la cellule.
#
# Array Integer, triplés [graphic, Z, hue, graphic, Z, hue, ...]. Carte manquante/incompatibilité
# WorldNum est un tableau vide.

Sub Main()
    # Lit les enregistrements plats static de la carte actuelle dans la cellule.

    # Lit les enregistrements plats static de la carte actuelle dans la cellule.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print(UO.GetArrayLength(records) / 3)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit les enregistrements plats static de la carte actuelle dans la cellule.

### Option explicite

```vb
# Option explicite
#
# Lit les enregistrements plats static de la carte actuelle dans la cellule.
#
# Array Integer, triplés [graphic, Z, hue, graphic, Z, hue, ...]. Carte manquante/incompatibilité
# WorldNum est un tableau vide.

Sub Main()
    # Bridge.GetStaticTiles comprend Static, Multi et Item de la chaîne TNext de la cellule ; Land est exclu.
    # Il ne s'agit pas d'un enregistrement Pascal ou d'un tableau d'enregistrements imbriqués à trois éléments.

    # Bridge.GetStaticTiles comprend Static, Multi et Item de la chaîne TNext de la cellule ; Land est exclu. Il ne s'agit pas d'un enregistrement Pascal ou d'un tableau d'enregistrements imbriqués à trois éléments.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    If UO.GetArrayLength(records) >= 3 Then
        UO.Print(records[0])
        UO.Print(records[1])
        UO.Print(records[2])
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge.GetStaticTiles comprend Static, Multi et Item de la chaîne TNext de la cellule ; Land est exclu. Il ne s'agit pas d'un enregistrement Pascal ou d'un tableau d'enregistrements imbriqués à trois éléments.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit les enregistrements plats static de la carte actuelle dans la cellule.
#
# Array Integer, triplés [graphic, Z, hue, graphic, Z, hue, ...]. Carte manquante/incompatibilité
# WorldNum est un tableau vide.

Sub Main()
    # Nombre d'enregistrements = GetArrayLength(result)/3. Seules les données téléchargées sont lues ; non
    # requêtes de géométrie inconnue au serveur.

    # Nombre d'enregistrements = GetArrayLength(result)/3. Seules les données téléchargées sont lues ; il n'y a aucune demande de géométrie inconnue au serveur.
    Dim map = UO.WorldNum()
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map)
    Dim i = 0
    While i + 2 < UO.GetArrayLength(records)
        UO.Print(STR(records[i]) & " " & STR(records[i + 1]) & " " & STR(records[i + 2]))
        i = i + 3
    Wend
End Sub
```

**Explication des paramètres et du déroulement:**

- Nombre d'enregistrements = GetArrayLength(result)/3. Seules les données téléchargées sont lues ; il n'y a aucune demande de géométrie inconnue au serveur.

---

[ru](API-UO-ReadStaticsXY) · [en](API-UO-ReadStaticsXY-en) · [uk](API-UO-ReadStaticsXY-uk) · [de](API-UO-ReadStaticsXY-de) · [fr](API-UO-ReadStaticsXY-fr) · [it](API-UO-ReadStaticsXY-it) · [es](API-UO-ReadStaticsXY-es) · [zh-tw](API-UO-ReadStaticsXY-zh-tw) · [ja](API-UO-ReadStaticsXY-ja) · [ko](API-UO-ReadStaticsXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
