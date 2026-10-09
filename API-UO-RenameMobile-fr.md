# UO.RenameMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande un changement de nom de personnage/animal.

## Syntaxe exacte

```text
UO.RenameMobile(MobID:Any, NewName:Any) -> Unit
```

## Paramètres

- `mobile` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `MobID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `newName` — Texte via ToString ; enregistré comme transmis.
- `NewName` — Texte via ToString ; enregistré comme transmis.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- La commande est serial, puis le nouveau nom. Bridge.RenameMobile appelle GameActions.Rename(serial, name). API ne vérifie pas CanChangeName et ne modifie pas le Name local lui-même.
- Le serveur vérifie l'autorisation de renommer. Pour les animaux de compagnie, vérifiez d'abord MobileCanBeRenamed ; la demande ne garantit pas l'acceptation du nom.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande un changement de nom de personnage/animal.

La commande est serial, puis le nouveau nom. Bridge.RenameMobile appelle GameActions.Rename(serial, name). API ne vérifie pas CanChangeName et ne modifie pas le Name local lui-même.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. RenameMobile

La commande est serial, puis le nouveau nom. Bridge.RenameMobile appelle GameActions.Rename(serial, name). API ne vérifie pas CanChangeName et ne modifie pas le Name local lui-même.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RenameMobile`.

Le serveur vérifie l'autorisation de renommer. Pour les animaux de compagnie, vérifiez d'abord MobileCanBeRenamed ; la demande ne garantit pas l'acceptation du nom.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande un changement de nom de personnage/animal.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande un changement de nom de personnage/animal.

    # Demande un changement de nom de personnage/animal.
    Dim id = UO.GetSerial("lasttarget")
    If UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Companion")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande un changement de nom de personnage/animal.

### Option explicite

```vb
# Option explicite
#
# Demande un changement de nom de personnage/animal.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # La commande est serial, puis le nouveau nom. Bridge.RenameMobile appelle GameActions.Rename(serial,
    # name). API ne vérifie pas CanChangeName et ne modifie pas le Name local lui-même.

    # La commande est serial, puis le nouveau nom. Bridge.RenameMobile appelle GameActions.Rename(serial, name). API ne vérifie pas CanChangeName et ne modifie pas le Name local lui-même.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) And UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Guardian")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- La commande est serial, puis le nouveau nom. Bridge.RenameMobile appelle GameActions.Rename(serial, name). API ne vérifie pas CanChangeName et ne modifie pas le Name local lui-même.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande un changement de nom de personnage/animal.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Le serveur vérifie l'autorisation de renommer. Pour les animaux de compagnie, vérifiez d'abord MobileCanBeRenamed ;
    # la demande ne garantit pas l'acceptation du nom.

    # Le serveur vérifie l'autorisation de renommer. Pour les animaux de compagnie, vérifiez d'abord MobileCanBeRenamed ; la demande ne garantit pas l'acceptation du nom.
    RenamePet(UO.GetSerial("lasttarget"), "Companion")
End Sub

Sub RenamePet(id, name)
    # La vérification des attributs locaux permet l'envoi de la demande
    If UO.MobileCanBeRenamed(id) And Len(name) > 0 Then
        UO.RenameMobile(id, name)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Le serveur vérifie l'autorisation de renommer. Pour les animaux de compagnie, vérifiez d'abord MobileCanBeRenamed ; la demande ne garantit pas l'acceptation du nom.

---

[ru](API-UO-RenameMobile) · [en](API-UO-RenameMobile-en) · [uk](API-UO-RenameMobile-uk) · [de](API-UO-RenameMobile-de) · [fr](API-UO-RenameMobile-fr) · [it](API-UO-RenameMobile-it) · [es](API-UO-RenameMobile-es) · [zh-tw](API-UO-RenameMobile-zh-tw) · [ja](API-UO-RenameMobile-ja) · [ko](API-UO-RenameMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
