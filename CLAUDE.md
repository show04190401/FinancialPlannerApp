# FinancialPlannerApp（FP2級 学科アプリ・オフライン版）

## このリポジトリについて
- FP2級学科の問題演習アプリ。`index.html` 1ファイルにHTML・CSS・JS・問題データがすべて入っている（ビルド工程なし）。
- GitHub Pages で公開：https://show04190401.github.io/FinancialPlannerApp/ （`main` ブランチに push すると反映）。
- PWA（ホーム画面に追加してオフラインで使える）。関連ファイル：`sw.js`（サービスワーカー）、`manifest.webmanifest`、`icon-*.png`。
- 解説の「ホンダさんの解説」ボタンから、Braveで該当する講義の回を開く仕様。

## 作業ルール
- 説明・コミットメッセージは日本語で書く。
- `index.html` などアプリのファイルを変えたら、`sw.js` の版の文字列（先頭コメントの「版 ○○」と `const CACHE="fp2-○○"`）を新しい値に変える。変えないと、スマホに古い版が残り続ける。
- `index.html` は大きい（約500KB）ので、全体を読み込まず、検索して必要な箇所だけ読んで編集する。
- 外部ライブラリは増やさない（オフラインで動かすため）。

## 複数のPC・web版で作業を引き継ぐ手順
作業はPCごと・セッションごとに履歴が分かれるため、引き継ぎは GitHub と `PROGRESS.md` で行う。

**始めるとき**
1. `git pull` で最新にする（web版 claude.ai/code では自動で最新が取得される）。
2. `PROGRESS.md` を読み、「次にやること」から再開する。

**終えるとき**
1. `PROGRESS.md` の「現在の状況」「次にやること」を更新し、「作業履歴」に1行追記する（日付・どのPC/web・やったこと）。
2. コミットして `git push` する。push し忘れると、他のPCやweb版から続きができない。

## claude.ai 版との関係
- claude.ai 版：「✴︎FP2級 学科」 https://claude.ai/artifact/84es4Lujgo5L6pfCu884Sy
- 直したら、claude.ai 版の HTML に manifest・sw 登録を足したものを `index.html` に置き、`sw.js` の版を上げる。
- 問題はすべて自作で、教材の本文は含まない。解説ボタンは、ほんださん「ゼロからFP完全講義」の回（A01〜F20）へ飛ぶ。ホーム画面から開いたときは `brave://open-url?url=` で Brave を直接呼び出す。
- 2026-12-04 までは TaxApp（旧 riron）の `fp2/` にもあったが、こちらに一本化した。
