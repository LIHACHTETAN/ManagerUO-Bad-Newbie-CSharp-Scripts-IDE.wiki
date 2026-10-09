# UO.DropDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

アイテム転送で使用される GrabDelay runtime 遅延を読み取るか変更します。

## 正確な構文

```text
UO.DropDelay() -> Any
UO.DropDelay(value:Any) -> Any
```

## パラメーター

- `value` — ミリ秒単位のオプションの遅延。 bridge は 50..10000 に制限されます。

## 戻り値

引数なしの Integer と現在の GrabDelay。入力フォームは Unit を返しますが、両方のフォームのメタデータには Any が含まれています。

## 動作

- SetDropDelay および GetDropDelay は State.GrabDelay を使用します。この設定では、サーバーによる転送の完了の確認ではなく、クライアントによる転送の遅延を指定します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

アイテム転送で使用される GrabDelay runtime 遅延を読み取るか変更します。この段階では、`SetDropDelay`、`GetDropDelay` が呼び出されます。 SetDropDelay および GetDropDelay は State.GrabDelay を使用します。この設定では、サーバーによる転送の完了の確認ではなく、クライアントによる転送の遅延を指定します。

```csharp
case "dropdelay":
                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }
                    return new InjectionValue(bridge.GetDropDelay());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. SetDropDelay

`SetDropDelay` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。 `GrabDelay` のステータスが読み取られるか変更されます。

```csharp
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetDropDelay`.

#### 3. GetDropDelay

`GetDropDelay` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。 `GrabDelay` のステータスが読み取られるか変更されます。

```csharp
public int GetDropDelay() => State.GrabDelay;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetDropDelay`.

外部コマンドの結果: 引数 Integer なし、現在の GrabDelay。入力フォームは Unit を返しますが、両方のフォームのメタデータには Any が含まれています。


## 使用例

### 読み取り遅延

```vb
# 読み取り遅延
#
# アイテム転送で使用される GrabDelay runtime 遅延を読み取るか変更します。
#
# 引数なしの Integer と現在の GrabDelay。入力フォームは Unit を返しますが、両方のフォームのメタデータには Any が含まれています。

SUB Main()
    # 読み取りはミリ秒を返します。

    # 読み取りはミリ秒を返します。
    VAR ms = UO.DropDelay()
    UO.Print(STR(ms))
END SUB
```

**パラメーターと実行の説明:**

- 読み取りはミリ秒を返します。

### 遅延を設定する

```vb
# 遅延を設定する
#
# アイテム転送で使用される GrabDelay runtime 遅延を読み取るか変更します。
#
# 引数なしの Integer と現在の GrabDelay。入力フォームは Unit を返しますが、両方のフォームのメタデータには Any が含まれています。

SUB Main()
    # このエントリは 250 ミリ秒を設定します。

    # このエントリは 250 ミリ秒を設定します。
    UO.DropDelay(250)
END SUB
```

**パラメーターと実行の説明:**

- このエントリは 250 ミリ秒を設定します。

### 下枠

```vb
# 下枠
#
# アイテム転送で使用される GrabDelay runtime 遅延を読み取るか変更します。
#
# 引数なしの Integer と現在の GrabDelay。入力フォームは Unit を返しますが、両方のフォームのメタデータには Any が含まれています。

SUB Main()
    # ゼロは 50 ミリ秒に制限され、その後は前の値が復元されます。

    # ゼロは 50 ミリ秒に制限され、その後は前の値が復元されます。
    VAR previous = UO.DropDelay()
    UO.DropDelay(0)
    UO.Print(STR(UO.DropDelay()))
    UO.DropDelay(previous)
END SUB
```

**パラメーターと実行の説明:**

- ゼロは 50 ミリ秒に制限され、その後は前の値が復元されます。

---

[ru](API-UO-DropDelay) · [en](API-UO-DropDelay-en) · [uk](API-UO-DropDelay-uk) · [de](API-UO-DropDelay-de) · [fr](API-UO-DropDelay-fr) · [it](API-UO-DropDelay-it) · [es](API-UO-DropDelay-es) · [zh-tw](API-UO-DropDelay-zh-tw) · [ja](API-UO-DropDelay-ja) · [ko](API-UO-DropDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
