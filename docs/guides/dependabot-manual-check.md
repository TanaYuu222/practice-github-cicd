# Dependabot による GitHub Actions の更新チェックを手動で実行する

通常は [dependabot.yml](../../.github/dependabot.yml) の設定に従い、毎週月曜日に自動でチェックする。
次回のチェックを待たずに更新の有無を確認したい場合は、以下の手順で実行する。

## 前提

- リポジトリの管理者権限がある。
- 確認したいワークフローの変更が既定ブランチ（`main`）に反映されている。

## 手順

1. リポジトリの **Insights → Dependency graph → [Dependabot](https://github.com/TanaYuu222/practice-github-cicd/network/updates)** を開く。
2. `github-actions`（ディレクトリ `/`）の **Recent update jobs** をクリックする。
3. **Check for updates** をクリックする。

手動実行でも、設定の `exclude-paths` と `ignore` が適用される。

## 結果の確認

- **Recent update jobs** で最新ジョブの実行結果とログを確認する。
- **Pull requests** で Dependabot が作成した PR を確認する。
  [Auto merge](../../.github/workflows/0804-auto-merge.yml) でマージ済みの場合は **Closed** に表示される。

## 同じワークフローを更新する PR の自動マージに失敗した場合

同じワークフローファイルを更新する PR が複数あると、先にマージされた変更を含まない残りの PR で、
自動マージに失敗することがある。`Auto merge` のログに ``without `workflows` permission`` と表示された場合は、
以下の手順で最新の `main` を取り込む。

1. 自動マージに失敗した PR に `@dependabot rebase` とコメントする。
2. Dependabot が PR を更新し、`Auto merge` が再実行されてマージが完了したことを確認する。
3. ほかにも対象の PR がある場合は、1 件ずつ同じ手順を繰り返す。

## 参考

- [GitHub Docs — Dependabot ジョブの再実行](https://docs.github.com/ja/code-security/how-tos/secure-your-supply-chain/manage-your-dependency-security/re-run-dependabot-jobs)
- [GitHub Docs — Dependabot の PR の管理](https://docs.github.com/ja/code-security/how-tos/secure-your-supply-chain/manage-your-dependency-security/manage-dependabot-prs)
