# UO.SetDefault

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Enregistre le alias nommé serial dans l'état runtime.

## Syntaxe exacte

```text
UO.SetDefault(name:Any, object:Any) -> Unit
```

## Paramètres

- `name` — Le nom alias sous forme de texte, casse est traité par le dictionnaire Objects.
- `object` — Serial/alias via Arg/GetObject. Le nom et serial vont dans cet ordre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias appelle state.Objects.Set(Text(0),Arg(1)). Il n'y a pas de choix interactif ; l'existence de serial n'est pas vérifiée.
- Il s'agit d'enregistrer le nom de l'objet, de ne pas réinitialiser le profil ni de modifier tous les paramètres sur defaults. Lors des appels suivants, alias est réactivé.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Enregistre le alias nommé serial dans l'état runtime.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Il s'agit d'enregistrer le nom de l'objet, de ne pas réinitialiser le profil ni de modifier tous les paramètres sur defaults. Lors des appels suivants, alias est réactivé.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Enregistre le alias nommé serial dans l'état runtime.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Enregistre le alias nommé serial dans l'état runtime.

    # Enregistre le alias nommé serial dans l'état runtime.
    UO.SetDefault("manualObject", UO.Self())
End Sub
```

**Explication des paramètres et du déroulement:**

- Enregistre le alias nommé serial dans l'état runtime.

### Option explicite

```vb
# Option explicite
#
# Enregistre le alias nommé serial dans l'état runtime.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias appelle state.Objects.Set(Text(0),Arg(1)). Sélection interactive
    # non ; l'existence de serial n'est pas vérifiée.

    # ExecuteLegacyManualAlias appelle state.Objects.Set(Text(0),Arg(1)). Il n'y a pas de choix interactif ; l'existence de serial n'est pas vérifiée.
    UO.SetDefault("manualBag", UO.Backpack())
    UO.Print(UO.GetSerial("manualBag"))
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias appelle state.Objects.Set(Text(0),Arg(1)). Il n'y a pas de choix interactif ; l'existence de serial n'est pas vérifiée.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Enregistre le alias nommé serial dans l'état runtime.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Il s'agit d'enregistrer le nom de l'objet, de ne pas réinitialiser le profil ni de modifier tous les paramètres sur defaults. Quand
    # les appels suivants vers alias sont à nouveau activés.

    # Il s'agit d'enregistrer le nom de l'objet, de ne pas réinitialiser le profil ni de modifier tous les paramètres sur defaults. Lors des appels suivants, alias est réactivé.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.SetDefault("manualTarget", id)
        UO.Print(UO.GetName("manualTarget"))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Il s'agit d'enregistrer le nom de l'objet, de ne pas réinitialiser le profil ni de modifier tous les paramètres sur defaults. Lors des appels suivants, alias est réactivé.

---

[ru](API-UO-SetDefault) · [en](API-UO-SetDefault-en) · [uk](API-UO-SetDefault-uk) · [de](API-UO-SetDefault-de) · [fr](API-UO-SetDefault-fr) · [it](API-UO-SetDefault-it) · [es](API-UO-SetDefault-es) · [zh-tw](API-UO-SetDefault-zh-tw) · [ja](API-UO-SetDefault-ja) · [ko](API-UO-SetDefault-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
