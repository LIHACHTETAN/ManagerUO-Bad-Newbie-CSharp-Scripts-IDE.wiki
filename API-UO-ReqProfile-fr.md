# UO.ReqProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Imprime le texte du caractère profile bien connu.

## Syntaxe exacte

```text
UO.ReqProfile() -> Unit
UO.ReqProfile(mobile:Any) -> Unit
```

## Paramètres

- `mobile` — serial/alias en option. Sans argument - "lasttarget". Il ne s'agit pas d'un profil de paramètres ClassicUO local.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias appelle GetProfile, puis SystemMessage. Bridge.GetProfile envoie RequestProfile, puis vérifie CharacterPanels.Profile.CurrentText pendant jusqu'à 3 secondes avec des pauses 25 ms. Le texte déjà existant peut être renvoyé immédiatement ; avec timeout il affiche un message et donne une ligne vide. Cette commande imprime le texte mais ne le renvoie pas.
- Pour la valeur String, utilisez UO.GetProfile. La présence de texte ne constitue pas une preuve d'un changement de nom réussi ou du statut du personnage.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Imprime le texte du caractère profile bien connu.

ExecuteLegacyManualAlias appelle GetProfile, puis SystemMessage. Bridge.GetProfile envoie RequestProfile, puis vérifie CharacterPanels.Profile.CurrentText pendant jusqu'à 3 secondes avec des pauses 25 ms. Le texte déjà existant peut être renvoyé immédiatement ; avec timeout il affiche un message et donne une ligne vide. Cette commande imprime le texte mais ne le renvoie pas.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. GetProfile

ExecuteLegacyManualAlias appelle GetProfile, puis SystemMessage. Bridge.GetProfile envoie RequestProfile, puis vérifie CharacterPanels.Profile.CurrentText pendant jusqu'à 3 secondes avec des pauses 25 ms. Le texte déjà existant peut être renvoyé immédiatement ; avec timeout il affiche un message et donne une ligne vide. Cette commande imprime le texte mais ne le renvoie pas.

Pour la valeur String, utilisez UO.GetProfile. La présence de texte ne constitue pas une preuve d'un changement de nom réussi ou du statut du personnage.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetProfile`.

#### 3. GetProfile

Pour la valeur String, utilisez UO.GetProfile. La présence de texte ne constitue pas une preuve d'un changement de nom réussi ou du statut du personnage.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetProfile`.

Pour la valeur String, utilisez UO.GetProfile. La présence de texte ne constitue pas une preuve d'un changement de nom réussi ou du statut du personnage.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Imprime le texte du caractère profile bien connu.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Imprime le texte du caractère profile bien connu.

    # Imprime le texte du caractère profile bien connu.
    UO.ReqProfile()
End Sub
```

**Explication des paramètres et du déroulement:**

- Imprime le texte du caractère profile bien connu.

### Option explicite

```vb
# Option explicite
#
# Imprime le texte du caractère profile bien connu.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias appelle GetProfile, puis SystemMessage. Bridge.GetProfile
    # envoie RequestProfile, puis jusqu'à 3 secondes vérifie CharacterPanels.Profile.CurrentText avec
    # met en pause 25 ms. Le texte déjà existant peut être renvoyé immédiatement ; lorsque timeout affiche un message et donne
    # ligne vide. Cette commande imprime le texte mais ne le renvoie pas.

    # ExecuteLegacyManualAlias appelle GetProfile, puis SystemMessage. Bridge.GetProfile envoie RequestProfile, puis vérifie CharacterPanels.Profile.CurrentText pendant jusqu'à 3 secondes avec des pauses 25 ms. Le texte déjà existant peut être renvoyé immédiatement ; avec timeout il affiche un message et donne une ligne vide. Cette commande imprime le texte mais ne le renvoie pas.
    UO.ReqProfile("self")
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias appelle GetProfile, puis SystemMessage. Bridge.GetProfile envoie RequestProfile, puis vérifie CharacterPanels.Profile.CurrentText pendant jusqu'à 3 secondes avec des pauses 25 ms. Le texte déjà existant peut être renvoyé immédiatement ; avec timeout il affiche un message et donne une ligne vide. Cette commande imprime le texte mais ne le renvoie pas.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Imprime le texte du caractère profile bien connu.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Pour la valeur String, utilisez UO.GetProfile. La présence de texte ne constitue pas une preuve
    # changement de nom ou statut de personnage réussi.

    # Pour la valeur String, utilisez UO.GetProfile. La présence de texte ne constitue pas une preuve d'un changement de nom réussi ou du statut du personnage.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReqProfile(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Pour la valeur String, utilisez UO.GetProfile. La présence de texte ne constitue pas une preuve d'un changement de nom réussi ou du statut du personnage.

---

[ru](API-UO-ReqProfile) · [en](API-UO-ReqProfile-en) · [uk](API-UO-ReqProfile-uk) · [de](API-UO-ReqProfile-de) · [fr](API-UO-ReqProfile-fr) · [it](API-UO-ReqProfile-it) · [es](API-UO-ReqProfile-es) · [zh-tw](API-UO-ReqProfile-zh-tw) · [ja](API-UO-ReqProfile-ja) · [ko](API-UO-ReqProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
