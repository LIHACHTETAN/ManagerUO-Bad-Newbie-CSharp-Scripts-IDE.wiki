# UO.Snap

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Enregistre un instantané de la fenêtre graphique du client.

## Syntaxe exacte

```text
UO.Snap() -> Integer
UO.Snap(file:Any, quality:Any, includeUI:Any) -> Integer
UO.Snap(name:String) -> Integer
UO.Snap(name:String, quality:Integer) -> Integer
```

## Paramètres

- `name` — Nom de fichier facultatif. .jpg/.jpeg sélectionne JPEG, autre/aucun – PNG. Les répertoires du nom sont supprimés ; Seul le nom de base est utilisé.
- `file` — Nom de fichier facultatif. .jpg/.jpeg sélectionne JPEG, autre/aucun – PNG. Les répertoires du nom sont supprimés ; Seul le nom de base est utilisé.
- `quality` — Integer en option, 100 par défaut, limité à 1..100. Affecte JPEG ; PNG n'utilise pas lossy quality.
- `includeUI` — Boolean en option, TRUE par défaut. FALSE dessine le monde/éclairage sans UI.

## Retour

Integer Boolean : 1 - fichier image enregistré, 0 - erreur de capture/écriture. Sans fenêtre graphique, RequireGameView renvoie une erreur avant TakeScreenshot.

## Comportement

- TakeScreenshot écrit sur ExecutablePath/Data/Client/Screenshots, efface les caractères de nom invalides, sélectionne automatiquement un nom par date s'il est vide, ajoute _2/_3 s'il existe un fichier existant. Un chemin absolu arbitraire n’est pas utilisé.
- De UI se lit backbuffer ; sans UI crée RenderTarget2D et restitue le monde. JPEG définit temporairement FNA_GRAPHICS_JPEG_SAVE_QUALITY avec récupération ; PNG SaveAsPng. Les erreurs à l’intérieur de TakeScreenshot sont enregistrées et indiquées sous la forme 0.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Snap

Enregistre un instantané de la fenêtre graphique du client.

TakeScreenshot écrit sur ExecutablePath/Data/Client/Screenshots, efface les caractères de nom invalides, sélectionne automatiquement un nom par date s'il est vide, ajoute _2/_3 s'il existe un fichier existant. Un chemin absolu arbitraire n’est pas utilisé.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Snap`.

#### 2. Snap

TakeScreenshot écrit sur ExecutablePath/Data/Client/Screenshots, efface les caractères de nom invalides, sélectionne automatiquement un nom par date s'il est vide, ajoute _2/_3 s'il existe un fichier existant. Un chemin absolu arbitraire n’est pas utilisé.

De UI se lit backbuffer ; sans UI crée RenderTarget2D et restitue le monde. JPEG définit temporairement FNA_GRAPHICS_JPEG_SAVE_QUALITY avec récupération ; PNG SaveAsPng. Les erreurs à l’intérieur de TakeScreenshot sont enregistrées et indiquées sous la forme 0.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Snap`.

#### 3. TakeScreenshot

De UI se lit backbuffer ; sans UI crée RenderTarget2D et restitue le monde. JPEG définit temporairement FNA_GRAPHICS_JPEG_SAVE_QUALITY avec récupération ; PNG SaveAsPng. Les erreurs à l’intérieur de TakeScreenshot sont enregistrées et indiquées sous la forme 0.

Integer Boolean : 1 - fichier image enregistré, 0 - erreur de capture/écriture. Sans fenêtre graphique, RequireGameView renvoie une erreur avant TakeScreenshot.

Origine du projet: `src/ClassicUO.Client/GameController.cs`; fonction `TakeScreenshot`.

De UI se lit backbuffer ; sans UI crée RenderTarget2D et restitue le monde. JPEG définit temporairement FNA_GRAPHICS_JPEG_SAVE_QUALITY avec récupération ; PNG SaveAsPng. Les erreurs à l’intérieur de TakeScreenshot sont enregistrées et indiquées sous la forme 0.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Enregistre un instantané de la fenêtre graphique du client.
#
# Integer Boolean : 1 - fichier image enregistré, 0 - erreur de capture/écriture. Sans fenêtre graphique
# RequireGameView génère une erreur avant TakeScreenshot.

Sub Main()
    # Enregistre un instantané de la fenêtre graphique du client.

    # Enregistre un instantané de la fenêtre graphique du client.
    UO.Print(UO.Snap())
End Sub
```

**Explication des paramètres et du déroulement:**

- Enregistre un instantané de la fenêtre graphique du client.

### Option explicite

```vb
# Option explicite
#
# Enregistre un instantané de la fenêtre graphique du client.
#
# Integer Boolean : 1 - fichier image enregistré, 0 - erreur de capture/écriture. Sans fenêtre graphique
# RequireGameView génère une erreur avant TakeScreenshot.

Sub Main()
    # TakeScreenshot écrit sur ExecutablePath/Data/Client/Screenshots, efface les caractères invalides
    # nom, sélectionne automatiquement un nom par date s'il est vide, ajoute _2/_3 s'il existe un fichier existant.
    # Un chemin absolu arbitraire n’est pas utilisé.

    # TakeScreenshot écrit sur ExecutablePath/Data/Client/Screenshots, efface les caractères de nom invalides, sélectionne automatiquement un nom par date s'il est vide, ajoute _2/_3 s'il existe un fichier existant. Un chemin absolu arbitraire n’est pas utilisé.
    UO.Print(UO.Snap("manual-example.jpg", 85))
End Sub
```

**Explication des paramètres et du déroulement:**

- TakeScreenshot écrit sur ExecutablePath/Data/Client/Screenshots, efface les caractères de nom invalides, sélectionne automatiquement un nom par date s'il est vide, ajoute _2/_3 s'il existe un fichier existant. Un chemin absolu arbitraire n’est pas utilisé.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Enregistre un instantané de la fenêtre graphique du client.
#
# Integer Boolean : 1 - fichier image enregistré, 0 - erreur de capture/écriture. Sans fenêtre graphique
# RequireGameView génère une erreur avant TakeScreenshot.

Sub Main()
    # De UI se lit backbuffer ; sans UI crée RenderTarget2D et restitue le monde. JPEG définit temporairement
    # FNA_GRAPHICS_JPEG_SAVE_QUALITY avec restauration ; PNG SaveAsPng. Erreurs à l’intérieur de TakeScreenshot
    # connectez-vous et donnez 0.

    # De UI se lit backbuffer ; sans UI crée RenderTarget2D et restitue le monde. JPEG définit temporairement FNA_GRAPHICS_JPEG_SAVE_QUALITY avec récupération ; PNG SaveAsPng. Les erreurs à l’intérieur de TakeScreenshot sont enregistrées et indiquées sous la forme 0.
    UO.Print(UO.Snap("manual-world.png", 100, False))
End Sub
```

**Explication des paramètres et du déroulement:**

- De UI se lit backbuffer ; sans UI crée RenderTarget2D et restitue le monde. JPEG définit temporairement FNA_GRAPHICS_JPEG_SAVE_QUALITY avec récupération ; PNG SaveAsPng. Les erreurs à l’intérieur de TakeScreenshot sont enregistrées et indiquées sous la forme 0.

---

[ru](API-UO-Snap) · [en](API-UO-Snap-en) · [uk](API-UO-Snap-uk) · [de](API-UO-Snap-de) · [fr](API-UO-Snap-fr) · [it](API-UO-Snap-it) · [es](API-UO-Snap-es) · [zh-tw](API-UO-Snap-zh-tw) · [ja](API-UO-Snap-ja) · [ko](API-UO-Snap-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
