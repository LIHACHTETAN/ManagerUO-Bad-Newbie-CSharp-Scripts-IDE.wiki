# UO.Morph

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Modifie localement graphic du caractère actuel.

## Syntaxe exacte

```text
UO.Morph(type:Integer) -> Unit
UO.Morph(type:String) -> Unit
```

## Paramètres

- `type` — Integer body graphic ou la chaîne type résolue par ResolveType. 0 restaure le graphic enregistré lors du premier Morph ; un nombre non nul est réduit à ushort.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.Morph sans Player ne change rien. Le premier appel stocke _originalGraphic, puis attribue Player.Graphic. Runtime met à jour ticksAnim=Timer même si Player est manquant.
- Il s'agit d'une apparition locale, pas d'une transformation de serveur ou d'un changement de race/compétences disponibles. Les valeurs en dehors de ushort ne sont pas vérifiées par cette fonction bridge et sont converties en bits 16.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Morph

Modifie localement graphic du caractère actuel.

Bridge.Morph sans Player ne change rien. Le premier appel stocke _originalGraphic, puis attribue Player.Graphic. Runtime met à jour ticksAnim=Timer même si Player est manquant.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Morph`.

#### 2. Morph

Bridge.Morph sans Player ne change rien. Le premier appel stocke _originalGraphic, puis attribue Player.Graphic. Runtime met à jour ticksAnim=Timer même si Player est manquant.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Morph`.

Il s'agit d'une apparition locale, pas d'une transformation de serveur ou d'un changement de race/compétences disponibles. Les valeurs en dehors de ushort ne sont pas vérifiées par cette fonction bridge et sont converties en bits 16.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Modifie localement graphic du caractère actuel.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie localement graphic du caractère actuel.

    # Modifie localement graphic du caractère actuel.
    UO.Morph("0x0190")
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie localement graphic du caractère actuel.

### Option explicite

```vb
# Option explicite
#
# Modifie localement graphic du caractère actuel.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge.Morph sans Player ne change rien. Lorsqu'il est appelé pour la première fois, il enregistre _originalGraphic, puis
    # attribue Player.Graphic. Runtime met à jour ticksAnim=Timer même si Player est manquant.

    # Bridge.Morph sans Player ne change rien. Le premier appel stocke _originalGraphic, puis attribue Player.Graphic. Runtime met à jour ticksAnim=Timer même si Player est manquant.
    UO.Morph(0)
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge.Morph sans Player ne change rien. Le premier appel stocke _originalGraphic, puis attribue Player.Graphic. Runtime met à jour ticksAnim=Timer même si Player est manquant.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Modifie localement graphic du caractère actuel.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Il s'agit d'une apparition locale, pas d'une transformation de serveur ou d'un changement de race/compétences disponibles.
    # Les valeurs en dehors de ushort ne sont pas vérifiées par cette fonction bridge et sont converties en bits 16.

    # Il s'agit d'une apparition locale, pas d'une transformation de serveur ou d'un changement de race/compétences disponibles. Les valeurs en dehors de ushort ne sont pas vérifiées par cette fonction bridge et sont converties en bits 16.
    UO.Morph("0x0190")
    UO.Wait(500)
    UO.Morph(0)
End Sub
```

**Explication des paramètres et du déroulement:**

- Il s'agit d'une apparition locale, pas d'une transformation de serveur ou d'un changement de race/compétences disponibles. Les valeurs en dehors de ushort ne sont pas vérifiées par cette fonction bridge et sont converties en bits 16.

---

[ru](API-UO-Morph) · [en](API-UO-Morph-en) · [uk](API-UO-Morph-uk) · [de](API-UO-Morph-de) · [fr](API-UO-Morph-fr) · [it](API-UO-Morph-it) · [es](API-UO-Morph-es) · [zh-tw](API-UO-Morph-zh-tw) · [ja](API-UO-Morph-ja) · [ko](API-UO-Morph-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
