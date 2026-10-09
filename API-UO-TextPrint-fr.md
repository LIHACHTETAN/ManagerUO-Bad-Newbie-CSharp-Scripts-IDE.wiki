# UO.TextPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute une ligne à une fenêtre de texte locale et l'ouvre.

## Syntaxe exacte

```text
UO.TextPrint(text:String) -> Unit
```

## Paramètres

- `text` — Texte via ToString ; enregistré comme transmis.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Lorsque la limite est MaxTextWindowLines=2000, supprime les anciennes lignes, puis ajoute text ou une ligne vide, définit _textWindowOpen=true et affiche la fenêtre. Ce n'est pas du UO.Print dans un journal ni un discours au serveur.
- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. TextPrint

Ajoute une ligne à une fenêtre de texte locale et l'ouvre.

Lorsque la limite est MaxTextWindowLines=2000, supprime les anciennes lignes, puis ajoute text ou une ligne vide, définit _textWindowOpen=true et affiche la fenêtre. Ce n'est pas du UO.Print dans un journal ni un discours au serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `TextPrint`.

#### 2. TextPrint

Lorsque la limite est MaxTextWindowLines=2000, supprime les anciennes lignes, puis ajoute text ou une ligne vide, définit _textWindowOpen=true et affiche la fenêtre. Ce n'est pas du UO.Print dans un journal ni un discours au serveur.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TextPrint`.

L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Ajoute une ligne à une fenêtre de texte locale et l'ouvre.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Ajoute une ligne à une fenêtre de texte locale et l'ouvre.

    # Ajoute une ligne à une fenêtre de texte locale et l'ouvre.
    UO.TextPrint("Example")
End Sub
```

**Explication des paramètres et du déroulement:**

- Ajoute une ligne à une fenêtre de texte locale et l'ouvre.

### Option explicite

```vb
# Option explicite
#
# Ajoute une ligne à une fenêtre de texte locale et l'ouvre.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Si la limite est MaxTextWindowLines=2000, supprime les anciennes lignes, puis ajoute text ou vide
    # ligne, définit _textWindowOpen=true et affiche la fenêtre. Ce n'est pas UO.Print dans un magazine ni un discours
    # serveur.

    # Lorsque la limite est MaxTextWindowLines=2000, supprime les anciennes lignes, puis ajoute text ou une ligne vide, définit _textWindowOpen=true et affiche la fenêtre. Ce n'est pas du UO.Print dans un journal ni un discours au serveur.
    Dim message = "Line 1"
    UO.TextPrint(message)
    UO.TextPrint("Line 2")
End Sub
```

**Explication des paramètres et du déroulement:**

- Lorsque la limite est MaxTextWindowLines=2000, supprime les anciennes lignes, puis ajoute text ou une ligne vide, définit _textWindowOpen=true et affiche la fenêtre. Ce n'est pas du UO.Print dans un journal ni un discours au serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Ajoute une ligne à une fenêtre de texte locale et l'ouvre.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # L'action est une interface/tampon local ; message réseau et serveur
    # aucune confirmation.

    # L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.
    UO.TextClear()
    UO.TextPrint("Fresh report")
    UO.TextClose()
End Sub
```

**Explication des paramètres et du déroulement:**

- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

---

[ru](API-UO-TextPrint) · [en](API-UO-TextPrint-en) · [uk](API-UO-TextPrint-uk) · [de](API-UO-TextPrint-de) · [fr](API-UO-TextPrint-fr) · [it](API-UO-TextPrint-it) · [es](API-UO-TextPrint-es) · [zh-tw](API-UO-TextPrint-zh-tw) · [ja](API-UO-TextPrint-ja) · [ko](API-UO-TextPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
