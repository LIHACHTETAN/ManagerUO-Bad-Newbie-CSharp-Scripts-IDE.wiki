# UO.GumpObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Sélectionne un serveur gump existant pour les appels ultérieurs.

## Syntaxe exacte

```text
UO.GumpObject(gumpId:Any) -> Unit
```

## Paramètres

- `id` — Integer : correspond d'abord à LocalSerial ou ServerSerial, puis à l'index zéro dans la liste actuelle gumps. Ce ne sont pas des boutons ID.
- `gumpId` — Integer : correspond d'abord à LocalSerial ou ServerSerial, puis à l'index zéro dans la liste actuelle gumps. Ce ne sont pas des boutons ID.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable : le gump sélectionné devient null et un message s'affiche.
- Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les index changent lorsque les fenêtres sont ouvertes/fermées ; pour la sélection stable, utilisez le serial/id actuel.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Sélectionne un serveur gump existant pour les appels ultérieurs.

Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable : le gump sélectionné devient null et un message s'affiche.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. SelectGump

Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable : le gump sélectionné devient null et un message s'affiche.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SelectGump`.

Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les index changent lorsque les fenêtres sont ouvertes/fermées ; pour la sélection stable, utilisez le serial/id actuel.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Sélectionne un serveur gump existant pour les appels ultérieurs.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Sélectionne un serveur gump existant pour les appels ultérieurs.

    # Sélectionne un serveur gump existant pour les appels ultérieurs.
    If UO.GumpExists(0) Then
        UO.GumpObject(0)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Sélectionne un serveur gump existant pour les appels ultérieurs.

### Option explicite

```vb
# Option explicite
#
# Sélectionne un serveur gump existant pour les appels ultérieurs.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index
    # 0..count-1. Introuvable : le gump sélectionné devient null et un message s'affiche.

    # Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable : le gump sélectionné devient null et un message s'affiche.
    If UO.GetGumpsCount() > 0 Then
        Dim serial = UO.GetGumpSerial(0)
        UO.GumpObject(serial)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable : le gump sélectionné devient null et un message s'affiche.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Sélectionne un serveur gump existant pour les appels ultérieurs.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les indices changent à l'ouverture/fermeture
    # fenêtres; pour la sélection stable, utilisez le serial/id actuel.

    # Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les index changent lorsque les fenêtres sont ouvertes/fermées ; pour la sélection stable, utilisez le serial/id actuel.
    If UO.GetGumpsCount() > 0 Then
        UO.GumpObject(0)
        UO.Print(UO.LastGump("gumpid"))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les index changent lorsque les fenêtres sont ouvertes/fermées ; pour la sélection stable, utilisez le serial/id actuel.

---

[ru](API-UO-GumpObject) · [en](API-UO-GumpObject-en) · [uk](API-UO-GumpObject-uk) · [de](API-UO-GumpObject-de) · [fr](API-UO-GumpObject-fr) · [it](API-UO-GumpObject-it) · [es](API-UO-GumpObject-es) · [zh-tw](API-UO-GumpObject-zh-tw) · [ja](API-UO-GumpObject-ja) · [ko](API-UO-GumpObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
