# UO.RemoveFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime une figure de carte locale par son ID.

## Syntaxe exacte

```text
UO.RemoveFigure(FigureID:Any) -> Any
```

## Paramètres

- `FigureID` — Integer ID, renvoyé par AddFigure. Il ne s'agit pas d'un article serial, ni d'un article ID gump.

## Retour

Integer — le résultat de bridge.RemoveMapFigure : 1/0 basé sur la présence d'un personnage distant. L'enregistrement Runtime est supprimé quel que soit le résultat de bridge.

## Comportement

- Appelle d’abord bridge.RemoveMapFigure, puis state.MapFigures.Remove(id), puis renvoie le résultat bridge. Inconnu ID ne crée pas de forme et ne déclenche pas d'action du serveur.
- La figure locale de la carte n'est pas un objet du monde. Les autres formes et géométries du serveur ne changent pas.
- WorldMapGump conserve les dessins dans un dictionnaire statique du processus. Les scripts/chat/macros d’un même monde/profil partagent GetPersistentState et son compteur ID ; des processus Manager distincts ne partagent pas les dessins. World.Clear/YokoScripts.Clear et le chargement du profil ne nettoient ni ne restaurent ce dictionnaire (seuls les UserStatics sont restaurés). Les dessins peuvent donc survivre à un changement de monde/profil dans le même processus, selon worldNum ; un nouvel état peut réutiliser un ID de dessin existant. ClearFigures nettoie explicitement les dessins et l’état courant. Le succès indique des données stockées/supprimées, pas leur affichage.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Supprime une figure de carte locale par son ID.

Appelle d’abord bridge.RemoveMapFigure, puis state.MapFigures.Remove(id), puis renvoie le résultat bridge. Inconnu ID ne crée pas de forme et ne déclenche pas d'action du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. RemoveMapFigure

Appelle d’abord bridge.RemoveMapFigure, puis state.MapFigures.Remove(id), puis renvoie le résultat bridge. Inconnu ID ne crée pas de forme et ne déclenche pas d'action du serveur.

Integer — le résultat de bridge.RemoveMapFigure : 1/0 basé sur la présence d'un personnage distant. L'enregistrement Runtime est supprimé quel que soit le résultat de bridge.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RemoveMapFigure`.

#### 3. GetPersistentState

WorldMapGump conserve les dessins dans un dictionnaire statique du processus. Les scripts/chat/macros d’un même monde/profil partagent GetPersistentState et son compteur ID ; des processus Manager distincts ne partagent pas les dessins. World.Clear/YokoScripts.Clear et le chargement du profil ne nettoient ni ne restaurent ce dictionnaire (seuls les UserStatics sont restaurés). Les dessins peuvent donc survivre à un changement de monde/profil dans le même processus, selon worldNum ; un nouvel état peut réutiliser un ID de dessin existant. ClearFigures nettoie explicitement les dessins et l’état courant. Le succès indique des données stockées/supprimées, pas leur affichage.

WorldMapGump conserve les dessins dans un dictionnaire statique du processus. Les scripts/chat/macros d’un même monde/profil partagent GetPersistentState et son compteur ID ; des processus Manager distincts ne partagent pas les dessins. World.Clear/YokoScripts.Clear et le chargement du profil ne nettoient ni ne restaurent ce dictionnaire (seuls les UserStatics sont restaurés). Les dessins peuvent donc survivre à un changement de monde/profil dans le même processus, selon worldNum ; un nouvel état peut réutiliser un ID de dessin existant. ClearFigures nettoie explicitement les dessins et l’état courant. Le succès indique des données stockées/supprimées, pas leur affichage.

Origine du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `GetPersistentState`.

La figure locale de la carte n'est pas un objet du monde. Les autres formes et géométries du serveur ne changent pas.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Supprime une figure de carte locale par son ID.
#
# Integer — le résultat de bridge.RemoveMapFigure : 1/0 basé sur la présence d'un personnage distant. Enregistrement Runtime
# est supprimé quel que soit le résultat de bridge.

Sub Main()
    # Supprime une figure de carte locale par son ID.

    # Supprime une figure de carte locale par son ID.
    UO.Print(UO.RemoveFigure(1))
End Sub
```

**Explication des paramètres et du déroulement:**

- Supprime une figure de carte locale par son ID.

### Option explicite

```vb
# Option explicite
#
# Supprime une figure de carte locale par son ID.
#
# Integer — le résultat de bridge.RemoveMapFigure : 1/0 basé sur la présence d'un personnage distant. Enregistrement Runtime
# est supprimé quel que soit le résultat de bridge.

Sub Main()
    # Appelle d'abord bridge.RemoveMapFigure, puis state.MapFigures.Remove(id), puis renvoie
    # Résultat bridge. Inconnu ID ne crée pas de forme et ne déclenche pas d'action du serveur.

    # Appelle d’abord bridge.RemoveMapFigure, puis state.MapFigures.Remove(id), puis renvoie le résultat bridge. Inconnu ID ne crée pas de forme et ne déclenche pas d'action du serveur.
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
        UO.Print(UO.RemoveFigure(id))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Appelle d’abord bridge.RemoveMapFigure, puis state.MapFigures.Remove(id), puis renvoie le résultat bridge. Inconnu ID ne crée pas de forme et ne déclenche pas d'action du serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Supprime une figure de carte locale par son ID.
#
# Integer — le résultat de bridge.RemoveMapFigure : 1/0 basé sur la présence d'un personnage distant. Enregistrement Runtime
# est supprimé quel que soit le résultat de bridge.

Sub Main()
    # La figure locale de la carte n'est pas un objet du monde. Les autres formes et géométries du serveur ne le sont pas
    # sont en train de changer.

    # La figure locale de la carte n'est pas un objet du monde. Les autres formes et géométries du serveur ne changent pas.
    Dim id = 1
    Dim first = UO.RemoveFigure(id)
    Dim second = UO.RemoveFigure(id)
    UO.Print(STR(first) & " " & STR(second))
End Sub
```

**Explication des paramètres et du déroulement:**

- La figure locale de la carte n'est pas un objet du monde. Les autres formes et géométries du serveur ne changent pas.

---

[ru](API-UO-RemoveFigure) · [en](API-UO-RemoveFigure-en) · [uk](API-UO-RemoveFigure-uk) · [de](API-UO-RemoveFigure-de) · [fr](API-UO-RemoveFigure-fr) · [it](API-UO-RemoveFigure-it) · [es](API-UO-RemoveFigure-es) · [zh-tw](API-UO-RemoveFigure-zh-tw) · [ja](API-UO-RemoveFigure-ja) · [ko](API-UO-RemoveFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
