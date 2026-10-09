# UO.WaitGumpEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Modifie jusqu'à trois champs textentry du gump actuel.

## Syntaxe exacte

```text
UO.WaitGumpEntry(index:Any, text:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any, index3:Any, text3:Any) -> Unit
```

## Paramètres

- `index` — Élément Integer ID ou indice zéro, comme dans SetGump. Les arguments viennent par paires : selector, value.
- `index2` — Élément Integer ID ou indice zéro, comme dans SetGump. Les arguments viennent par paires : selector, value.
- `index3` — Élément Integer ID ou indice zéro, comme dans SetGump. Les arguments viennent par paires : selector, value.
- `state` — Valeur du champ via ToString. Checkbox comprend "checked"/"true"/numéro non nul ; textentry accepte le texte.
- `text` — Valeur du champ via ToString. Checkbox comprend "checked"/"true"/numéro non nul ; textentry accepte le texte.
- `state2` — Valeur du champ via ToString. Checkbox comprend "checked"/"true"/numéro non nul ; textentry accepte le texte.
- `text2` — Valeur du champ via ToString. Checkbox comprend "checked"/"true"/numéro non nul ; textentry accepte le texte.
- `state3` — Valeur du champ via ToString. Checkbox comprend "checked"/"true"/numéro non nul ; textentry accepte le texte.
- `text3` — Valeur du champ via ToString. Checkbox comprend "checked"/"true"/numéro non nul ; textentry accepte le texte.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias parcourt les arguments par paires et appelle SetGumpValue(-1, "textentry", selector, value) pour chacun. Tous les formulaires enregistrés sont des arguments 2, 4 ou 6.
- Le nom Wait ne signifie pas attente : il n'y a ni blocage ni file d'attente pour le futur gump. Si un champ est manquant, une erreur s'affiche. La réponse du bouton n'est pas envoyée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Modifie jusqu'à trois champs textentry du gump actuel.

ExecuteLegacyManualAlias parcourt les arguments par paires et appelle SetGumpValue(-1, "textentry", selector, value) pour chacun. Tous les formulaires enregistrés sont des arguments 2, 4 ou 6.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. SetGumpValue

ExecuteLegacyManualAlias parcourt les arguments par paires et appelle SetGumpValue(-1, "textentry", selector, value) pour chacun. Tous les formulaires enregistrés sont des arguments 2, 4 ou 6.

Le nom Wait ne signifie pas attente : il n'y a ni blocage ni file d'attente pour le futur gump. Si un champ est manquant, une erreur s'affiche. La réponse du bouton n'est pas envoyée.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Le nom Wait ne signifie pas attente : il n'y a ni blocage ni file d'attente pour le futur gump. Si un champ est manquant, une erreur s'affiche. La réponse du bouton n'est pas envoyée.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TrySetGumpValueUnsafe`.

Le nom Wait ne signifie pas attente : il n'y a ni blocage ni file d'attente pour le futur gump. Si un champ est manquant, une erreur s'affiche. La réponse du bouton n'est pas envoyée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Modifie jusqu'à trois champs textentry du gump actuel.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie jusqu'à trois champs textentry du gump actuel.

    # Modifie jusqu'à trois champs textentry du gump actuel.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "Example")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie jusqu'à trois champs textentry du gump actuel.

### Option explicite

```vb
# Option explicite
#
# Modifie jusqu'à trois champs textentry du gump actuel.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias parcourt les arguments par paires et appelle SetGumpValue(-1,
    # "textentry", selector, value). Tous les formulaires enregistrés sont des arguments 2, 4 ou 6.

    # ExecuteLegacyManualAlias parcourt les arguments par paires et appelle SetGumpValue(-1, "textentry", selector, value) pour chacun. Tous les formulaires enregistrés sont des arguments 2, 4 ou 6.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias parcourt les arguments par paires et appelle SetGumpValue(-1, "textentry", selector, value) pour chacun. Tous les formulaires enregistrés sont des arguments 2, 4 ou 6.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Modifie jusqu'à trois champs textentry du gump actuel.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Le nom Wait ne signifie pas attente : il n'y a ni blocage ni file d'attente pour le futur gump. Quand
    # En l'absence de champ, une erreur s'affiche. La réponse du bouton n'est pas envoyée.

    # Le nom Wait ne signifie pas attente : il n'y a ni blocage ni file d'attente pour le futur gump. Si un champ est manquant, une erreur s'affiche. La réponse du bouton n'est pas envoyée.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Le nom Wait ne signifie pas attente : il n'y a ni blocage ni file d'attente pour le futur gump. Si un champ est manquant, une erreur s'affiche. La réponse du bouton n'est pas envoyée.

---

[ru](API-UO-WaitGumpEntry) · [en](API-UO-WaitGumpEntry-en) · [uk](API-UO-WaitGumpEntry-uk) · [de](API-UO-WaitGumpEntry-de) · [fr](API-UO-WaitGumpEntry-fr) · [it](API-UO-WaitGumpEntry-it) · [es](API-UO-WaitGumpEntry-es) · [zh-tw](API-UO-WaitGumpEntry-zh-tw) · [ja](API-UO-WaitGumpEntry-ja) · [ko](API-UO-WaitGumpEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
