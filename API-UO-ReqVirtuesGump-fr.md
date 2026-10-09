# UO.ReqVirtuesGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande la fenêtre des vertus d'un personnage.

## Syntaxe exacte

```text
UO.ReqVirtuesGump() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- RequestVirtuesGump avec Player invoque ReplyGump avec le personnage gumpID=0x1CD, button=1 et serial. Sans Player, il n'y a aucune demande.
- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande la fenêtre des vertus d'un personnage.

RequestVirtuesGump avec Player invoque ReplyGump avec le personnage gumpID=0x1CD, button=1 et serial. Sans Player, il n'y a aucune demande.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. RequestVirtuesGump

RequestVirtuesGump avec Player invoque ReplyGump avec le personnage gumpID=0x1CD, button=1 et serial. Sans Player, il n'y a aucune demande.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RequestVirtuesGump`.

Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande la fenêtre des vertus d'un personnage.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande la fenêtre des vertus d'un personnage.

    # Demande la fenêtre des vertus d'un personnage.
    UO.ReqVirtuesGump()
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande la fenêtre des vertus d'un personnage.

### Option explicite

```vb
# Option explicite
#
# Demande la fenêtre des vertus d'un personnage.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # RequestVirtuesGump avec Player appelle ReplyGump avec gumpID=0x1CD, button=1 et serial
    # personnage. Sans Player, il n'y a pas de demande.

    # RequestVirtuesGump avec Player invoque ReplyGump avec le personnage gumpID=0x1CD, button=1 et serial. Sans Player, il n'y a aucune demande.
    If UO.Self() <> 0 Then
        UO.ReqVirtuesGump()
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- RequestVirtuesGump avec Player invoque ReplyGump avec le personnage gumpID=0x1CD, button=1 et serial. Sans Player, il n'y a aucune demande.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande la fenêtre des vertus d'un personnage.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que la demande a été complétée
    # serveur.

    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
    UO.ReqVirtuesGump()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

---

[ru](API-UO-ReqVirtuesGump) · [en](API-UO-ReqVirtuesGump-en) · [uk](API-UO-ReqVirtuesGump-uk) · [de](API-UO-ReqVirtuesGump-de) · [fr](API-UO-ReqVirtuesGump-fr) · [it](API-UO-ReqVirtuesGump-it) · [es](API-UO-ReqVirtuesGump-es) · [zh-tw](API-UO-ReqVirtuesGump-zh-tw) · [ja](API-UO-ReqVirtuesGump-ja) · [ko](API-UO-ReqVirtuesGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
