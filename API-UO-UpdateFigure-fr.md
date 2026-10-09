# UO.UpdateFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Remplace la description d'une figure de carte locale existante.

## Syntaxe exacte

```text
UO.UpdateFigure(FigureID:Any, figure:Any) -> Any
```

## Paramètres

- `FigureID` — Integer ID à state.MapFigures, résultant de AddFigure. Inconnu ID donne 0.
- `figure` — Array ou une chaîne avec | : [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Premiers champs numériques 9 minimum ; worldNum est la carte actuelle par défaut, text est vide par défaut.
- `figure[0] (kind)` — kind doit être 0..4, coord 0..1 et FigureID positif. WorldMapGump.SetYokoMapFigure renvoie 0 si ces limites ne sont pas respectées.
- `figure[1] (coord)` — kind doit être 0..4, coord 0..1 et FigureID positif. WorldMapGump.SetYokoMapFigure renvoie 0 si ces limites ne sont pas respectées.

## Retour

Integer Boolean : 1 - l'analyse a réussi et bridge.SetMapFigure a renvoyé un résultat différent de zéro, après quoi l'enregistrement a été mis à jour ; 0 - aucun ID, erreur de champ de texte de structure/numérique ou échec de bridge.

## Comportement

- TryMapFigureArg accepte Array ou |String. Les premiers champs 9 sont convertis ; le texte numérique est vérifié par TryStr2Int. Vue/notation courte non prise en charge - 0, d'autres erreurs de conversion de vue peuvent interrompre le script.
- Si bridge échoue, l'enregistrement runtime existant n'est pas remplacé. En cas de succès, SerializeMapFigure est enregistré avec les champs numériques et le texte 10. La figure est locale uniquement et ne constitue pas un élément de serveur.
- kind : 0 ligne, 1 ellipse (32 segments de contour), 2 rectangle vide, 3 flèche, 4 texte. coord=0 transforme les coordonnées du monde sur la carte ; coord=1 utilise des pixels relatifs à la zone de dessin. x1/y1 et x2/y2 sont extrémités/limites ; une flèche du monde avec x2=y2=0 part du Player vers x1/y1. color est 0x00BBGGRR (octet bas rouge) pour les contours. brushColor/brushStyle sont conservés mais non utilisés au rendu : aucune forme n’est remplie. worldNum<0 affiche sur toute carte, sinon seulement celle indiquée. Le texte utilise la police de carte au premier point (+3 pixels pour les autres formes), pas la couleur du contour.
- WorldMapGump conserve les dessins dans un dictionnaire statique du processus. Les scripts/chat/macros d’un même monde/profil partagent GetPersistentState et son compteur ID ; des processus Manager distincts ne partagent pas les dessins. World.Clear/YokoScripts.Clear et le chargement du profil ne nettoient ni ne restaurent ce dictionnaire (seuls les UserStatics sont restaurés). Les dessins peuvent donc survivre à un changement de monde/profil dans le même processus, selon worldNum ; un nouvel état peut réutiliser un ID de dessin existant. ClearFigures nettoie explicitement les dessins et l’état courant. Le succès indique des données stockées/supprimées, pas leur affichage.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Remplace la description d'une figure de carte locale existante.

TryMapFigureArg accepte Array ou |String. Les premiers champs 9 sont convertis ; le texte numérique est vérifié par TryStr2Int. Vue/notation courte non prise en charge - 0, d'autres erreurs de conversion de vue peuvent interrompre le script.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. TryMapFigureArg

TryMapFigureArg accepte Array ou |String. Les premiers champs 9 sont convertis ; le texte numérique est vérifié par TryStr2Int. Vue/notation courte non prise en charge - 0, d'autres erreurs de conversion de vue peuvent interrompre le script.

Si bridge échoue, l'enregistrement runtime existant n'est pas remplacé. En cas de succès, SerializeMapFigure est enregistré avec les champs numériques et le texte 10. La figure est locale uniquement et ne constitue pas un élément de serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `TryMapFigureArg`.

#### 3. SetMapFigure

Si bridge échoue, l'enregistrement runtime existant n'est pas remplacé. En cas de succès, SerializeMapFigure est enregistré avec les champs numériques et le texte 10. La figure est locale uniquement et ne constitue pas un élément de serveur.

Integer Boolean : 1 - l'analyse a réussi et bridge.SetMapFigure a renvoyé un résultat différent de zéro, après quoi l'enregistrement a été mis à jour ; 0 - aucun ID, erreur de champ de texte de structure/numérique ou échec de bridge.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetMapFigure`.

#### 4. DrawYokoMapFigures

kind : 0 ligne, 1 ellipse (32 segments de contour), 2 rectangle vide, 3 flèche, 4 texte. coord=0 transforme les coordonnées du monde sur la carte ; coord=1 utilise des pixels relatifs à la zone de dessin. x1/y1 et x2/y2 sont extrémités/limites ; une flèche du monde avec x2=y2=0 part du Player vers x1/y1. color est 0x00BBGGRR (octet bas rouge) pour les contours. brushColor/brushStyle sont conservés mais non utilisés au rendu : aucune forme n’est remplie. worldNum<0 affiche sur toute carte, sinon seulement celle indiquée. Le texte utilise la police de carte au premier point (+3 pixels pour les autres formes), pas la couleur du contour.

kind : 0 ligne, 1 ellipse (32 segments de contour), 2 rectangle vide, 3 flèche, 4 texte. coord=0 transforme les coordonnées du monde sur la carte ; coord=1 utilise des pixels relatifs à la zone de dessin. x1/y1 et x2/y2 sont extrémités/limites ; une flèche du monde avec x2=y2=0 part du Player vers x1/y1. color est 0x00BBGGRR (octet bas rouge) pour les contours. brushColor/brushStyle sont conservés mais non utilisés au rendu : aucune forme n’est remplie. worldNum<0 affiche sur toute carte, sinon seulement celle indiquée. Le texte utilise la police de carte au premier point (+3 pixels pour les autres formes), pas la couleur du contour.

Origine du projet: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; fonction `DrawYokoMapFigures`.

#### 5. YokoFigureColor

kind : 0 ligne, 1 ellipse (32 segments de contour), 2 rectangle vide, 3 flèche, 4 texte. coord=0 transforme les coordonnées du monde sur la carte ; coord=1 utilise des pixels relatifs à la zone de dessin. x1/y1 et x2/y2 sont extrémités/limites ; une flèche du monde avec x2=y2=0 part du Player vers x1/y1. color est 0x00BBGGRR (octet bas rouge) pour les contours. brushColor/brushStyle sont conservés mais non utilisés au rendu : aucune forme n’est remplie. worldNum<0 affiche sur toute carte, sinon seulement celle indiquée. Le texte utilise la police de carte au premier point (+3 pixels pour les autres formes), pas la couleur du contour.

kind : 0 ligne, 1 ellipse (32 segments de contour), 2 rectangle vide, 3 flèche, 4 texte. coord=0 transforme les coordonnées du monde sur la carte ; coord=1 utilise des pixels relatifs à la zone de dessin. x1/y1 et x2/y2 sont extrémités/limites ; une flèche du monde avec x2=y2=0 part du Player vers x1/y1. color est 0x00BBGGRR (octet bas rouge) pour les contours. brushColor/brushStyle sont conservés mais non utilisés au rendu : aucune forme n’est remplie. worldNum<0 affiche sur toute carte, sinon seulement celle indiquée. Le texte utilise la police de carte au premier point (+3 pixels pour les autres formes), pas la couleur du contour.

Origine du projet: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; fonction `YokoFigureColor`.

#### 6. GetPersistentState

WorldMapGump conserve les dessins dans un dictionnaire statique du processus. Les scripts/chat/macros d’un même monde/profil partagent GetPersistentState et son compteur ID ; des processus Manager distincts ne partagent pas les dessins. World.Clear/YokoScripts.Clear et le chargement du profil ne nettoient ni ne restaurent ce dictionnaire (seuls les UserStatics sont restaurés). Les dessins peuvent donc survivre à un changement de monde/profil dans le même processus, selon worldNum ; un nouvel état peut réutiliser un ID de dessin existant. ClearFigures nettoie explicitement les dessins et l’état courant. Le succès indique des données stockées/supprimées, pas leur affichage.

WorldMapGump conserve les dessins dans un dictionnaire statique du processus. Les scripts/chat/macros d’un même monde/profil partagent GetPersistentState et son compteur ID ; des processus Manager distincts ne partagent pas les dessins. World.Clear/YokoScripts.Clear et le chargement du profil ne nettoient ni ne restaurent ce dictionnaire (seuls les UserStatics sont restaurés). Les dessins peuvent donc survivre à un changement de monde/profil dans le même processus, selon worldNum ; un nouvel état peut réutiliser un ID de dessin existant. ClearFigures nettoie explicitement les dessins et l’état courant. Le succès indique des données stockées/supprimées, pas leur affichage.

Origine du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `GetPersistentState`.

#### 7. SetYokoMapFigure

kind doit être 0..4, coord 0..1 et FigureID positif. WorldMapGump.SetYokoMapFigure renvoie 0 si ces limites ne sont pas respectées.

kind doit être 0..4, coord 0..1 et FigureID positif. WorldMapGump.SetYokoMapFigure renvoie 0 si ces limites ne sont pas respectées.

Origine du projet: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; fonction `SetYokoMapFigure`.

Si bridge échoue, l'enregistrement runtime existant n'est pas remplacé. En cas de succès, SerializeMapFigure est enregistré avec les champs numériques et le texte 10. La figure est locale uniquement et ne constitue pas un élément de serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Remplace la description d'une figure de carte locale existante.
#
# Integer Boolean : 1 - l'analyse a réussi et bridge.SetMapFigure a renvoyé un résultat différent de zéro, après
# pourquoi l'entrée a été mise à jour ; 0 - pas de ID, erreur de champ de texte de structure/numérique ou bridge
# refusé.

Sub Main()
    # Remplace la description d'une figure de carte locale existante.

    # Remplace la description d'une figure de carte locale existante.
    Dim figure(8)
    figure[0] = 0
    figure[1] = 0
    figure[2] = 100
    figure[3] = 100
    figure[4] = 101
    figure[5] = 101
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**Explication des paramètres et du déroulement:**

- Remplace la description d'une figure de carte locale existante.

### Option explicite

```vb
# Option explicite
#
# Remplace la description d'une figure de carte locale existante.
#
# Integer Boolean : 1 - l'analyse a réussi et bridge.SetMapFigure a renvoyé un résultat différent de zéro, après
# pourquoi l'entrée a été mise à jour ; 0 - pas de ID, erreur de champ de texte de structure/numérique ou bridge
# refusé.

Sub Main()
    # TryMapFigureArg accepte Array ou |String. Les premiers champs 9 sont convertis ; texte numérique
    # TryStr2Int est coché. Vue/entrée courte non prise en charge – 0, erreurs de conversion
    # d'autres types peuvent interrompre le script.

    # TryMapFigureArg accepte Array ou |String. Les premiers champs 9 sont convertis ; le texte numérique est vérifié par TryStr2Int. Vue/notation courte non prise en charge - 0, d'autres erreurs de conversion de vue peuvent interrompre le script.
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.UpdateFigure(id, figure))
        UO.RemoveFigure(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- TryMapFigureArg accepte Array ou |String. Les premiers champs 9 sont convertis ; le texte numérique est vérifié par TryStr2Int. Vue/notation courte non prise en charge - 0, d'autres erreurs de conversion de vue peuvent interrompre le script.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Remplace la description d'une figure de carte locale existante.
#
# Integer Boolean : 1 - l'analyse a réussi et bridge.SetMapFigure a renvoyé un résultat différent de zéro, après
# pourquoi l'entrée a été mise à jour ; 0 - pas de ID, erreur de champ de texte de structure/numérique ou bridge
# refusé.

Sub Main()
    # Si bridge échoue, l'enregistrement runtime existant n'est pas remplacé. En cas de succès, enregistré
    # SerializeMapFigure avec champs numériques et texte 10. Le chiffre est local uniquement, pas côté serveur
    # sujet.

    # Si bridge échoue, l'enregistrement runtime existant n'est pas remplacé. En cas de succès, SerializeMapFigure est enregistré avec les champs numériques et le texte 10. La figure est locale uniquement et ne constitue pas un élément de serveur.
    Dim figure = "0|0|100|100|101|101|0|0|0"
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**Explication des paramètres et du déroulement:**

- Si bridge échoue, l'enregistrement runtime existant n'est pas remplacé. En cas de succès, SerializeMapFigure est enregistré avec les champs numériques et le texte 10. La figure est locale uniquement et ne constitue pas un élément de serveur.

---

[ru](API-UO-UpdateFigure) · [en](API-UO-UpdateFigure-en) · [uk](API-UO-UpdateFigure-uk) · [de](API-UO-UpdateFigure-de) · [fr](API-UO-UpdateFigure-fr) · [it](API-UO-UpdateFigure-it) · [es](API-UO-UpdateFigure-es) · [zh-tw](API-UO-UpdateFigure-zh-tw) · [ja](API-UO-UpdateFigure-ja) · [ko](API-UO-UpdateFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
