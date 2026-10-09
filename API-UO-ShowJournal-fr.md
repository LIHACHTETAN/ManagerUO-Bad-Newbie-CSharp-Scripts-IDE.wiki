# UO.ShowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ouvre une fenêtre de journal du client local.

## Syntaxe exacte

```text
UO.ShowJournal() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ShowJournal appelle GameActions.OpenJournal(_world). Les enregistrements ne sont pas effacés et le texte n'est pas envoyé au serveur.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Ouvre une fenêtre de journal du client local.

ShowJournal appelle GameActions.OpenJournal(_world). Les enregistrements ne sont pas effacés et le texte n'est pas envoyé au serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ShowJournal

ShowJournal appelle GameActions.OpenJournal(_world). Les enregistrements ne sont pas effacés et le texte n'est pas envoyé au serveur.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ShowJournal`.

Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Ouvre une fenêtre de journal du client local.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Ouvre une fenêtre de journal du client local.

    # Ouvre une fenêtre de journal du client local.
    UO.ShowJournal()
End Sub
```

**Explication des paramètres et du déroulement:**

- Ouvre une fenêtre de journal du client local.

### Option explicite

```vb
# Option explicite
#
# Ouvre une fenêtre de journal du client local.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ShowJournal appelle GameActions.OpenJournal(_world). Les enregistrements ne sont pas effacés et le texte n'est pas envoyé au serveur
    # est envoyé.

    # ShowJournal appelle GameActions.OpenJournal(_world). Les enregistrements ne sont pas effacés et le texte n'est pas envoyé au serveur.
    UO.Print("Journal example")
    UO.ShowJournal()
End Sub
```

**Explication des paramètres et du déroulement:**

- ShowJournal appelle GameActions.OpenJournal(_world). Les enregistrements ne sont pas effacés et le texte n'est pas envoyé au serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Ouvre une fenêtre de journal du client local.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie ou affiche uniquement les données locales spécifiées. Confirmation du serveur à partir de ceci
    # il n'y a pas d'équipe.

    # Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
    UO.ShowJournal()
    UO.Print(UO.LineCount())
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

---

[ru](API-UO-ShowJournal) · [en](API-UO-ShowJournal-en) · [uk](API-UO-ShowJournal-uk) · [de](API-UO-ShowJournal-de) · [fr](API-UO-ShowJournal-fr) · [it](API-UO-ShowJournal-it) · [es](API-UO-ShowJournal-es) · [zh-tw](API-UO-ShowJournal-zh-tw) · [ja](API-UO-ShowJournal-ja) · [ko](API-UO-ShowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
