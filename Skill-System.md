# Skill System

`skill:execute` を呼び出すことで、様々なスキルを実行できます。

## 基本的な使い方

```mcfunction
data modify storage skill: data set value { ... スキルデータ ... }
function skill:execute
```

`skill: data` Storage にデータをセットしてから `skill:execute` を呼ぶだけです。  
実行後、`skill: data` は自動でリセットされます。

---

## 実装済みスキル一覧

| Skill名 | 概要 |
|---|---|
| `Motion` | エンティティに速度(Motion)を与える |
| `Summon` | 指定MOBを召喚する |
| `Attack` | 攻撃処理 |
| `ChangeNBT` | NBTを変更する |
| `ChangeStatus` | ステータスを変更する |

---

## 🏃 Skill: Motion

エンティティに特定方向への速度を与えます。

```mcfunction
data modify storage skill: data set value {
    Skill: "Motion",
    Direction: [180f, -15f],
    Speed: 1.0d,
    SpeedRange: 0.2d,
    Absolute: 1b
}
function skill:execute
```

### パラメータ

| キー | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| `Skill` | String | ✅ | - | `"Motion"` 固定 |
| `Direction` | List[float] | ✅ | - | `[Yaw, Pitch]` の回転角度 |
| `Speed` | Double | ✅ | - | 速度の強さ |
| `Absolute` | Byte | ❌ | なし（相対） | `1b` で絶対角度指定 |
| `SpeedRange` | Double | ❌ | 0 | 速度ランダム幅（±Range） |

### Direction の例

| Direction | 方向 |
|---|---|
| `[0f, 0f]` | 前方 |
| `[180f, 0f]` | 後方 |
| `[90f, 0f]` | 左 |
| `[-90f, 0f]` | 右 |
| `[0f, -90f]` | 真上 |
| `[0f, 90f]` | 真下 |

---

## 🧟 Skill: Summon

指定したIDのMOBを召喚します。

```mcfunction
data modify storage skill: data set value {
    Skill: "Summon",
    MobID: "001.goblin",
    Count: 3,
    Offset: [0.0, 0.0, 2.0],
    Spread: 1.0
}
function skill:execute
```

### パラメータ

| キー | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| `Skill` | String | ✅ | - | `"Summon"` 固定 |
| `MobID` | String | ✅ | - | MOBの識別子 (例: `"001.goblin"`) |
| `Count` | Int | ❌ | 1 | 召喚数 |
| `Offset` | List[double] | ❌ | `[0,0,0]` | 実行者の視線方向への相対座標 `[^x, ^y, ^z]` |
| `Spread` | Double | ❌ | 0 | 召喚位置からのランダム拡散範囲 |

### 処理フロー

```mermaid
graph TD
    A["skill:summon/execute"] --> B["#count = Count設定"]
    B --> C["skill:summon/loop"]
    C --> D["marker召喚 (tag=SummonPos)"]
    D --> E["実行者のRotationをmarkerに同期"]
    E --> F["Offset適用 (apply_offset マクロ)"]
    F --> G{Spread指定あり?}
    G -->|Yes| H["apply_spread でランダム拡散"]
    G -->|No| I
    H --> I["api:mob/summon 実行"]
    I --> J["marker削除"]
    J --> K["#count - 1"]
    K --> L{#count >= 1?}
    L -->|Yes| C
    L -->|No| M[✅ 完了]
```

---

## 🗡️ Skill: Attack

（詳細はコード参照）

---

## 🔄 Skill: ChangeNBT / ChangeStatus

NBTやステータスを動的に変更します。

（詳細はコード参照）
