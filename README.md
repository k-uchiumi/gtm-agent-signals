# gtm-agent-signals

AIエージェントを調べるために、ブラウザの環境値とマウスの動きをGA4に送る、Googleタグマネージャー（ウェブコンテナ）の設定です。

## なんのために

最近、サイトに来るAIエージェントが増えています。
人の動きを計測したい側から見ると、これはノイズです。
ところが、いまのGA4には、人とエージェントを見分けるための手がかりが少ないです。

この設定は、その手がかりを増やすための部品です。
ブラウザから取得できるものを、過剰なくらいの範囲で集めました。
全部を入れる必要はないと思います。

「こんなデータも取れるのか」と知ってもらうだけでも構いません。
「エージェントならこう動くはずだから、そこを調べたい」と思ったときに、必要なものを選んで活用してください。

入っているのは取得と送信だけで、エージェントかどうかの判定は含みません。

## 中身

| ファイル | 内容 |
|---|---|
| `gtm-agent-signals.json` | GTMにインポートするコンテナファイル（変数・トリガー・タグ） |

## 導入方法

### 1. インポートする

1. GTMの「管理」→「コンテナをインポート」で `gtm-agent-signals.json` を選ぶ
2. ワークスペースは「新規」を選ぶ
3. 「統合」→「重複するタグ、トリガー、変数の名前を変更する」を選ぶ（「上書き」を選ぶと、いまのコンテナの中身が消えます）
4. 追加される項目を確認して「確認」を押す

### 2. 測定IDを入れる

変数 `GA4測定ID` の値 `G-XXXXXXXXXX` を、自分のGA4の測定IDに変える。

### 3. Googleタグを1つにする

すでに同じ測定IDのGoogleタグがある場合は、インポートしたGoogleタグを削除し、元のGoogleタグの「共有イベント設定」に、下の「環境値」のパラメータを追加する。
同じ測定IDのGoogleタグを2つ動かさないでください。

### 4. 確認して公開する

1. プレビューでページを開き、`page_view` に `env_` で始まるパラメータが付いていることを確認する
2. マウスを動かしてから別のタブに切り替えるかページを離れ、`mouse_signals` が送られていることを確認する（マウスのない端末では、ページを開いた時点で `mm_sample_count` が0で送られる）
3. 公開する

### 5. データを見る

- **BigQuery**：エクスポートを設定していれば、そのまま `event_params` に入ります
- **GA4の探索**：見たいパラメータを、イベントスコープのカスタムディメンション（数値はカスタム指標）に登録すると使えます

#### 簡単な使い方：Ask Advisorに聞く

カスタム定義に登録すると、GA4のAsk Advisor（画面上のAIアシスタント）でも使えるようになります。
たとえば、こう聞くと答えてくれます。

> エージェントはどれぐらい含まれる？

Ask Advisorはベータ版なので、アカウントや言語設定によっては表示されないことがあります。

### 6. プライバシーポリシーに書く

ブラウザの環境情報とマウスの操作情報をGoogleに送ります。取得する情報、送信先、利用目的を、自分のサイトのプライバシーポリシーなどに記載してください。

## 送るデータ

### 環境値（すべてのイベントに付く）

`env_webdriver` `env_webgl_renderer` `env_webgl_vendor` `env_hardware_concurrency` `env_device_memory` `env_max_touch_points` `env_screen_wh` `env_pixel_ratio` `env_timezone` `env_languages_count` `env_platform` `env_cookie_enabled` `ua_raw` `ua_platform` `ua_vendor` `ua_language` `touch_support`

### マウスの動き（`mouse_signals` イベント）

`mm_sample_count` `mm_mean_speed` `mm_max_speed` `mm_speed_cv` `mm_straightness` `mm_direction_changes` `mm_accel_sign_flips` `mm_had_move_before_click`

直近50点までの動きから計算した値です。`mm_straightness` は「動いた距離÷始点と終点の距離」なので、1に近いほど直線です。

### 上限

- `mouse_signals` は環境値17個とマウス8個で、GA4の上限の25個ちょうどです。ほかのパラメータを足すと、一部が記録されません。減らすなら、同じ値が入る `ua_platform` と `env_platform` のどちらかを外してください
- 値は100文字までです。`ua_raw` と `env_webgl_renderer` は途中で切れることがあります

## ライセンス

[MIT](LICENSE)
