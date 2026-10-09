# UO.Target

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Annule/définit la cible attendue ou envoie un paquet target explicite.

## Syntaxe exacte

```text
UO.Target() -> Unit
UO.Target(object:Any) -> Unit
UO.Target(targetKey:Any, target:Any) -> Unit
UO.Target(targetKey:Any, target:Any, targetType:Any, type:Any, x:Any, y:Any, z:Any) -> Unit
```

## Paramètres

- `object` — Un argument : serial/alias est défini via WaitTargetObject. Sans arguments - CancelTarget.
- `targetKey` — Dans les formulaires 2/7, les arguments Integer ID target sont demandés, généralement UO.TargetID(). Il est envoyé directement au paquet, ce n'est pas keypress.
- `target` — Formulaire 2 : serial/alias ou "lasttile". Formulaire 7 : objet serial ; "ground" laisse serial=0.
- `targetType` — Formulaire 7 uniquement : type de protocole target, généralement objet 0, 1 tile. Réduit à byte.
- `type` — Formulaire 7 uniquement : graphic et coordonnées mondiales pour tile/objet inconnu ; graphic/X/Y sont réduits à ushort, Z à sbyte. Pour les entity connus, bridge les remplace par les champs réels entity.
- `x` — Formulaire 7 uniquement : graphic et coordonnées mondiales pour tile/objet inconnu ; graphic/X/Y sont réduits à ushort, Z à sbyte. Pour les entity connus, bridge les remplace par les champs réels entity.
- `y` — Formulaire 7 uniquement : graphic et coordonnées mondiales pour tile/objet inconnu ; graphic/X/Y sont réduits à ushort, Z à sbyte. Pour les entity connus, bridge les remplace par les champs réels entity.
- `z` — Formulaire 7 uniquement : graphic et coordonnées mondiales pour tile/objet inconnu ; graphic/X/Y sont réduits à ushort, Z à sbyte. Pour les entity connus, bridge les remplace par les champs réels entity.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Les formulaires sans argument vont dans ExecuteLegacyManualAlias et gèrent la file d'attente. Les formulaires 2/7 appellent directement Target et envoient Send_TargetObject, et non la file d'attente de la cible suivante.
- Sous la forme 2, "lasttile" prend graphic/X/Y/Z de la cible tile enregistrée ; son absence affiche un message. Un alias d'objet inconnu affiche également un message. Le formulaire 7 avec targetType=0 tente de résoudre serial ; les autres types laissent serial=0.
- Bridge.Target ne vérifie pas la correspondance active cursor/targetKey ; passer le ID actuel. N'utilisez pas l'ancien key de la demande précédente. L'appel n'attend pas d'être accepté par le serveur.
- Les formes explicites à 2/7 arguments envoient directement le paquet : un serial négatif devient 0, targetKey est converti en uint ; cette branche n’efface pas le curseur/la file locale et ne modifie pas TicksTarget. TargetToObject/TargetToTile utilisent un autre chemin pour le curseur actif du client.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Annule/définit la cible attendue ou envoie un paquet target explicite.

Les formulaires sans argument vont dans ExecuteLegacyManualAlias et gèrent la file d'attente. Les formulaires 2/7 appellent directement Target et envoient Send_TargetObject, et non la file d'attente de la cible suivante.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. Target

Les formulaires sans argument vont dans ExecuteLegacyManualAlias et gèrent la file d'attente. Les formulaires 2/7 appellent directement Target et envoient Send_TargetObject, et non la file d'attente de la cible suivante.

Sous la forme 2, "lasttile" prend graphic/X/Y/Z de la cible tile enregistrée ; son absence affiche un message. Un alias d'objet inconnu affiche également un message. Le formulaire 7 avec targetType=0 tente de résoudre serial ; les autres types laissent serial=0.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Target`.

#### 3. Target

Sous la forme 2, "lasttile" prend graphic/X/Y/Z de la cible tile enregistrée ; son absence affiche un message. Un alias d'objet inconnu affiche également un message. Le formulaire 7 avec targetType=0 tente de résoudre serial ; les autres types laissent serial=0.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Target`.

Bridge.Target ne vérifie pas la correspondance active cursor/targetKey ; passer le ID actuel. N'utilisez pas l'ancien key de la demande précédente. L'appel n'attend pas d'être accepté par le serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Annule/définit la cible attendue ou envoie un paquet target explicite.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Annule/définit la cible attendue ou envoie un paquet target explicite.

    # Annule/définit la cible attendue ou envoie un paquet target explicite.
    UO.Target("self")
    UO.Print(UO.Waiting())
    UO.Target()
End Sub
```

**Explication des paramètres et du déroulement:**

- Annule/définit la cible attendue ou envoie un paquet target explicite.

### Option explicite

```vb
# Option explicite
#
# Annule/définit la cible attendue ou envoie un paquet target explicite.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Les formulaires sans argument vont dans ExecuteLegacyManualAlias et gèrent la file d'attente. Formulaires 2/7
    # appelez Target directement et envoyez Send_TargetObject, pas la file d'attente de la cible suivante.

    # Les formulaires sans argument vont dans ExecuteLegacyManualAlias et gèrent la file d'attente. Les formulaires 2/7 appellent directement Target et envoient Send_TargetObject, et non la file d'attente de la cible suivante.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "self")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Les formulaires sans argument vont dans ExecuteLegacyManualAlias et gèrent la file d'attente. Les formulaires 2/7 appellent directement Target et envoient Send_TargetObject, et non la file d'attente de la cible suivante.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Annule/définit la cible attendue ou envoie un paquet target explicite.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge.Target ne vérifie pas la correspondance active cursor/targetKey ; passer le ID actuel. Non
    # utilisez l'ancien key de la requête précédente. L'appel n'attend pas d'être accepté par le serveur.

    # Bridge.Target ne vérifie pas la correspondance active cursor/targetKey ; passer le ID actuel. N'utilisez pas l'ancien key de la demande précédente. L'appel n'attend pas d'être accepté par le serveur.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ())
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge.Target ne vérifie pas la correspondance active cursor/targetKey ; passer le ID actuel. N'utilisez pas l'ancien key de la demande précédente. L'appel n'attend pas d'être accepté par le serveur.

---

[ru](API-UO-Target) · [en](API-UO-Target-en) · [uk](API-UO-Target-uk) · [de](API-UO-Target-de) · [fr](API-UO-Target-fr) · [it](API-UO-Target-it) · [es](API-UO-Target-es) · [zh-tw](API-UO-Target-zh-tw) · [ja](API-UO-Target-ja) · [ko](API-UO-Target-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
