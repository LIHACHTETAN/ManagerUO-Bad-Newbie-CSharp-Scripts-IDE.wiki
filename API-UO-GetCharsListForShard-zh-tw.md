# UO.GetCharsListForShard

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回客戶端已知的目前shard的角色名稱。

## 完整語法

```text
UO.GetCharsListForShard() -> Any
```

## 參數

沒有參數。

## 傳回值

Array線。沒有已知的名稱，目前字元是空數組。

## 行為

- 管理器會話讀取 SessionControl.Characters。對於account/server，standalone先使用LastCharacterManager；如果列表為空，則讀取不帶空名稱的 LoginScene.Characters；那麼目前的 Player.Name 被用作唯一的元素。
- 這些都是當地有名的名字；該命令不會向伺服器請求完整列表，也不保證快取的新鮮度。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

傳回客戶端已知的目前shard的角色名稱。此階段稱為`GetCharactersForCurrentShard`。管理器會話讀取 SessionControl.Characters。 standalone先用LastCharacterManager為account/server；如果列表為空，則讀取不帶空名稱的 LoginScene.Characters；那麼目前的 Player.Name 被用作唯一的元素。這些都是當地有名的名字；該命令不會向伺服器請求完整列表，也不保證快取的新鮮度。

```csharp
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. StringArray

`StringArray` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `StringArray`.

#### 3. StringArray

`StringArray` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `StringArray`.

#### 4. GetCharactersForCurrentShard

`GetCharactersForCurrentShard` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`ResolveProfileServerName`。

```csharp
public string[] GetCharactersForCurrentShard() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
                return session.Characters;
            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string server = _world.ResolveProfileServerName();
            string[] known = LastCharacterManager.GetKnownCharacters(account, server);
            if (known.Length != 0)
                return known;

            LoginScene loginScene = Client.Game?.GetScene<LoginScene>();
            if (loginScene?.Characters != null)
            {
                string[] current = loginScene.Characters
                    .Where(name => !string.IsNullOrWhiteSpace(name))
                    .ToArray();
                if (current.Length != 0)
                    return current;
            }

            string currentName = _world.Player?.Name ?? string.Empty;
            return string.IsNullOrWhiteSpace(currentName)
                ? Array.Empty<string>()
                : new[] { currentName };
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetCharactersForCurrentShard`.

外部指令的結果：Array 行。沒有已知的名稱，目前字元是空數組。


## 範例

### 列印姓名

```vb
# 列印姓名
#
# 傳回客戶端已知的目前shard的角色名稱。
#
# Array線。沒有已知的名稱，目前字元是空數組。

SUB Main()
    # 此循環對已知名稱的實際數組進行操作。

    # 此循環對已知名稱的實際數組進行操作。
    VAR names = UO.GetCharsListForShard()
    FOR i = 0 TO GetArrayLength(names)-1
        UO.Print(names[i])
    NEXT
END SUB
```

**參數與執行說明:**

- 此循環對已知名稱的實際數組進行操作。

### 第一個已知的名字

```vb
# 第一個已知的名字
#
# 傳回客戶端已知的目前shard的角色名稱。
#
# Array線。沒有已知的名稱，目前字元是空數組。

SUB Main()
    # 0 索引僅用於非空數組。

    # 0 索引僅用於非空數組。
    VAR names = UO.GetCharsListForShard()
    IF GetArrayLength(names) > 0 THEN
        UO.Print(names[0])
    END IF
END SUB
```

**參數與執行說明:**

- 0 索引僅用於非空數組。

### 姓名數量

```vb
# 姓名數量
#
# 傳回客戶端已知的目前shard的角色名稱。
#
# Array線。沒有已知的名稱，目前字元是空數組。

SUB Main()
    # 清單大小並不表示伺服器上的帳戶槽數。

    # 清單大小並不表示伺服器上的帳戶槽數。
    VAR names = UO.GetCharsListForShard()
    UO.Print(STR(GetArrayLength(names)))
END SUB
```

**參數與執行說明:**

- 清單大小並不表示伺服器上的帳戶槽數。

---

[ru](API-UO-GetCharsListForShard) · [en](API-UO-GetCharsListForShard-en) · [uk](API-UO-GetCharsListForShard-uk) · [de](API-UO-GetCharsListForShard-de) · [fr](API-UO-GetCharsListForShard-fr) · [it](API-UO-GetCharsListForShard-it) · [es](API-UO-GetCharsListForShard-es) · [zh-tw](API-UO-GetCharsListForShard-zh-tw) · [ja](API-UO-GetCharsListForShard-ja) · [ko](API-UO-GetCharsListForShard-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
