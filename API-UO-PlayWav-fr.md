# UO.PlayWav

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit un fichier audio local.

## Syntaxe exacte

```text
UO.PlayWav(FileName:Any) -> Any
UO.PlayWav(file:String) -> Integer
```

## Paramètres

- `file` — Chemin d'accès au fichier audio. Le chemin absolu est conservé, le chemin relatif est résolu à partir de CUOEnviroment.ExecutablePath. L'extension elle-même n'est pas vérifiée : le fichier lit SoundEffect.FromStream.
- `FileName` — Chemin d'accès au fichier audio. Le chemin absolu est conservé, le chemin relatif est résolu à partir de CUOEnviroment.ExecutablePath. L'extension elle-même n'est pas vérifiée : le fichier lit SoundEffect.FromStream.

## Retour

Integer Boolean : 1 - sound.Play() accepté, 0 - aucun fichier, échec de lecture ou erreur détectée. Ce n'est pas la fin de la lecture.

## Comportement

- Bridge ouvre le fichier en lecture, décode SoundEffect.FromStream, stocke les sons reçus dans une liste limitée _sounds et supprime/Dispose les anciens lorsque la limite est atteinte.
- Si un fichier/erreur n'existe pas, un message s'affiche, le résultat est 0. La commande n'attend pas la fin du son et ne transfère pas le fichier vers le serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. PlayWav

Lit un fichier audio local.

Bridge ouvre le fichier en lecture, décode SoundEffect.FromStream, stocke les sons reçus dans une liste limitée _sounds et supprime/Dispose les anciens lorsque la limite est atteinte.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `PlayWav`.

#### 2. PlayWav

Bridge ouvre le fichier en lecture, décode SoundEffect.FromStream, stocke les sons reçus dans une liste limitée _sounds et supprime/Dispose les anciens lorsque la limite est atteinte.

Integer Boolean : 1 - sound.Play() accepté, 0 - aucun fichier, échec de lecture ou erreur détectée. Ce n'est pas la fin de la lecture.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PlayWav`.

Si un fichier/erreur n'existe pas, un message s'affiche, le résultat est 0. La commande n'attend pas la fin du son et ne transfère pas le fichier vers le serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit un fichier audio local.
#
# Integer Boolean : 1 - sound.Play() accepté, 0 - aucun fichier, échec de lecture ou intercepté
# erreur. Ce n'est pas la fin de la lecture.

Sub Main()
    # Lit un fichier audio local.

    # Lit un fichier audio local.
    UO.Print(UO.PlayWav("alert.wav"))
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit un fichier audio local.

### Option explicite

```vb
# Option explicite
#
# Lit un fichier audio local.
#
# Integer Boolean : 1 - sound.Play() accepté, 0 - aucun fichier, échec de lecture ou intercepté
# erreur. Ce n'est pas la fin de la lecture.

Sub Main()
    # Bridge ouvre le fichier en lecture, décode SoundEffect.FromStream, stocke les sons reçus dans
    # liste _sounds limitée et supprime/Dispose les anciens lorsque la limite est atteinte.

    # Bridge ouvre le fichier en lecture, décode SoundEffect.FromStream, stocke les sons reçus dans une liste limitée _sounds et supprime/Dispose les anciens lorsque la limite est atteinte.
    UO.Print(UO.PlayWav("C:\UO Sounds\alert.wav"))
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge ouvre le fichier en lecture, décode SoundEffect.FromStream, stocke les sons reçus dans une liste limitée _sounds et supprime/Dispose les anciens lorsque la limite est atteinte.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit un fichier audio local.
#
# Integer Boolean : 1 - sound.Play() accepté, 0 - aucun fichier, échec de lecture ou intercepté
# erreur. Ce n'est pas la fin de la lecture.

Sub Main()
    # Si un fichier/erreur n'existe pas, un message s'affiche, le résultat est 0. L'équipe n'attend pas la fin
    # son et ne transfère pas le fichier vers le serveur.

    # Si un fichier/erreur n'existe pas, un message s'affiche, le résultat est 0. La commande n'attend pas la fin du son et ne transfère pas le fichier vers le serveur.
    Dim accepted = UO.PlayWav("alert.wav")
    If accepted = 0 Then
        UO.Print("Audio file could not be played")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Si un fichier/erreur n'existe pas, un message s'affiche, le résultat est 0. La commande n'attend pas la fin du son et ne transfère pas le fichier vers le serveur.

---

[ru](API-UO-PlayWav) · [en](API-UO-PlayWav-en) · [uk](API-UO-PlayWav-uk) · [de](API-UO-PlayWav-de) · [fr](API-UO-PlayWav-fr) · [it](API-UO-PlayWav-it) · [es](API-UO-PlayWav-es) · [zh-tw](API-UO-PlayWav-zh-tw) · [ja](API-UO-PlayWav-ja) · [ko](API-UO-PlayWav-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
