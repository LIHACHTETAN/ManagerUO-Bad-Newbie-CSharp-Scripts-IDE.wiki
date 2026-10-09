# UO.GetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit une ligne de l'utilisateur Windows registry EasyUO.

## Syntaxe exacte

```text
UO.GetEasyUO(number:Any) -> String
```

## Paramètres

- `number` — Integer/valeur convertie par NumberConversions.ToInt. Forme le nom décimal registry value.

## Retour

String - valeur HKCU\Software\EasyUO\<number> ; s'il n'est pas présent, le nom *<number> est coché. S'il n'y a pas de clé/valeur ou en dehors de Windows, une chaîne vide est renvoyée.

## Comportement

- La lecture ne crée pas de clé et n'accède pas au monde du jeu. L'ancienne interface registry est différente de GetGlobal. L'erreur d'accès au système registry peut se propager ; Il n’y a pas de catch distinct dans bridge.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetEasyUO

Lit une ligne de l'utilisateur Windows registry EasyUO. A ce stade, les `GetEasyUO` sont appelés. La lecture ne crée pas de clé et n'accède pas au monde du jeu. L'ancienne interface registry est différente de la GetGlobal. L'erreur d'accès au système registry peut se propager ; Il n'y a pas de catch distinct dans bridge.

```csharp
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetEasyUO`.

#### 2. GetEasyUO

La méthode `GetEasyUO` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string GetEasyUO(int number)
        {
            if (!OperatingSystem.IsWindows())
            {
                return string.Empty;
            }
            using RegistryKey key = Registry.CurrentUser.OpenSubKey(@"Software\EasyUO", false);
            return key?.GetValue(number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? key?.GetValue("*" + number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? string.Empty;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetEasyUO`.

Résultat de la commande externe : String - valeur HKCU\Software\EasyUO\<number> ; s'il n'est pas présent, le nom *<number> est coché. S'il n'y a pas de clé/valeur ou en dehors de Windows, une chaîne vide est renvoyée.


## Exemples

### Lire l'entrée 1

```vb
# Lire l'entrée 1
#
# Lit une ligne de l'utilisateur Windows registry EasyUO.
#
# String - valeur HKCU\Software\EasyUO\<number> ; s'il n'est pas présent, le nom *<number> est
# coché. S'il n'y a pas de clé/valeur ou en dehors de Windows, une chaîne vide est renvoyée.

SUB Main()
    # Le nom 1 est lu en premier, puis *1.

    # Le nom 1 est lu en premier, puis *1.
    VAR value = UO.GetEasyUO(1)
    UO.Print(value)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le nom 1 est lu en premier, puis *1.

### Vérifier le résultat vide

```vb
# Vérifier le résultat vide
#
# Lit une ligne de l'utilisateur Windows registry EasyUO.
#
# String - valeur HKCU\Software\EasyUO\<number> ; s'il n'est pas présent, le nom *<number> est
# coché. S'il n'y a pas de clé/valeur ou en dehors de Windows, une chaîne vide est renvoyée.

SUB Main()
    # Une chaîne vide ne peut contenir aucune valeur ou un texte vide stocké.

    # Une chaîne vide ne peut contenir aucune valeur ou un texte vide stocké.
    VAR value = UO.GetEasyUO(999)
    IF Len(value) = 0 THEN
        UO.Print('empty')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Une chaîne vide ne peut contenir aucune valeur ou un texte vide stocké.

### Numéro enregistré

```vb
# Numéro enregistré
#
# Lit une ligne de l'utilisateur Windows registry EasyUO.
#
# String - valeur HKCU\Software\EasyUO\<number> ; s'il n'est pas présent, le nom *<number> est
# coché. S'il n'y a pas de clé/valeur ou en dehors de Windows, une chaîne vide est renvoyée.

SUB Main()
    # Le numéro identifie registry value, et non serial de l'objet.

    # Le numéro identifie registry value, et non serial de l'objet.
    VAR number = 2
    VAR value = UO.GetEasyUO(number)
    UO.Print(value)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le numéro identifie registry value, et non serial de l'objet.

---

[ru](API-UO-GetEasyUO) · [en](API-UO-GetEasyUO-en) · [uk](API-UO-GetEasyUO-uk) · [de](API-UO-GetEasyUO-de) · [fr](API-UO-GetEasyUO-fr) · [it](API-UO-GetEasyUO-it) · [es](API-UO-GetEasyUO-es) · [zh-tw](API-UO-GetEasyUO-zh-tw) · [ja](API-UO-GetEasyUO-ja) · [ko](API-UO-GetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
