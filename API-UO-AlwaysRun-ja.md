# UO.AlwaysRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のプロファイル ClassicUO の定常実行設定を読み取るか変更します。

## 正確な構文

```text
UO.AlwaysRun() -> Integer
UO.AlwaysRun(enabled:Integer) -> Unit
```

## パラメーター

- `enabled` — `0` は常時実行を無効にします。ゼロ以外の値を指定するとオンになります。

## 戻り値

引数のないフォームは、設定が有効な場合は `1` を返し、それ以外の場合は `0` を返します。引数付きのフォームは `Unit` を返します。

## 動作

- 値は現在のプロファイルから読み取られます。インストールにより `AlwaysRun` が変更され、現在のプロファイルが保存されます。アクティブなプロファイルがない場合、getter は `0` を返し、setter はクライアント ログにエラーを報告し、設定は変更されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. AlwaysRun

現在の ClassicUO プロファイルの定常実行設定を読み取るか変更します。この段階で、`AlwaysRun` が呼び出されます。値は現在のプロファイルから読み取られます。インストールにより `AlwaysRun` が変更され、現在のプロファイルが保存されます。アクティブなプロファイルがない場合、getter は `0` を返し、setter はクライアント ログにエラーを報告し、設定は変更されません。

```csharp
public int AlwaysRun() => bridge.AlwaysRun();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `AlwaysRun`.

#### 2. AlwaysRun

`AlwaysRun` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`AlwaysRun` が呼び出されます。

```csharp
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `AlwaysRun`.

#### 3. AlwaysRun

`AlwaysRun` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int AlwaysRun() => Invoke(() => ProfileManager.CurrentProfile?.AlwaysRun == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `AlwaysRun`.

#### 4. AlwaysRun

`AlwaysRun` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void AlwaysRun(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.AlwaysRun: no active profile");
                return;
            }

            ProfileManager.CurrentProfile.AlwaysRun = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `AlwaysRun`.

外部コマンドの概要: 引数のないフォームは、設定が有効な場合は `1` を返し、それ以外の場合は `0` を返します。引数付きのフォームは `Unit` を返します。


## 使用例

### 設定を読んでください。 1 は、常時実行が有効であることを意味します。

```vb
# 設定を読んでください。 1 は、常時実行が有効であることを意味します。
#
# 現在のプロファイル ClassicUO の定常実行設定を読み取るか変更します。
#
# 引数のないフォームは、設定が有効な場合は `1` を返し、それ以外の場合は `0` を返します。引数付きのフォームは `Unit` を返します。

SUB Main()
    # 設定を読んでください。 1 は、常時実行が有効であることを意味します。

    # 設定を読んでください。 1 は、常時実行が有効であることを意味します。
    VAR isAlwaysRunning = UO.AlwaysRun()
    UO.Print(CStr(isAlwaysRunning))
END SUB
```

**パラメーターと実行の説明:**

- 設定を読んでください。 1 は、常時実行が有効であることを意味します。

### 常時実行を有効にし、現在のプロファイル設定を保存します。

```vb
# 常時実行を有効にし、現在のプロファイル設定を保存します。
#
# 現在のプロファイル ClassicUO の定常実行設定を読み取るか変更します。
#
# 引数のないフォームは、設定が有効な場合は `1` を返し、それ以外の場合は `0` を返します。引数付きのフォームは `Unit` を返します。

SUB Main()
    # 常時実行を有効にし、現在のプロファイル設定を保存します。

    # 常時実行を有効にし、現在のプロファイル設定を保存します。
    UO.AlwaysRun(1)
END SUB
```

**パラメーターと実行の説明:**

- 常時実行を有効にし、現在のプロファイル設定を保存します。

### 常時実行が現在有効になっている場合にのみ無効にします。

```vb
# 常時実行が現在有効になっている場合にのみ無効にします。
#
# 現在のプロファイル ClassicUO の定常実行設定を読み取るか変更します。
#
# 引数のないフォームは、設定が有効な場合は `1` を返し、それ以外の場合は `0` を返します。引数付きのフォームは `Unit` を返します。

SUB Main()
    # 常時実行が現在有効になっている場合にのみ無効にします。

    # 常時実行が現在有効になっている場合にのみ無効にします。
    IF UO.AlwaysRun() <> 0 THEN
        UO.AlwaysRun(0)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 常時実行が現在有効になっている場合にのみ無効にします。

---

[ru](API-UO-AlwaysRun) · [en](API-UO-AlwaysRun-en) · [uk](API-UO-AlwaysRun-uk) · [de](API-UO-AlwaysRun-de) · [fr](API-UO-AlwaysRun-fr) · [it](API-UO-AlwaysRun-it) · [es](API-UO-AlwaysRun-es) · [zh-tw](API-UO-AlwaysRun-zh-tw) · [ja](API-UO-AlwaysRun-ja) · [ko](API-UO-AlwaysRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
