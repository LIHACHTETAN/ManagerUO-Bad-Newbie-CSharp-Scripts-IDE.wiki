# UO.CloseClientGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ServerSerial が渡された ID と一致するローカル サーバー gump を削除します。

## 正確な構文

```text
UO.CloseClientGump(ID:Any) -> Unit
```

## パラメーター

- `ID` — Integer/数値 ID gump と ServerSerial の比較。これはリスト インデックスでも、local serial でもありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- ServerGumpsUnsafe を繰り返し、すべての一致のスナップショットを取得し、Dispose を呼び出します。 0 ボタンまたはフォームの結果をサーバーに送信しません。一致しない場合は何も変わりません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ServerSerial が渡された ID と一致するローカル サーバー gump を削除します。この段階で、`CloseClientGump` が呼び出されます。 ServerGumpsUnsafe を繰り返し、すべての一致のスナップショットを取得し、Dispose を呼び出します。 0 ボタンまたはフォームの結果をサーバーに送信しません。一致しない場合は何も変わりません。

```csharp
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. CloseClientGump

`CloseClientGump` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void CloseClientGump(int id) => Invoke(() =>
        {
            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())
                gump.Dispose();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CloseClientGump`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 最初の gump を ID で閉じます

```vb
# 最初の gump を ID で閉じます
#
# ServerSerial が渡された ID と一致するローカル サーバー gump を削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # GetGumpID は server ID を提供します。 CloseClientGump は、一致するローカル ウィンドウを削除します。

    # GetGumpID は server ID を提供します。 CloseClientGump は、一致するローカル ウィンドウを削除します。
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- GetGumpID は server ID を提供します。 CloseClientGump は、一致するローカル ウィンドウを削除します。

### 変数からの ID

```vb
# 変数からの ID
#
# ServerSerial が渡された ID と一致するローカル サーバー gump を削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 目的のサーバー gump の ID を指定します。一致しないものは受け入れられません。

    # 目的のサーバー gump の ID を指定します。一致しないものは受け入れられません。
    VAR id = 0x12345678
    UO.CloseClientGump(id)
END SUB
```

**パラメーターと実行の説明:**

- 目的のサーバー gump の ID を指定します。一致しないものは受け入れられません。

### 再閉鎖

```vb
# 再閉鎖
#
# ServerSerial が渡された ID と一致するローカル サーバー gump を削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 最初の Dispose の後、2 回目のクローズでは通常、ウィンドウが見つかりません。

    # 最初の Dispose の後、2 回目のクローズでは通常、ウィンドウが見つかりません。
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CloseClientGump(id)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の Dispose の後、2 回目のクローズでは通常、ウィンドウが見つかりません。

---

[ru](API-UO-CloseClientGump) · [en](API-UO-CloseClientGump-en) · [uk](API-UO-CloseClientGump-uk) · [de](API-UO-CloseClientGump-de) · [fr](API-UO-CloseClientGump-fr) · [it](API-UO-CloseClientGump-it) · [es](API-UO-CloseClientGump-es) · [zh-tw](API-UO-CloseClientGump-zh-tw) · [ja](API-UO-CloseClientGump-ja) · [ko](API-UO-CloseClientGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
