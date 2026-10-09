# UO.ShutdownWindows

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Rejette toujours une tentative d'arrêt de Windows à partir du script.

## Syntaxe exacte

```text
UO.ShutdownWindows(state:Any) -> Unit
```

## Paramètres

- `state` — L'argument Legacy est stocké dans la signature, mais n'est pas utilisé : tout appel est bloqué.

## Retour

Aucun résultat normal : NativeSubrutineException avec le message "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

## Comportement

- ExecuteLegacyManualAlias lève immédiatement une exception. Aucun arrêt, redémarrage ou lancement d'un processus externe n'est effectué.
- Les trois exemples montrent délibérément des appels interdits et échouent lors de leur exécution. Ils ne peuvent pas être utilisés comme condition d’un arrêt réussi.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Rejette toujours une tentative d'arrêt de Windows à partir du script.

Aucun résultat normal : NativeSubrutineException avec le message "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Les trois exemples montrent délibérément des appels interdits et échouent lors de leur exécution. Ils ne peuvent pas être utilisés comme condition d’un arrêt réussi.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Rejette toujours une tentative d'arrêt de Windows à partir du script.
#
# Il n'y a pas de résultat normal : NativeSubrutineException avec le message "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Rejette toujours une tentative d'arrêt de Windows à partir du script.

    # Rejette toujours une tentative d'arrêt de Windows à partir du script.
    UO.ShutdownWindows(0)
End Sub
```

**Explication des paramètres et du déroulement:**

- Rejette toujours une tentative d'arrêt de Windows à partir du script.

### Option explicite

```vb
# Option explicite
#
# Rejette toujours une tentative d'arrêt de Windows à partir du script.
#
# Il n'y a pas de résultat normal : NativeSubrutineException avec le message "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # ExecuteLegacyManualAlias lève immédiatement une exception. Pas d'arrêt, pas de redémarrage, pas de démarrage
    # aucun processus externe n'est en cours d'exécution.

    # ExecuteLegacyManualAlias lève immédiatement une exception. Aucun arrêt, redémarrage ou lancement d'un processus externe n'est effectué.
    UO.ShutdownWindows(1)
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias lève immédiatement une exception. Aucun arrêt, redémarrage ou lancement d'un processus externe n'est effectué.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Rejette toujours une tentative d'arrêt de Windows à partir du script.
#
# Il n'y a pas de résultat normal : NativeSubrutineException avec le message "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Les trois exemples montrent délibérément des appels interdits et échouent lors de leur exécution. Leur
    # ne peut pas être utilisé comme condition d’un arrêt réussi.

    # Les trois exemples montrent délibérément des appels interdits et échouent lors de leur exécution. Ils ne peuvent pas être utilisés comme condition d’un arrêt réussi.
    UO.Print("The next command is expected to fail")
    UO.ShutdownWindows(0)
End Sub
```

**Explication des paramètres et du déroulement:**

- Les trois exemples montrent délibérément des appels interdits et échouent lors de leur exécution. Ils ne peuvent pas être utilisés comme condition d’un arrêt réussi.

---

[ru](API-UO-ShutdownWindows) · [en](API-UO-ShutdownWindows-en) · [uk](API-UO-ShutdownWindows-uk) · [de](API-UO-ShutdownWindows-de) · [fr](API-UO-ShutdownWindows-fr) · [it](API-UO-ShutdownWindows-it) · [es](API-UO-ShutdownWindows-es) · [zh-tw](API-UO-ShutdownWindows-zh-tw) · [ja](API-UO-ShutdownWindows-ja) · [ko](API-UO-ShutdownWindows-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
