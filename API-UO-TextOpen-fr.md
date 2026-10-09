# UO.TextOpen

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ouvre une fenêtre de texte locale.

## Syntaxe exacte

```text
UO.TextOpen() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Enregistre _textWindowOpen=true et appelle YokoTextWindowGump.Show avec le _textWindow actuel. Le tampon n'est pas effacé ; la réouverture affiche les lignes accumulées.
- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. TextOpen

Ouvre une fenêtre de texte locale.

Enregistre _textWindowOpen=true et appelle YokoTextWindowGump.Show avec le _textWindow actuel. Le tampon n'est pas effacé ; la réouverture affiche les lignes accumulées.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `TextOpen`.

#### 2. TextOpen

Enregistre _textWindowOpen=true et appelle YokoTextWindowGump.Show avec le _textWindow actuel. Le tampon n'est pas effacé ; la réouverture affiche les lignes accumulées.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TextOpen`.

L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Ouvre une fenêtre de texte locale.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Ouvre une fenêtre de texte locale.

    # Ouvre une fenêtre de texte locale.
    UO.TextOpen()
End Sub
```

**Explication des paramètres et du déroulement:**

- Ouvre une fenêtre de texte locale.

### Option explicite

```vb
# Option explicite
#
# Ouvre une fenêtre de texte locale.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Enregistre _textWindowOpen=true et appelle YokoTextWindowGump.Show avec le _textWindow actuel. Tampon
    # non nettoyé ; la réouverture affiche les lignes accumulées.

    # Enregistre _textWindowOpen=true et appelle YokoTextWindowGump.Show avec le _textWindow actuel. Le tampon n'est pas effacé ; la réouverture affiche les lignes accumulées.
    UO.TextPrint("Example")
    UO.TextOpen()
End Sub
```

**Explication des paramètres et du déroulement:**

- Enregistre _textWindowOpen=true et appelle YokoTextWindowGump.Show avec le _textWindow actuel. Le tampon n'est pas effacé ; la réouverture affiche les lignes accumulées.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Ouvre une fenêtre de texte locale.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # L'action est une interface/tampon local ; message réseau et serveur
    # aucune confirmation.

    # L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.
    UO.TextOpen()
    UO.Wait(500)
    UO.TextClose()
End Sub
```

**Explication des paramètres et du déroulement:**

- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

---

[ru](API-UO-TextOpen) · [en](API-UO-TextOpen-en) · [uk](API-UO-TextOpen-uk) · [de](API-UO-TextOpen-de) · [fr](API-UO-TextOpen-fr) · [it](API-UO-TextOpen-it) · [es](API-UO-TextOpen-es) · [zh-tw](API-UO-TextOpen-zh-tw) · [ja](API-UO-TextOpen-ja) · [ko](API-UO-TextOpen-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
