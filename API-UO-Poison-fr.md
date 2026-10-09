# UO.Poison

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Utilise la compétence Poisoning, si nécessaire, sur une cible donnée.

## Syntaxe exacte

```text
UO.Poison() -> Unit
UO.Poison(target:Any) -> Unit
```

## Paramètres

- `target` — Alias serial/cible facultatif. Aucun argument - uniquement UseSkill("Poisoning"). Avec argument - UseSkillAtTarget("Poisoning", target).

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- La commande legacy enregistrée n'est pas une résistance au poison ou un état de poison getter. La branche appelle la compétence et la rejette 1/0.
- Dans une forme avec but, UseSkillAtTarget vérifie un serial positif, prépare le but avant de demander la compétence ; si la compétence n'est pas acceptée, annule target. L'empoisonnement de la cible par le serveur n'est pas garanti.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Utilise la compétence Poisoning, si nécessaire, sur une cible donnée.

La commande legacy enregistrée n'est pas une résistance au poison ou un état de poison getter. La branche appelle la compétence et la rejette 1/0.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. UseSkillAtTarget

La commande legacy enregistrée n'est pas une résistance au poison ou un état de poison getter. La branche appelle la compétence et la rejette 1/0.

Dans une forme avec but, UseSkillAtTarget vérifie un serial positif, prépare le but avant de demander la compétence ; si la compétence n'est pas acceptée, annule target. L'empoisonnement de la cible par le serveur n'est pas garanti.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UseSkillAtTarget`.

#### 3. UseSkillCore

Dans une forme avec but, UseSkillAtTarget vérifie un serial positif, prépare le but avant de demander la compétence ; si la compétence n'est pas acceptée, annule target. L'empoisonnement de la cible par le serveur n'est pas garanti.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UseSkillCore`.

Dans une forme avec but, UseSkillAtTarget vérifie un serial positif, prépare le but avant de demander la compétence ; si la compétence n'est pas acceptée, annule target. L'empoisonnement de la cible par le serveur n'est pas garanti.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Utilise la compétence Poisoning, si nécessaire, sur une cible donnée.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Utilise la compétence Poisoning, si nécessaire, sur une cible donnée.

    # Utilise la compétence Poisoning, si nécessaire, sur une cible donnée.
    UO.Poison()
End Sub
```

**Explication des paramètres et du déroulement:**

- Utilise la compétence Poisoning, si nécessaire, sur une cible donnée.

### Option explicite

```vb
# Option explicite
#
# Utilise la compétence Poisoning, si nécessaire, sur une cible donnée.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # La commande legacy enregistrée n'est pas une résistance au poison ou un état getter
    # empoisonnement La branche appelle la compétence et la défausse 1/0.

    # La commande legacy enregistrée n'est pas une résistance au poison ou un état de poison getter. La branche appelle la compétence et la rejette 1/0.
    If UO.Exists("lasttarget") Then
        UO.Poison("lasttarget")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- La commande legacy enregistrée n'est pas une résistance au poison ou un état de poison getter. La branche appelle la compétence et la rejette 1/0.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Utilise la compétence Poisoning, si nécessaire, sur une cible donnée.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans le formulaire avec le but UseSkillAtTarget vérifie le positif serial, prépare le but avant la demande
    # compétence; si la compétence n'est pas acceptée, annule target. L'empoisonnement de la cible par le serveur n'est pas garanti.

    # Dans une forme avec but, UseSkillAtTarget vérifie un serial positif, prépare le but avant de demander la compétence ; si la compétence n'est pas acceptée, annule target. L'empoisonnement de la cible par le serveur n'est pas garanti.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Poison(id)
        UO.Print(UO.Waiting())
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans une forme avec but, UseSkillAtTarget vérifie un serial positif, prépare le but avant de demander la compétence ; si la compétence n'est pas acceptée, annule target. L'empoisonnement de la cible par le serveur n'est pas garanti.

---

[ru](API-UO-Poison) · [en](API-UO-Poison-en) · [uk](API-UO-Poison-uk) · [de](API-UO-Poison-de) · [fr](API-UO-Poison-fr) · [it](API-UO-Poison-it) · [es](API-UO-Poison-es) · [zh-tw](API-UO-Poison-zh-tw) · [ja](API-UO-Poison-ja) · [ko](API-UO-Poison-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
