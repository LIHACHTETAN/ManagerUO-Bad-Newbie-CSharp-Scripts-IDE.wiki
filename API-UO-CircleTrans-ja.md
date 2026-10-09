# UO.CircleTrans

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

アクティブなプロファイルの透明度サークル設定を読み取るか変更します。

## 正確な構文

```text
UO.CircleTrans() -> Integer
UO.CircleTrans(enabled:Integer) -> Unit
```

## パラメーター

- `enabled` — Integer: 0 は無効になり、ゼロ以外の値は有効になります。引数がない場合、設定は読み取り専用になります。

## 戻り値

引数なし Integer 1/0;引数付きのフォームは Unit を返します。

## 動作

- プロファイルがない場合に読み取ると、0 が与えられます。プロファイルのないエントリではエラーが出力されます。プロファイルがある場合は、UseCircleOfTransparency を変更してプロファイルを保存します。これはクライアントの視覚的なカスタマイズです。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. CircleTrans

アクティブなプロファイルの透明度サークル設定を読み取るか変更します。この段階で、`CircleTrans` が呼び出されます。プロファイルがない場合に読み取ると、0 が与えられます。プロファイルのないエントリではエラーが出力されます。プロファイルがある場合は、UseCircleOfTransparency を変更してプロファイルを保存します。これはクライアントの視覚的なカスタマイズです。

```csharp
public int CircleTrans() => bridge.CircleTrans();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CircleTrans`.

#### 2. CircleTrans

`CircleTrans` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`CircleTrans` が呼び出されます。

```csharp
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CircleTrans`.

#### 3. CircleTrans

`CircleTrans` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CircleTrans`.

#### 4. CircleTrans

`CircleTrans` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void CircleTrans(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.CircleTrans: no active profile");
                return;
            }
            ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CircleTrans`.

外部コマンドの結果: 引数なし Integer 1/0;引数付きのフォームは Unit を返します。


## 使用例

### 設定の読み取り

```vb
# 設定の読み取り
#
# アクティブなプロファイルの透明度サークル設定を読み取るか変更します。
#
# 引数なし Integer 1/0;引数付きのフォームは Unit を返します。

SUB Main()
    # 読んでもプロフィールは変わりません。

    # 読んでもプロフィールは変わりません。
    VAR enabled = UO.CircleTrans()
    UO.Print(STR(enabled))
END SUB
```

**パラメーターと実行の説明:**

- 読んでもプロフィールは変わりません。

### 透明性を有効にする

```vb
# 透明性を有効にする
#
# アクティブなプロファイルの透明度サークル設定を読み取るか変更します。
#
# 引数なし Integer 1/0;引数付きのフォームは Unit を返します。

SUB Main()
    # 録音では透明サークルがオンのままになります。

    # 録音では透明サークルがオンのままになります。
    UO.CircleTrans(1)
END SUB
```

**パラメーターと実行の説明:**

- 録音では透明サークルがオンのままになります。

### 以前の値を復元する

```vb
# 以前の値を復元する
#
# アクティブなプロファイルの透明度サークル設定を読み取るか変更します。
#
# 引数なし Integer 1/0;引数付きのフォームは Unit を返します。

SUB Main()
    # 保存されたフラグは、一時的な設定変更後に復元されます。

    # 保存されたフラグは、一時的な設定変更後に復元されます。
    VAR previous = UO.CircleTrans()
    UO.CircleTrans(0)
    UO.CircleTrans(previous)
END SUB
```

**パラメーターと実行の説明:**

- 保存されたフラグは、一時的な設定変更後に復元されます。

---

[ru](API-UO-CircleTrans) · [en](API-UO-CircleTrans-en) · [uk](API-UO-CircleTrans-uk) · [de](API-UO-CircleTrans-de) · [fr](API-UO-CircleTrans-fr) · [it](API-UO-CircleTrans-it) · [es](API-UO-CircleTrans-es) · [zh-tw](API-UO-CircleTrans-zh-tw) · [ja](API-UO-CircleTrans-ja) · [ko](API-UO-CircleTrans-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
