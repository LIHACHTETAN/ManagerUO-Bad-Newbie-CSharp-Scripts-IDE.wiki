# UO.Sound

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le son par ID à partir des ressources client.

## Syntaxe exacte

```text
UO.Sound(soundId:Any) -> Unit
```

## Paramètres

- `soundId` — Ressources sonores Integer ID UO ; pas le chemin vers WAV et non duration.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias appelle bridge.PlaySound, où RequireGameView("PlaySound").Audio.PlaySound(sound) est exécuté sur le thread de jeu.
- Nécessite une fenêtre graphique ouverte avec audio. Une erreur manquante GUI peut mettre fin à l'appel ; Cette commande Unit ne renvoie pas de résultat de lecture. Pour un fichier local, utilisez PlayWav.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Lit le son par ID à partir des ressources client.

ExecuteLegacyManualAlias appelle bridge.PlaySound, où RequireGameView("PlaySound").Audio.PlaySound(sound) est exécuté sur le thread de jeu.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. PlaySound

ExecuteLegacyManualAlias appelle bridge.PlaySound, où RequireGameView("PlaySound").Audio.PlaySound(sound) est exécuté sur le thread de jeu.

Nécessite une fenêtre graphique ouverte avec audio. Une erreur manquante GUI peut mettre fin à l'appel ; Cette commande Unit ne renvoie pas de résultat de lecture. Pour un fichier local, utilisez PlayWav.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PlaySound`.

#### 3. RequireGameView

Nécessite une fenêtre graphique ouverte avec audio. Une erreur manquante GUI peut mettre fin à l'appel ; Cette commande Unit ne renvoie pas de résultat de lecture. Pour un fichier local, utilisez PlayWav.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RequireGameView`.

Nécessite une fenêtre graphique ouverte avec audio. Une erreur manquante GUI peut mettre fin à l'appel ; Cette commande Unit ne renvoie pas de résultat de lecture. Pour un fichier local, utilisez PlayWav.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit le son par ID à partir des ressources client.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Lit le son par ID à partir des ressources client.

    # Lit le son par ID à partir des ressources client.
    UO.Sound(0x0040)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit le son par ID à partir des ressources client.

### Option explicite

```vb
# Option explicite
#
# Lit le son par ID à partir des ressources client.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias appelle bridge.PlaySound, où
    # RequireGameView("PlaySound").Audio.PlaySound(sound) est exécuté sur le thread de jeu.

    # ExecuteLegacyManualAlias appelle bridge.PlaySound, où RequireGameView("PlaySound").Audio.PlaySound(sound) est exécuté sur le thread de jeu.
    Dim soundId = 0x0040
    UO.Sound(soundId)
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias appelle bridge.PlaySound, où RequireGameView("PlaySound").Audio.PlaySound(sound) est exécuté sur le thread de jeu.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit le son par ID à partir des ressources client.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Nécessite une fenêtre graphique ouverte avec audio. Une erreur manquante GUI peut mettre fin à l'appel ;
    # Cette commande Unit ne renvoie pas de résultat de lecture. Pour une utilisation de fichier local
    # PlayWav.

    # Nécessite une fenêtre graphique ouverte avec audio. Une erreur manquante GUI peut mettre fin à l'appel ; Cette commande Unit ne renvoie pas de résultat de lecture. Pour un fichier local, utilisez PlayWav.
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.Print("Sound request made")
End Sub
```

**Explication des paramètres et du déroulement:**

- Nécessite une fenêtre graphique ouverte avec audio. Une erreur manquante GUI peut mettre fin à l'appel ; Cette commande Unit ne renvoie pas de résultat de lecture. Pour un fichier local, utilisez PlayWav.

---

[ru](API-UO-Sound) · [en](API-UO-Sound-en) · [uk](API-UO-Sound-uk) · [de](API-UO-Sound-de) · [fr](API-UO-Sound-fr) · [it](API-UO-Sound-it) · [es](API-UO-Sound-es) · [zh-tw](API-UO-Sound-zh-tw) · [ja](API-UO-Sound-ja) · [ko](API-UO-Sound-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
