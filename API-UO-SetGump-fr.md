# UO.SetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Modifie le champ d'un serveur existant gump.

## Syntaxe exacte

```text
UO.SetGump(gumpId:Any, identifier:Any, key:Any, stateValue:Any) -> Unit
UO.SetGump(identifier:Any, key:Any, stateValue:Any) -> Unit
```

## Paramètres

- `gumpId` — Forme à quatre arguments uniquement : serial/id ou index zéro gump. Formulaire à trois utilisations -1 - sélectionné/dernier gump.
- `identifier` — Chaîne "checkbox", "radio" ou "textentry", la casse n'est pas importante. Un nom non pris en charge ne modifie pas le champ.
- `key` — Integer : premier élément LocalSerial/ID, puis index nul parmi les éléments du type spécifié. Aucun élément - message d'erreur.
- `stateValue` — Pour checkbox/radio : "checked", "true" insensible à la casse ou reconnu non nul. Integer inclut ; l'autre s'éteint. Pour textentry - tout le texte via ToString.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- SetGumpValue appelle TrySetGumpValue ; lorsque 0 affiche un message. Modifie le champ local d'un gump déjà existant et n'enregistre pas hook en attente d'une nouvelle fenêtre.
- La modification de checkbox/textentry n’envoie pas automatiquement de réponse au serveur. Pour répondre, sélectionnez le bouton via SendGumpSelect/WaitGump ; les boutons radio sont traités dans une vue séparée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. SetGump

Modifie le champ d'un serveur existant gump.

SetGumpValue appelle TrySetGumpValue ; lorsque 0 affiche un message. Modifie le champ local d'un gump déjà existant et n'enregistre pas hook en attente d'une nouvelle fenêtre.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SetGump`.

#### 2. SetGumpValue

SetGumpValue appelle TrySetGumpValue ; lorsque 0 affiche un message. Modifie le champ local d'un gump déjà existant et n'enregistre pas hook en attente d'une nouvelle fenêtre.

La modification de checkbox/textentry n’envoie pas automatiquement de réponse au serveur. Pour répondre, sélectionnez le bouton via SendGumpSelect/WaitGump ; les boutons radio sont traités dans une vue séparée.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

La modification de checkbox/textentry n’envoie pas automatiquement de réponse au serveur. Pour répondre, sélectionnez le bouton via SendGumpSelect/WaitGump ; les boutons radio sont traités dans une vue séparée.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TrySetGumpValueUnsafe`.

La modification de checkbox/textentry n’envoie pas automatiquement de réponse au serveur. Pour répondre, sélectionnez le bouton via SendGumpSelect/WaitGump ; les boutons radio sont traités dans une vue séparée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Modifie le champ d'un serveur existant gump.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie le champ d'un serveur existant gump.

    # Modifie le champ d'un serveur existant gump.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("checkbox", 0, 1)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie le champ d'un serveur existant gump.

### Option explicite

```vb
# Option explicite
#
# Modifie le champ d'un serveur existant gump.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # SetGumpValue appelle TrySetGumpValue ; lorsque 0 affiche un message. Modifie déjà le champ local
    # gump existant et n’enregistre pas hook en attente d’une nouvelle fenêtre.

    # SetGumpValue appelle TrySetGumpValue ; lorsque 0 affiche un message. Modifie le champ local d'un gump déjà existant et n'enregistre pas hook en attente d'une nouvelle fenêtre.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump(0, "textentry", 0, "Example")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- SetGumpValue appelle TrySetGumpValue ; lorsque 0 affiche un message. Modifie le champ local d'un gump déjà existant et n'enregistre pas hook en attente d'une nouvelle fenêtre.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Modifie le champ d'un serveur existant gump.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # La modification de checkbox/textentry n’envoie pas automatiquement de réponse au serveur. Pour répondre, sélectionnez
    # bouton via SendGumpSelect/WaitGump ; les boutons radio sont traités dans une vue séparée.

    # La modification de checkbox/textentry n’envoie pas automatiquement de réponse au serveur. Pour répondre, sélectionnez le bouton via SendGumpSelect/WaitGump ; les boutons radio sont traités dans une vue séparée.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("radio", 0, "true")
        UO.SetGump("checkbox", 0, 0)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- La modification de checkbox/textentry n’envoie pas automatiquement de réponse au serveur. Pour répondre, sélectionnez le bouton via SendGumpSelect/WaitGump ; les boutons radio sont traités dans une vue séparée.

---

[ru](API-UO-SetGump) · [en](API-UO-SetGump-en) · [uk](API-UO-SetGump-uk) · [de](API-UO-SetGump-de) · [fr](API-UO-SetGump-fr) · [it](API-UO-SetGump-it) · [es](API-UO-SetGump-es) · [zh-tw](API-UO-SetGump-zh-tw) · [ja](API-UO-SetGump-ja) · [ko](API-UO-SetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
