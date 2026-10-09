# UO.WaitTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Essaie d'écrire du texte dans le textentry du gump actuel.

## Syntaxe exacte

```text
UO.WaitTextEntry(Value:Any) -> Unit
```

## Paramètres

- `Value` — Texte via ToString ; enregistré comme transmis.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteClientApiCompatibility appelle SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 n'est pas un index nul normal : l'écriture n'est possible que si un champ existant correspond à un tel ID dans l'implémentation gump.
- Le futur gump n'attend pas, n'ouvre pas prompt et n'enregistre pas hook. S'il n'y a pas de champ correspondant, SetGumpValue affiche un message. Pour un champ connu, utilisez SetGump avec un ID/index explicite.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Essaie d'écrire du texte dans le textentry du gump actuel.

ExecuteClientApiCompatibility appelle SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 n'est pas un index nul normal : l'écriture n'est possible que si un champ existant correspond à un tel ID dans l'implémentation gump.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. SetGumpValue

ExecuteClientApiCompatibility appelle SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 n'est pas un index nul normal : l'écriture n'est possible que si un champ existant correspond à un tel ID dans l'implémentation gump.

Le futur gump n'attend pas, n'ouvre pas prompt et n'enregistre pas hook. S'il n'y a pas de champ correspondant, SetGumpValue affiche un message. Pour un champ connu, utilisez SetGump avec un ID/index explicite.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Le futur gump n'attend pas, n'ouvre pas prompt et n'enregistre pas hook. S'il n'y a pas de champ correspondant, SetGumpValue affiche un message. Pour un champ connu, utilisez SetGump avec un ID/index explicite.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TrySetGumpValueUnsafe`.

Le futur gump n'attend pas, n'ouvre pas prompt et n'enregistre pas hook. S'il n'y a pas de champ correspondant, SetGumpValue affiche un message. Pour un champ connu, utilisez SetGump avec un ID/index explicite.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Essaie d'écrire du texte dans le textentry du gump actuel.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Essaie d'écrire du texte dans le textentry du gump actuel.

    # Essaie d'écrire du texte dans le textentry du gump actuel.
    UO.WaitTextEntry("Example")
End Sub
```

**Explication des paramètres et du déroulement:**

- Essaie d'écrire du texte dans le textentry du gump actuel.

### Option explicite

```vb
# Option explicite
#
# Essaie d'écrire du texte dans le textentry du gump actuel.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteClientApiCompatibility appelle SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 non
    # est un indice zéro normal : l'écriture n'est possible que si le champ existant
    # correspond à un tel ID dans l’implémentation gump.

    # ExecuteClientApiCompatibility appelle SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 n'est pas un index nul normal : l'écriture n'est possible que si un champ existant correspond à un tel ID dans l'implémentation gump.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitTextEntry("Example")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteClientApiCompatibility appelle SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 n'est pas un index nul normal : l'écriture n'est possible que si un champ existant correspond à un tel ID dans l'implémentation gump.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Essaie d'écrire du texte dans le textentry du gump actuel.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Le futur gump n'attend pas, n'ouvre pas prompt et n'enregistre pas hook. S'il n'y a pas de champ approprié,
    # SetGumpValue affiche un message. Pour un champ connu, utilisez SetGump avec un ID/index explicite.

    # Le futur gump n'attend pas, n'ouvre pas prompt et n'enregistre pas hook. S'il n'y a pas de champ correspondant, SetGumpValue affiche un message. Pour un champ connu, utilisez SetGump avec un ID/index explicite.
    UO.WaitTextEntry("Example")
    UO.Print("Check the target field in the current gump")
End Sub
```

**Explication des paramètres et du déroulement:**

- Le futur gump n'attend pas, n'ouvre pas prompt et n'enregistre pas hook. S'il n'y a pas de champ correspondant, SetGumpValue affiche un message. Pour un champ connu, utilisez SetGump avec un ID/index explicite.

---

[ru](API-UO-WaitTextEntry) · [en](API-UO-WaitTextEntry-en) · [uk](API-UO-WaitTextEntry-uk) · [de](API-UO-WaitTextEntry-de) · [fr](API-UO-WaitTextEntry-fr) · [it](API-UO-WaitTextEntry-it) · [es](API-UO-WaitTextEntry-es) · [zh-tw](API-UO-WaitTextEntry-zh-tw) · [ja](API-UO-WaitTextEntry-ja) · [ko](API-UO-WaitTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
