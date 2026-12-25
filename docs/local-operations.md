# ローカル運用（GitHub Actions 不使用）

2026-12-25 の所有者指示により、本リポジトリでは GitHub Actions と Dependabot の自動更新を利用しない。
検証・公開・定期実行はすべて手元の環境（開発機または担当エージェントの実行環境）で完結させる。
PR を作る前とマージ前に、下記のローカル確認を実行し、結果を PR 本文に記録する。

## 検証

```bash
npm ci
npm run build
npm test
python3 tools/check_cjk_markdown.py --changed
npx playwright install --with-deps chromium
npm run e2e
npm run size
```

Lighthouse は手元で実行する。

## 定期確認と後片付け

本番スモークは手元の定期実行（cron 等）で6時間ごとに回す。

```bash
bash tools/smoke_prod.sh "https://github-issue-shortcut.kinamocchi-tech.workers.dev"
```

マージ済みブランチの削除は手元で `git branch --merged` 等を確認して行う。

## LP の公開

`site/` を変更したら、手元から `gh-pages` ブランチへ反映して公開する
（Pages の配信元は `gh-pages` ブランチ）。

```bash
git subtree split --prefix site -b gh-pages-local
git push origin gh-pages-local:gh-pages --force-with-lease
git branch -D gh-pages-local
```

依存の更新は Dependabot を使わず、手元で `npm outdated` と `npm audit` を確認する。
