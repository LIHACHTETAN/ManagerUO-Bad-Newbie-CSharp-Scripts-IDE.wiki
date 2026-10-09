# UO.SetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Écrit une valeur de chaîne dans Windows registry EasyUO.

## Syntaxe exacte

```text
UO.SetEasyUO(number:Any, value:Any) -> Unit
```

## Paramètres

- `number` — Numéro de valeur Integer, formaté decimal sans préfixe *.
- `value` — Texte via ToString ; enregistré comme transmis.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Sur Windows ouvre/crée HKCU\Software\EasyUO avec autorisation en écriture, SetValue(decimalNumber,value,RegistryValueKind.String). Sur d'autres systèmes d'exploitation, il affiche un message et ne l'enregistre pas.
- Il s'agit d'une entrée permanente externe au registry de l'utilisateur actuel, et non au scoped global runtime et non au jeu serial. Les erreurs d'accès à registry ne sont pas masquées par cette fonction.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. SetEasyUO

Écrit une valeur de chaîne dans Windows registry EasyUO.

Sur Windows ouvre/crée HKCU\Software\EasyUO avec autorisation en écriture, SetValue(decimalNumber,value,RegistryValueKind.String). Sur d'autres systèmes d'exploitation, il affiche un message et ne l'enregistre pas.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SetEasyUO`.

#### 2. SetEasyUO

Sur Windows ouvre/crée HKCU\Software\EasyUO avec autorisation en écriture, SetValue(decimalNumber,value,RegistryValueKind.String). Sur d'autres systèmes d'exploitation, il affiche un message et ne l'enregistre pas.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetEasyUO`.

Il s'agit d'une entrée permanente externe au registry de l'utilisateur actuel, et non au scoped global runtime et non au jeu serial. Les erreurs d'accès à registry ne sont pas masquées par cette fonction.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Écrit une valeur de chaîne dans Windows registry EasyUO.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Écrit une valeur de chaîne dans Windows registry EasyUO.

    # Écrit une valeur de chaîne dans Windows registry EasyUO.
    UO.SetEasyUO(9001, "manual-example")
End Sub
```

**Explication des paramètres et du déroulement:**

- Écrit une valeur de chaîne dans Windows registry EasyUO.

### Option explicite

```vb
# Option explicite
#
# Écrit une valeur de chaîne dans Windows registry EasyUO.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Sur Windows ouvre/crée HKCU\Software\EasyUO avec autorisation en écriture,
    # SetValue(decimalNumber,value,RegistryValueKind.String). Sur d'autres systèmes d'exploitation, il affiche un message et ne le fait pas
    # écrit.

    # Sur Windows ouvre/crée HKCU\Software\EasyUO avec autorisation en écriture, SetValue(decimalNumber,value,RegistryValueKind.String). Sur d'autres systèmes d'exploitation, il affiche un message et ne l'enregistre pas.
    UO.SetEasyUO(9001, "")
End Sub
```

**Explication des paramètres et du déroulement:**

- Sur Windows ouvre/crée HKCU\Software\EasyUO avec autorisation en écriture, SetValue(decimalNumber,value,RegistryValueKind.String). Sur d'autres systèmes d'exploitation, il affiche un message et ne l'enregistre pas.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Écrit une valeur de chaîne dans Windows registry EasyUO.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Il s'agit d'une entrée permanente externe dans registry de l'utilisateur actuel, et non dans scoped global runtime et non
    # jeu serial. Les erreurs d'accès à registry ne sont pas masquées par cette fonction.

    # Il s'agit d'une entrée permanente externe au registry de l'utilisateur actuel, et non au scoped global runtime et non au jeu serial. Les erreurs d'accès à registry ne sont pas masquées par cette fonction.
    UO.SetEasyUO(9001, "manual-example")
    UO.Print(UO.GetEasyUO(9001))
End Sub
```

**Explication des paramètres et du déroulement:**

- Il s'agit d'une entrée permanente externe au registry de l'utilisateur actuel, et non au scoped global runtime et non au jeu serial. Les erreurs d'accès à registry ne sont pas masquées par cette fonction.

---

[ru](API-UO-SetEasyUO) · [en](API-UO-SetEasyUO-en) · [uk](API-UO-SetEasyUO-uk) · [de](API-UO-SetEasyUO-de) · [fr](API-UO-SetEasyUO-fr) · [it](API-UO-SetEasyUO-it) · [es](API-UO-SetEasyUO-es) · [zh-tw](API-UO-SetEasyUO-zh-tw) · [ja](API-UO-SetEasyUO-ja) · [ko](API-UO-SetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
