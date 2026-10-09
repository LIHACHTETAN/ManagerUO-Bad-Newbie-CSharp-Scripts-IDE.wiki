# UO.GetWalkMountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

モード：騎乗での歩行。設定された一歩の間隔をミリ秒で読み取ります。一時的に遅くする前に保存してください。

## 正確な構文

```text
UO.GetWalkMountTimer() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer：200..2000 ミリ秒、初期値 200。設定値であり、Boolean、ping、FPS、serial、実測のサーバー応答時間ではありません。引数はありません。

## 動作

- このモードだけを変更し、残り三つには別の設定があります。呼び出し自体は移動、騎乗、歩行と走行の選択を行いません。
- このクライアントの手動移動、地図経路、スクリプトで共有される設定です。一時変更は保存して元に戻し、複数の処理から同時に変更しないでください。
- サーバーの速度モードや飛行状態も移動モードに影響します。障害物、旋回、確認応答や通信遅延で実際の所要時間は増えます。フレーム落ちを補う高速なパケット連送は行いません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数：呼び出しから結果まで

モード：騎乗での歩行。設定された一歩の間隔をミリ秒で読み取ります。一時的に遅くする前に保存してください。

#### 1. ExecuteClientApiCompatibility

state.WalkMountTimer

対応する状態プロパティを読み、送信や待機は行いません。状態の復元時にも下限を適用します。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ExecuteClientApiCompatibility`.

PlayerMobile.Walk は間隔、キュー制限、次の要求が許可される時刻を確認します。FPS が高くても間隔は短くなりません。設定自体は移動パケットを送りません。


## 使用例

### 現在の間隔を読む

```vb
# 現在の間隔を読む
#
# モード：騎乗での歩行。設定された一歩の間隔をミリ秒で読み取ります。一時的に遅くする前に保存してください。
#
# Integer：200..2000 ミリ秒、初期値 200。設定値であり、Boolean、ping、FPS、serial、実測のサーバー応答時間ではありません。引数はありません。

SUB Main()
    # 引数なし。delayMs はこのモードだけの設定間隔です。

    # 引数なし。delayMs はこのモードだけの設定間隔です。
    VAR delayMs = UO.GetWalkMountTimer()
    UO.Print(CStr(delayMs))
END SUB
```

**パラメーターと実行の説明:**

- 引数なし。delayMs はこのモードだけの設定間隔です。

### 五歩の遅延を見積もる

```vb
# 五歩の遅延を見積もる
#
# モード：騎乗での歩行。設定された一歩の間隔をミリ秒で読み取ります。一時的に遅くする前に保存してください。
#
# Integer：200..2000 ミリ秒、初期値 200。設定値であり、Boolean、ping、FPS、serial、実測のサーバー応答時間ではありません。引数はありません。

SUB Main()
    # steps=5 は例のローカル変数です。積は設定間隔の寄与だけを見積もり、到着時間の保証や経路タイムアウトではありません。

    # steps=5 は例のローカル変数です。積は設定間隔の寄与だけを見積もり、到着時間の保証や経路タイムアウトではありません。
    VAR steps = 5
    VAR delayMs = UO.GetWalkMountTimer()
    VAR estimateMs = steps * delayMs
    UO.Print(CStr(estimateMs))
END SUB
```

**パラメーターと実行の説明:**

- steps=5 は例のローカル変数です。積は設定間隔の寄与だけを見積もり、到着時間の保証や経路タイムアウトではありません。

### 標準速度に戻す

```vb
# 標準速度に戻す
#
# モード：騎乗での歩行。設定された一歩の間隔をミリ秒で読み取ります。一時的に遅くする前に保存してください。
#
# Integer：200..2000 ミリ秒、初期値 200。設定値であり、Boolean、ping、FPS、serial、実測のサーバー応答時間ではありません。引数はありません。

SUB Main()
    # Value=200 ミリ秒でこのモードを標準に戻します。経路は開始せず、他のモードも変更しません。

    # Value=200 ミリ秒でこのモードを標準に戻します。経路は開始せず、他のモードも変更しません。
    VAR previous = UO.GetWalkMountTimer()
    IF previous > 200 THEN
        UO.SetWalkMountTimer(200)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Value=200 ミリ秒でこのモードを標準に戻します。経路は開始せず、他のモードも変更しません。

---

[ru](API-UO-GetWalkMountTimer) · [en](API-UO-GetWalkMountTimer-en) · [uk](API-UO-GetWalkMountTimer-uk) · [de](API-UO-GetWalkMountTimer-de) · [fr](API-UO-GetWalkMountTimer-fr) · [it](API-UO-GetWalkMountTimer-it) · [es](API-UO-GetWalkMountTimer-es) · [zh-tw](API-UO-GetWalkMountTimer-zh-tw) · [ja](API-UO-GetWalkMountTimer-ja) · [ko](API-UO-GetWalkMountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
