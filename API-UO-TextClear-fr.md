# UO.TextClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Efface le tampon de la fenêtre de texte locale.

## Syntaxe exacte

```text
UO.TextClear() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Nettoie _textWindow ; si la fenêtre était ouverte, la réaffiche avec une liste vide. Une fenêtre fermée reste fermée. Le journal client n'est pas effacé.
- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. TextClear

Efface le tampon de la fenêtre de texte locale.

Nettoie _textWindow ; si la fenêtre était ouverte, la réaffiche avec une liste vide. Une fenêtre fermée reste fermée. Le journal client n'est pas effacé.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `TextClear`.

#### 2. TextClear

Nettoie _textWindow ; si la fenêtre était ouverte, la réaffiche avec une liste vide. Une fenêtre fermée reste fermée. Le journal client n'est pas effacé.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TextClear`.

L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Efface le tampon de la fenêtre de texte locale.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Efface le tampon de la fenêtre de texte locale.

    # Efface le tampon de la fenêtre de texte locale.
    UO.TextClear()
End Sub
```

**Explication des paramètres et du déroulement:**

- Efface le tampon de la fenêtre de texte locale.

### Option explicite

```vb
# Option explicite
#
# Efface le tampon de la fenêtre de texte locale.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Nettoie _textWindow ; si la fenêtre était ouverte, la réaffiche avec une liste vide. Fermé
    # la fenêtre reste fermée. Le journal client n'est pas effacé.

    # Nettoie _textWindow ; si la fenêtre était ouverte, la réaffiche avec une liste vide. Une fenêtre fermée reste fermée. Le journal client n'est pas effacé.
    UO.TextPrint("Old line")
    UO.TextClear()
End Sub
```

**Explication des paramètres et du déroulement:**

- Nettoie _textWindow ; si la fenêtre était ouverte, la réaffiche avec une liste vide. Une fenêtre fermée reste fermée. Le journal client n'est pas effacé.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Efface le tampon de la fenêtre de texte locale.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # L'action est une interface/tampon local ; message réseau et serveur
    # aucune confirmation.

    # L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.
    UO.TextClose()
    UO.TextClear()
    UO.TextOpen()
End Sub
```

**Explication des paramètres et du déroulement:**

- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

---

[ru](API-UO-TextClear) · [en](API-UO-TextClear-en) · [uk](API-UO-TextClear-uk) · [de](API-UO-TextClear-de) · [fr](API-UO-TextClear-fr) · [it](API-UO-TextClear-it) · [es](API-UO-TextClear-es) · [zh-tw](API-UO-TextClear-zh-tw) · [ja](API-UO-TextClear-ja) · [ko](API-UO-TextClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
