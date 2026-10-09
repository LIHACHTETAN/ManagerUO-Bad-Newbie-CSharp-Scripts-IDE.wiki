# UO.TextClose

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ferme la fenêtre de texte locale, en enregistrant le tampon.

## Syntaxe exacte

```text
UO.TextClose() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Spécifie _textWindowOpen=false et Dispose d'un YokoTextWindowGump existant. La liste _textWindow n'est pas effacée ; TextOpen montrera à nouveau ses lignes.
- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. TextClose

Ferme la fenêtre de texte locale, en enregistrant le tampon.

Spécifie _textWindowOpen=false et Dispose d'un YokoTextWindowGump existant. La liste _textWindow n'est pas effacée ; TextOpen montrera à nouveau ses lignes.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `TextClose`.

#### 2. TextClose

Spécifie _textWindowOpen=false et Dispose d'un YokoTextWindowGump existant. La liste _textWindow n'est pas effacée ; TextOpen montrera à nouveau ses lignes.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TextClose`.

L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Ferme la fenêtre de texte locale, en enregistrant le tampon.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Ferme la fenêtre de texte locale, en enregistrant le tampon.

    # Ferme la fenêtre de texte locale, en enregistrant le tampon.
    UO.TextClose()
End Sub
```

**Explication des paramètres et du déroulement:**

- Ferme la fenêtre de texte locale, en enregistrant le tampon.

### Option explicite

```vb
# Option explicite
#
# Ferme la fenêtre de texte locale, en enregistrant le tampon.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Spécifie _textWindowOpen=false et Dispose d'un YokoTextWindowGump existant. Liste _textWindow non
    # effacé; TextOpen affichera à nouveau ses lignes.

    # Spécifie _textWindowOpen=false et Dispose d'un YokoTextWindowGump existant. La liste _textWindow n'est pas effacée ; TextOpen montrera à nouveau ses lignes.
    UO.TextPrint("Retained line")
    UO.TextClose()
End Sub
```

**Explication des paramètres et du déroulement:**

- Spécifie _textWindowOpen=false et Dispose d'un YokoTextWindowGump existant. La liste _textWindow n'est pas effacée ; TextOpen montrera à nouveau ses lignes.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Ferme la fenêtre de texte locale, en enregistrant le tampon.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # L'action est une interface/tampon local ; message réseau et serveur
    # aucune confirmation.

    # L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.
    UO.TextPrint("Retained line")
    UO.TextClose()
    UO.Wait(250)
    UO.TextOpen()
End Sub
```

**Explication des paramètres et du déroulement:**

- L'action est une interface/tampon local ; Il n'y a aucun message réseau ni confirmation du serveur.

---

[ru](API-UO-TextClose) · [en](API-UO-TextClose-en) · [uk](API-UO-TextClose-uk) · [de](API-UO-TextClose-de) · [fr](API-UO-TextClose-fr) · [it](API-UO-TextClose-it) · [es](API-UO-TextClose-es) · [zh-tw](API-UO-TextClose-zh-tw) · [ja](API-UO-TextClose-ja) · [ko](API-UO-TextClose-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
