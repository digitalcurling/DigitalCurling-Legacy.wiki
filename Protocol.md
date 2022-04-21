⚠️ **このページは近く変更される予定です．**

⚠️ **このページはv3についてのページです．v2のプロトコルについては[ここ](https://github.com/digitalcurling/DigitalCurling/blob/df9981c71730a249cf34252d102f7d0a54fd92e5/DCP.md)を参照ください．**

---

# Digital Curling JSON Protocol v1

⚠️ プロトコルのパースはライブラリで行うことができます．ライブラリを使う限りではこのプロトコル仕様書を読む必要はありません．

- 通常ルール(ミックスダブルスでないルール)のみに対応しています
  - ミックスダブルスルールはv2以降対応予定です
- 延長戦あり
- コンシードあり
- 時間制限負けあり
- ショットの初速(速さ，角度)がランダムにブレます
  - 速さ成分と角度成分にそれぞれ異なる分散の正規分布乱数(平均は0)が加算されます
- エンドが255になった際に強制的に引き分けになります

# 通信の流れ (クライアント側)

- `>>` はサーバーからクライアントへのメッセージ
- `<<` はクライアントからサーバーへのメッセージ

```
通信開始

>> dc
<< dc_ok

>> is_ready
<< ready_ok

>> new_game

while true:  # ターン毎にループします(相手のターンも含みます)
    >> update

    if ゲーム終了:
        break while loop

    if 自分のターン:
        << move

>> game_over

通信終了(クライアント側から接続を解除する)
```

# メッセージのフォーマット

- すべてのメッセージは[JSON](https://www.json.org/json-ja.html)形式をとります
- 文字コードはUTF-8です
- **一つひとつのメッセージは1行で送られ，改行文字で区別されます．**
  改行文字が無いとメッセージの送受信の途中と判断されるため，**各メッセージの末尾には必ず改行文字を付与してください．**
  なお，下記の例では改行して見やすくしていますが，実際のプロトコルではメッセージ途中での改行は行わないでください
- **メッセージ内のJSONにはコメント(`/**/`, `//`)を付与しないでください**

実際のメッセージは下記のようになります(下記はメッセージ`dc`の例)．**メッセージの最後には改行文字が付きます．**

```
{"cmd":"dc","version":1}
```

# メッセージの詳細

## dc

(Server -> Client) プロトコルバージョンの確認を行います．

- `["cmd"]` (string): メッセージID．`"dc"`
- `["version"]` (int): プロトコルバージョン．デジタルカーリングのバージョンではありません．現在は`1`

```json
{
    "cmd": "dc",
    "version": 1
}
```

## dc_ok

(Client -> Server) プロトコルバージョンを確認できたことを示します．

`dc_ok`は10秒以内に返さないとタイムアウトになります．

- `["cmd"]` (string): メッセージID．`"dc_ok"`
- `["version"]` (int): プロトコルのバージョン．メッセージ`dc`の`["version"]`と同じ値を指定してください

```json
{
    "cmd": "dc_ok",
    "version": 1
}
```

## is_ready

(Server -> Client) 試合のルールを示し，示した設定でプレイできるかを確認します．

クライアントは示された設定でプレイできない(対応していない)場合，通信を切断してください．

- `["cmd"]` (string): メッセージID．`"is_ready"`
- `["game_id"]` (string): ゲームのID
- `["rule"]` (string): カーリングのルール．現在は`"normal"`(通常ルール)のみ
- `["game_setting"]` (object): `digital_curling::game::Setting`に対応します
  - `["randomize_initial_shot_velocity"]` (bool): ショットの初速にランダムなブレが発生する場合`true`です
  - `["end"]` (int): 試合のエンド数(延長戦には関与しません)
  - `["sheet_width"]` (float): アイスシートの横幅です．実際のカーリングではアイスシートの横幅はカーリング場によって異なるため，変更できるようにしています
  - `["five_rock_rule"]` (bool): ファイブロックルールを適用する場合`true`です
  - `["max_shot_speed"]` (float): ショットの初速の大きさの最大値です．これ以上初速の大きいショットはこの初速にクランプされます
  - `["shot_randomizer"]` (object): ショットに乱数を与えるアルゴリズムです`digital_curling::game::random::IShotRandomizer`に対応します．[参照](#shot_randomizer)
- `["simulator_setting"]` (object): `digital_curling::simulation::ISimulatorSetting`に対応します．[参照](#simulator_setting)
- `["team"]` (int): このクライアントのチームID(`0`または`1`)．`0`のクライアントは最初のエンドで先攻のクライアント，`1`のクライアントは最初のエンドで後攻のクライアントです
- `["time_limit"]` (int): エクストラでないエンドすべての制限時間
- `["extra_time_limit"]` (int): エクストラエンド(1エンド)毎の制限時間

```json
{
    "cmd": "is_ready",
    "game_id": "20210913_142014_000",
    "rule": "normal",
    "game_setting" : {
        "randomize_initial_shot_velocity": true,
        "end": 10,
        "sheet_width": 4.75,
        "five_rock_rule": true,
        "max_shot_speed": 3.0,
        "shot_randomizer": {
            "type": "random_seed_normal_dist",
            "stddev_speed": 0.001,
            "stddev_angle": 0.001
        }
    },
    "simulator_setting": {
        "type": "fcv1",
        "seconds_per_frame": 0.001
    },
    "team": 0,
    "time_limit": 2280,
    "extra_time_limit": 270
}
```

### shot_randomizer

#### normal_dist

ショットの速さと角度に正規分布に基づく乱数を加えるアルゴリズムです．
`digital_curling::game::random::NormalDistShotRandomizer`に対応します．

- `["type"]` (string): `"normal_dist"`
- `["seed"]` (int): シード値
- `["stddev_speed"]` (float): 速さの標準偏差
- `["stddev_angle"]` (float): 角度の標準偏差

#### random_seed_normal_dist

ショットの速さと角度に正規分布に基づく乱数を加えるアルゴリズム(シードがランダム)です．`digital_curling::game::random::RandomSeedNormalDistShotRandomizer`に対応します．

- `["type"]` (string): `"random_seed_normal_dist"`
- `["stddev_speed"]` (float): 速さの標準偏差
- `["stddev_angle"]` (float): 角度の標準偏差

### simulator_setting

#### fcv1

Friction-CurlVeloctyモデルのシミュレータです．アルゴリズムについては後で追記します．
`digital_curling::simulation::SimulatorFCV1Setting`に対応します．

- `["type"]` (string): `"fcv1"`
- `["seconds_per_frame"]` (float): 1フレームの秒数

## ready_ok

(Client -> Server) 示されたゲームルールでプレイ可能であることを示します．

`is_ready`受信から`ready_ok`送信までの時間制限は設けていませんので，
対戦開始前の時間のかかる処理(データベースを読み込むなど)を行う場合，ここで行うのが良いと思います
(両クライアントの`ready_ok`送信後は速やかにゲームが開始され，ゲーム開始後は時間制限負けがあります)．

- `["cmd"]` (string): メッセージID．`"ready_ok"`
- `["name"]` (string): チーム名(AI名)

```json
{
    "cmd": "ready_ok",
    "name": "team name"
}
```

## new_game 

(Server -> Client) 試合開始の合図です．

試合は両クライアントの`ready_ok`送信後に速やかに開始されます．

- `["cmd"]` (string): メッセージID．`"new_game"`
- `["teams"]` (array): 各チームの情報
  - `[0]`, `[1]` (object): チーム0，チーム1に対応します
    - `["name"]` (string): チーム名

```json
{
    "cmd": "new_game",
    "teams": [
        {
            "name": "team 0 name"
        },
        {
            "name": "team 1 name"
        }
    ]
}
```

## update

(Server -> Client) ターンごとにサーバーから送信される，盤面情報や前回のショットの情報です．

このメッセージは相手，自分のターンを問わずに送信されます．クライアントは情報を読み取り，自分のターンであるかを判断して，自分のターンである場合は後述の`move`を送信します．

- `["cmd"]` (string): メッセージID
- `["state"]` (object): ターンごとのゲーム状態を表します．`digital_curling::game::State`に対応します
  - `["stone_positions"]` (array): すべてのストーンの位置
    - `[0]`, ..., `[15]` (array / `null`): 各ストーンの位置．インデックスはストーンを投げた順番です．ストーンが存在しない場合は`null`が格納されます
      - `[0]`, `[1]` (float): それぞれx, y座標
  - `["scores"]` (array): 各エンドのスコア．試合設定のエンド数や現在のエンドに関わらず，要素数は10固定です．エクストラエンドの得点は別です
    - `[0]`, ..., `[9]` (int): 各エンドのスコア．正はチーム0，負はチーム1の得点です
  - `["current_shot"]` (int): 現在のショット番号(0以上15以下)
  - `["current_end_first"]` (int / `null`): 現在のエンドの先攻チーム．ゲームが終了している場合は`null`が格納されます
  - `["current_end"]` (int): 現在のエンド番号(0以上255以下)
  - `["extra_end_score"]` (int): エクストラエンドのスコア．正はチーム0，負はチーム1の得点です
  - `["result"]` (object / `null`): 試合結果．試合結果が出ていないときは`null`です
    - `["win"]` (int / `null`): 勝利チーム．引き分け時は`null`になります
    - `["reason"]` (string / `null`): 勝敗の理由 (`"score"`: スコア差，`"concede"`: コンシード，`"time_limit"`: 制限時間切れ，`null`: 引き分け時)
- `["remaining_times"]` (array): 残り時間(秒)．無くなると時間制限負けになります
  - `[0]`, `[1]` (int): チーム0, 1に対応します
- `["last_move"]` (object): 前回の行動を表します．`digital_curling::game::Move`に対応します
- `["last_end_stone_positions"]` (array / `null`): エンド終了時のストーンの座標を示します．エンド終了時以外は`null`です
  - `[0]`, ..., `[15]` (array / `null`): 16個の各ストーンの座標．ストーンがシート上に存在しない場合は`null`
    - `[0]`, `[1]` (float): x, y座標に対応します

⚠️ 引き分けはエンドが255になった際に強制的に発生します．

```json
{
    "cmd": "update",
    "state": {
        "stone_positions": [
            [1.2, 30.21],
            null,
            null,
            null,
            null,
            null,
            null,
            null,
            null,
            null,
            null,
            null,
            null,
            null,
            null,
            null
        ],
        "scores": [1, 0, 0, 0, 0, 0, 0, 0, 0, 0],
        "current_shot": 1,
        "current_end_first": 0,
        "current_end": 0,
        "extra_end_score": 0,
        "result": null
    },
    "remaining_times": [ 2280, 2280 ],
    "last_move": {
        "type": "shot",
        "velocity": [0.0, 2.0],
        "rotation": "ccw"
    },
    "last_end_stone_positions": null
}
```

## move

(Client -> Server) ターンごとのクライアントの行動を表します．

ショットとコンシード(降参)を選ぶことができます．

### ショット

- `["cmd"]` (string): メッセージID．`"move"`
- `["type"]` (string): 行動タイプ．ショットの場合は`"shot"`
- `["velocity"]` (array): ショットの初速度
  - `[0]`, `[1]` (float): それぞれx, y方向の速度
- `["rotation"]` (string): ショットの回転方向 (`"ccw"`: 反時計回り，`"cw"`: 時計回り)

```json
{
    "cmd": "move",
    "type": "shot",
    "velocity": [0.1, 2.5],
    "rotation": "ccw"
}
```

### コンシード(降参)

- `["cmd"]` (string): メッセージID．`"move"`
- `["type"]` (string): 行動タイプ．コンシードの場合は`"concede"`

```json
{
    "cmd": "move",
    "type": "concede"
}
```

## game_over

(Server -> Client) ゲーム終了時にサーバーから送信されます．

このメッセージが来たら，クライアントはサーバーとのセッションを切断してください．
現在このメッセージに付与されるデータはないため，実際必要ないのですが，このメッセージが存在しているのは，今後のプロトコルのバージョンアップ時にデータが追加されることがあるかもしれないためです．

- `["cmd"]` (string): メッセージID．`"game_over"`

```json
{
    "cmd": "game_over"
}
```