# UO.PartyMembersList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste.

## Syntaxe exacte

```text
UO.PartyMembersList() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Membres Array Integer serial de la section locale Party.Members. Les entrées vides/Serial=0 sont exclues. Le tableau est peut-être vide.

## Comportement

- Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste. L'appel ne met pas à jour le groupe depuis le serveur et n'invite pas de membres.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste.

Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste. L'appel ne met pas à jour le groupe depuis le serveur et n'invite pas de membres.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. PartyMembersList

Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste. L'appel ne met pas à jour le groupe depuis le serveur et n'invite pas de membres.

Membres Array Integer serial de la section locale Party.Members. Les entrées vides/Serial=0 sont exclues. Le tableau est peut-être vide.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PartyMembersList`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste.
#
# Membres Array Integer serial de la section locale Party.Members. Entrées vides/Serial=0
# sont exclus. Le tableau est peut-être vide.

Sub Main()
    # Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste.

    # Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste.
    Dim members = UO.PartyMembersList()
    UO.Print(UO.GetArrayLength(members))
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste.

### Option explicite

```vb
# Option explicite
#
# Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste.
#
# Membres Array Integer serial de la section locale Party.Members. Entrées vides/Serial=0
# sont exclus. Le tableau est peut-être vide.

Sub Main()
    # Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste. Défi
    # ne met pas à jour le groupe depuis le serveur et n'invite pas de participants.

    # Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste. L'appel ne met pas à jour le groupe depuis le serveur et n'invite pas de membres.
    Dim members = UO.PartyMembersList()
    If UO.GetArrayLength(members) > 0 Then
        UO.Print(Hex(members[0]))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste. L'appel ne met pas à jour le groupe depuis le serveur et n'invite pas de membres.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Bridge filtre les entrées non vides de Party.Members et les stocke serial dans l'ordre de la liste.
#
# Membres Array Integer serial de la section locale Party.Members. Entrées vides/Serial=0
# sont exclus. Le tableau est peut-être vide.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.PartyMembersList()
    UO.Wait(500)
    Dim after = UO.PartyMembersList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-PartyMembersList) · [en](API-UO-PartyMembersList-en) · [uk](API-UO-PartyMembersList-uk) · [de](API-UO-PartyMembersList-de) · [fr](API-UO-PartyMembersList-fr) · [it](API-UO-PartyMembersList-it) · [es](API-UO-PartyMembersList-es) · [zh-tw](API-UO-PartyMembersList-zh-tw) · [ja](API-UO-PartyMembersList-ja) · [ko](API-UO-PartyMembersList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
