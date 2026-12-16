# t-hum.com（全アプリ共通のサイト）

全アプリ共通の `app-ads.txt` を、ドメインの直下（`https://t-hum.com/app-ads.txt`）に置くためのサイト。
AdMob は、App Store のページに載せた「デベロッパの Web サイト」のルートドメインで `app-ads.txt` を探す。
`roulette-app.t-hum.com` のようなサブドメインを載せていても、探すのは `t-hum.com` の直下。

## 公開のしかた（GitHub Pages）

1. このフォルダを GitHub の公開リポジトリにして push し、Settings → Pages で main ブランチを公開する
   （カスタムドメインは `CNAME` の `t-hum.com`）
2. ムームードメインの DNS で `t-hum.com`（ルート）に A レコードを 4 つ足す:
   185.199.108.153 / 185.199.109.153 / 185.199.110.153 / 185.199.111.153
3. Pages の設定で「Enforce HTTPS」をオンにする
4. `curl https://t-hum.com/app-ads.txt` で中身が返ることを確かめる
5. AdMob →「アプリ」→「app-ads.txt」で、各アプリが「確認済み」になるのを待つ（最大 24 時間ほど）

## アプリを足すとき

- 同じ AdMob アカウントなら `app-ads.txt` は書き換え不要（1 行で全アプリをカバーする）
- App Store Connect の各アプリの「マーケティング URL」（デベロッパの Web サイト）を `t-hum.com` のドメインにする
- `index.html` の一覧にアプリ名を足す
