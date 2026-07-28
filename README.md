# The Battle

シンプルなブラウザ上で動くスマブラ風ミニゲーム（単一 HTML ファイル）です。

- ファイル: `index.html`（ルート）
- 操作: 矢印キー ← → 移動、↑ ジャンプ、`/` 攻撃
- CPU: 1〜3人、難易度選択（Easy/Normal/Hard）
- キャラ作成: 攻撃/HP/防御 の合計が 500 になるように設定
- Mii 風見た目・メガネ色の選択、勝利数（localStorage 保存）
- 50 回勝利すると最強ボスが低確率で出現

使い方

1. このリポジトリをクローンまたはダウンロードします。

   git clone https://github.com/d51youkun/The-Battle.git

2. ブラウザで `index.html` を開くだけで動作します（追加のビルド不要）。

ローカルでのテスト

- 単にファイルをダブルクリックしてブラウザで開くか、簡易サーバー（例: Python）で配信して確認できます:

  - Python 3.x の場合:
    ```bash
    python -m http.server 8000
    # ブラウザで http://localhost:8000 を開く
    ```

Cloudflare Pages での公開

1. Cloudflare にログインし、Pages → Create a project を選択
2. GitHub を接続し、リポジトリ `d51youkun/The-Battle` を選択
3. Framework preset は `None`（Static site）を選び、Build command は空にする
4. Build output directory は空欄または `/`（index.html がルートにあるため）
5. Deploy を実行すると `https://<your-project>.pages.dev` のようなドメインで公開されます

ライセンス

このリポジトリは MIT ライセンスです（LICENSE ファイルを参照）。

ライセンス表記・著作権

- 作成者: d51youkun
- 年: 2026

もしカスタムドメインや自動デプロイの設定を手伝ってほしい場合は教えてください。