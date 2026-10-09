# UO.LDblClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Synthétise un double clic de souris : bouton gauche.

## Syntaxe exacte

```text
UO.LDblClick(x:Integer, y:Integer) -> Unit
```

## Paramètres

- `x` — Integer X en pixels de la fenêtre ClassicUO, pas une coordonnée mondiale.
- `y` — Integer Y en pixels de la fenêtre ClassicUO, pas une coordonnée mondiale.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge appelle WarpMouse(x,y), met à jour Mouse.Position et SDL_WarpMouseInWindow, puis MouseButton down/up deux fois. Il n'y a pas de pause entre les doubles clics.
- Nécessite une fenêtre graphique ouverte ClassicUO avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sur Windows. Le bouton/objet sous le point dépend de l'interface actuelle.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. LDblClick

Synthétise un double clic de souris : bouton gauche.

Bridge appelle WarpMouse(x,y), met à jour Mouse.Position et SDL_WarpMouseInWindow, puis MouseButton down/up deux fois. Il n'y a pas de pause entre les doubles clics.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `LDblClick`.

#### 2. LDblClick

Bridge appelle WarpMouse(x,y), met à jour Mouse.Position et SDL_WarpMouseInWindow, puis MouseButton down/up deux fois. Il n'y a pas de pause entre les doubles clics.

Nécessite une fenêtre graphique ouverte ClassicUO avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sur Windows. Le bouton/objet sous le point dépend de l'interface actuelle.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `LDblClick`.

#### 3. WarpMouse

Nécessite une fenêtre graphique ouverte ClassicUO avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sur Windows. Le bouton/objet sous le point dépend de l'interface actuelle.

Nécessite une fenêtre graphique ouverte ClassicUO avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sur Windows. Le bouton/objet sous le point dépend de l'interface actuelle.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WarpMouse`.

#### 4. RequireGameInput

Nécessite une fenêtre graphique ouverte ClassicUO avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sur Windows. Le bouton/objet sous le point dépend de l'interface actuelle.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RequireGameInput`.

Nécessite une fenêtre graphique ouverte ClassicUO avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sur Windows. Le bouton/objet sous le point dépend de l'interface actuelle.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Synthétise un double clic de souris : bouton gauche.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Synthétise un double clic de souris : bouton gauche.

    # Synthétise un double clic de souris : bouton gauche.
    UO.LDblClick(100, 100)
End Sub
```

**Explication des paramètres et du déroulement:**

- Synthétise un double clic de souris : bouton gauche.

### Option explicite

```vb
# Option explicite
#
# Synthétise un double clic de souris : bouton gauche.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge appelle WarpMouse(x,y), met à jour Mouse.Position et SDL_WarpMouseInWindow, puis deux
    # fois MouseButton down/up. Il n'y a pas de pause entre les doubles clics.

    # Bridge appelle WarpMouse(x,y), met à jour Mouse.Position et SDL_WarpMouseInWindow, puis MouseButton down/up deux fois. Il n'y a pas de pause entre les doubles clics.
    Dim x = 120
    Dim y = 140
    UO.LDblClick(x, y)
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge appelle WarpMouse(x,y), met à jour Mouse.Position et SDL_WarpMouseInWindow, puis MouseButton down/up deux fois. Il n'y a pas de pause entre les doubles clics.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Synthétise un double clic de souris : bouton gauche.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Nécessite une fenêtre graphique ouverte ClassicUO avec le focus d'entrée ; sinon RequireGameInput lance
    # InvalidOperationException. user32 mouse_event est disponible sur Windows. Bouton/objet sous le point
    # dépend de l'interface actuelle.

    # Nécessite une fenêtre graphique ouverte ClassicUO avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sur Windows. Le bouton/objet sous le point dépend de l'interface actuelle.
    ClickAt(100, 100)
End Sub

Sub ClickAt(x, y)
    # x/y - pixels de la fenêtre, définissez un point approprié
    UO.LDblClick(x, y)
End Sub
```

**Explication des paramètres et du déroulement:**

- Nécessite une fenêtre graphique ouverte ClassicUO avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sur Windows. Le bouton/objet sous le point dépend de l'interface actuelle.

---

[ru](API-UO-LDblClick) · [en](API-UO-LDblClick-en) · [uk](API-UO-LDblClick-uk) · [de](API-UO-LDblClick-de) · [fr](API-UO-LDblClick-fr) · [it](API-UO-LDblClick-it) · [es](API-UO-LDblClick-es) · [zh-tw](API-UO-LDblClick-zh-tw) · [ja](API-UO-LDblClick-ja) · [ko](API-UO-LDblClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
