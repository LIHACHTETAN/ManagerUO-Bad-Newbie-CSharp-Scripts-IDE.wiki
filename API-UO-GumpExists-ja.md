# UO.GumpExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

1 つのセレクターまたは serial/GumpID の正確なペアを使用して、サーバー ガンプの存在を確認します。

## 正確な構文

```text
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
UO.GumpExists(id:Any) -> Integer
```

## パラメーター

- `id` — 1 つの引数の形式: 数値 serial、GumpID、または 0 のインデックス。 -1 はここで最後のガンプを選択しません。
- `firstId` — 2 つの引数形式: 数値 32 ビット serial (最上位ビットの負の Integer を含む)。
- `secondId` — 2 つの引数形式: 正確な 32 ビット GumpID。 wildcard ではなく、0 が正確な番号です。 -1 のみが、serial/GumpID/index として単一引数チェック firstId に戻ります。

## 戻り値

Integer — 1 (対応するウィンドウが現在存在する場合)。それ以外の場合は0。インデックス、serial、または一致の数は返されません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。
- このチェックではウィンドウの選択や予約は行われません。 ID ペアは全体としてチェックされます。最上位ビットの ID はフィルターを無効にしません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. GumpExists

1 つのセレクターまたは serial/GumpID の正確なペアを使用して、サーバー ガンプの存在を確認します。

登録フォーム:
```text
UO.GumpExists(id:Any) -> Integer
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
```

アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。

テストされたフラグメント C#:
```csharp
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GumpExists`.

#### 2. GumpExists

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックではウィンドウの選択や予約は行われません。 ID ペアは全体としてチェックされます。最上位ビットを持つ ID はフィルターを無効にしません。

テストされたフラグメント C#:
```csharp
public int GumpExists(InjectionValue firstId, InjectionValue secondId)
            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GumpExists`.

#### 3. GumpExists

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックではウィンドウの選択や予約は行われません。 ID ペアは全体としてチェックされます。最上位ビットを持つ ID はフィルターを無効にしません。

テストされたフラグメント C#:
```csharp
public int GumpExists(int firstId, int secondId) => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (secondId != -1)
            {
                return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0;
            }
            return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId)
                || firstId >= 0 && firstId < gumps.Count ? 1 : 0;
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GumpExists`.

Integer — 1 (対応するウィンドウが現在存在する場合)。それ以外の場合は0。インデックス、serial、または一致の数は返されません。


## 使用例

### 既知のIDを確認してください

```vb
# 既知のIDを確認してください
#
# 1 つのセレクターまたは serial/GumpID の正確なペアを使用して、サーバー ガンプの存在を確認します。
#
# Integer — 1、対応するウィンドウが現在存在する場合。それ以外の場合は0。インデックスを返さない
# serial または一致の数。

SUB Main()
    # 0x87654321 - 目的の GumpID または serial。 1 つの引数では、これらの ID スペースを区別しません。

    VAR exists = UO.GumpExists(0x87654321)
    UO.Print(STR(exists))
END SUB
```

**パラメーターと実行の説明:**

- 0x87654321 - 目的の GumpID または serial。 1 つの引数では、これらの ID スペースを区別しません。

### 正確なペアを確認する

```vb
# 正確なペアを確認する
#
# 1 つのセレクターまたは serial/GumpID の正確なペアを使用して、サーバー ガンプの存在を確認します。
#
# Integer — 1、対応するウィンドウが現在存在する場合。それ以外の場合は0。インデックスを返さない
# serial または一致の数。

SUB Main()
    # 最初の番号は serial、2 番目の番号は GumpID です。符号付き Integer では両方とも負ですが、比較
    # すべての 32 ビットを保存します。

    VAR exists = UO.GumpExists(0x87654321, 0x98765432)
    IF exists THEN
        UO.Print('Matching pair exists')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の番号は serial、2 番目の番号は GumpID です。符号付き Integer では両方とも負ですが、比較ではすべての 32 ビットが保持されます。

### 保存されたIDを確認する

```vb
# 保存されたIDを確認する
#
# 1 つのセレクターまたは serial/GumpID の正確なペアを使用して、サーバー ガンプの存在を確認します。
#
# Integer — 1、対応するウィンドウが現在存在する場合。それ以外の場合は0。インデックスを返さない
# serial または一致の数。

SUB Main()
    # info[0]/info[1]は同じ画像に属します。 exists=1 は、ペアが現在利用可能であることを意味します。またまた
    # 同じペアで開いているウィンドウは、前のウィンドウと変わりません。

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR exists = UO.GumpExists(info[0], info[1])
        UO.Print(STR(exists))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- info[0]/info[1]は同じ画像に属します。 exists=1 は、ペアが現在利用可能であることを意味します。同じペアで再度開いたウィンドウは、前のウィンドウと変わりません。

---

[ru](API-UO-GumpExists) · [en](API-UO-GumpExists-en) · [uk](API-UO-GumpExists-uk) · [de](API-UO-GumpExists-de) · [fr](API-UO-GumpExists-fr) · [it](API-UO-GumpExists-it) · [es](API-UO-GumpExists-es) · [zh-tw](API-UO-GumpExists-zh-tw) · [ja](API-UO-GumpExists-ja) · [ko](API-UO-GumpExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
