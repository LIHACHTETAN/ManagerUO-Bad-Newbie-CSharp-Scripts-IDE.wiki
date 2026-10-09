# UO.UseSelfPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Utilise le personnage actuel, révélant généralement paperdoll.

## Syntaxe exacte

```text
UO.UseSelfPaperdollScroll() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteClientApiCompatibility appelle bridge.UseObject(bridge.Self). Il n'y a pas de lecture ou d'appui séparé sur l'élément paperdoll ; il s'agit d'une demande normale UseObject pour self.
- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Utilise le personnage actuel, révélant généralement paperdoll.

ExecuteClientApiCompatibility appelle bridge.UseObject(bridge.Self). Il n'y a pas de lecture ou d'appui séparé sur l'élément paperdoll ; il s'agit d'une demande normale UseObject pour self.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. UseObject

ExecuteClientApiCompatibility appelle bridge.UseObject(bridge.Self). Il n'y a pas de lecture ou d'appui séparé sur l'élément paperdoll ; il s'agit d'une demande normale UseObject pour self.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseObject`.

Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Utilise le personnage actuel, révélant généralement paperdoll.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Utilise le personnage actuel, révélant généralement paperdoll.

    # Utilise le personnage actuel, révélant généralement paperdoll.
    UO.UseSelfPaperdollScroll()
End Sub
```

**Explication des paramètres et du déroulement:**

- Utilise le personnage actuel, révélant généralement paperdoll.

### Option explicite

```vb
# Option explicite
#
# Utilise le personnage actuel, révélant généralement paperdoll.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteClientApiCompatibility appelle bridge.UseObject(bridge.Self). Pas de lecture séparée
    # ou en appuyant sur l'élément paperdoll ; il s'agit d'une demande normale UseObject pour self.

    # ExecuteClientApiCompatibility appelle bridge.UseObject(bridge.Self). Il n'y a pas de lecture ou d'appui séparé sur l'élément paperdoll ; il s'agit d'une demande normale UseObject pour self.
    If UO.Self() <> 0 Then
        UO.UseSelfPaperdollScroll()
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteClientApiCompatibility appelle bridge.UseObject(bridge.Self). Il n'y a pas de lecture ou d'appui séparé sur l'élément paperdoll ; il s'agit d'une demande normale UseObject pour self.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Utilise le personnage actuel, révélant généralement paperdoll.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que la demande a été complétée
    # serveur.

    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
    UO.UseSelfPaperdollScroll()
    UO.Wait(500)
    UO.Print(UO.Name())
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

---

[ru](API-UO-UseSelfPaperdollScroll) · [en](API-UO-UseSelfPaperdollScroll-en) · [uk](API-UO-UseSelfPaperdollScroll-uk) · [de](API-UO-UseSelfPaperdollScroll-de) · [fr](API-UO-UseSelfPaperdollScroll-fr) · [it](API-UO-UseSelfPaperdollScroll-it) · [es](API-UO-UseSelfPaperdollScroll-es) · [zh-tw](API-UO-UseSelfPaperdollScroll-zh-tw) · [ja](API-UO-UseSelfPaperdollScroll-ja) · [ko](API-UO-UseSelfPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
