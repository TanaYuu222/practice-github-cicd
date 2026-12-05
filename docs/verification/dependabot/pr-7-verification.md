# PR #7 のマージ前検証手順

[PR #7](https://github.com/TanaYuu222/practice-github-cicd/pull/7) は、8本のワークフローで `actions/checkout` を `v4` から `v7` に更新します。5本は検証ブランチへの push で、残り3本は同じリポジトリ内の検証用 PR で確認します。

## 1. ワークフローの状態を確認する

リポジトリのルートで `gh workflow list --all` を実行し、下表の8本の元の状態を控えます。無効だったものだけ、`gh workflow enable ファイル名` で有効化します。有効化はリポジトリ全体に適用されます。[GitHub Docs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows)

| ワークフロー | 起動条件 | 合格条件 |
| --- | --- | --- |
| `0201-hello.yml` | `push` | `Hello, world` が出力され、checkout が成功する |
| `0302-environment-variables.yml` | `push` | `main` が出力され、指定された `main` の checkout が成功する |
| `0311-hash-functions.yml` | `push` | checkout が成功し、ワークフローファイルの空でないハッシュが出力される |
| `0514-cache.yml` | `push` | checkout が成功し、`dummy` の復元または生成後に `ls -lh` が成功する |
| `0602-dump.yml` | `push` | checkout 後にローカル Action `dump` が実行され、日時が出力される |
| `0320-comment.yml` | `pull_request` | checkout が成功し、検証用 PR に挨拶コメントが投稿される |
| `0403-test.yml` | `pull_request`（`go/**/*.go` の変更） | checkout と Go 1.22 のセットアップが成功し、`go test go/excellent/*.go` が通る |
| `0406-static-analysis.yml` | `pull_request`（ワークフロー YAML の変更） | checkout が成功し、Docker 内の `actionlint` が通る |

## 2. PR の先端を検証ブランチに push する

`verify/pr-7` が GitHub 上ですでに使われていれば、`verify_branch` に未使用の名前を指定します。最後に表示される SHA を控えます。

```bash
verify_branch=verify/pr-7
git fetch origin refs/pull/7/head &&
  verified_sha=$(git rev-parse FETCH_HEAD) &&
  git push origin "${verified_sha}:refs/heads/${verify_branch}" &&
  printf '%s\n' "$verified_sha"
```

## 3. push で起動する5本を確認する

```bash
gh run list --branch "$verify_branch" --event push --limit 100 \
  --json databaseId,workflowName,headSha,status,conclusion
```

`Hello`、`Environment variables`、`Hash functions`、`Cache`、`Dump` のうち、`headSha` が `$verified_sha` と一致する実行を確認します。まだ表示されなければ、少し待って再表示します。各 `databaseId` を使って `gh run watch RUN_ID --exit-status` で完了を待ち、`gh run view RUN_ID --log` で `actions/checkout@v7` が使われたことと表の合格条件を確認します。

## 4. 検証用 PR で残り3本を確認する

PR #7 は YAML のみを変更するため、Go テストのパス条件を満たしません。検証ブランチに Go のコメントだけを加え、`main` 向けのドラフト PR を作成します。検証用 PR では `Comment` が実際にコメントを投稿します。

次のコマンドは変更のない作業ツリーで実行します。`verify_branch` は手順2で使った名前です。

```bash
git switch --create "$verify_branch" "$verified_sha" &&
  printf '\n// Checkout workflow verification.\n' >> go/excellent/main.go &&
  git add -- go/excellent/main.go &&
  git commit -m "Trigger Go tests for checkout verification" &&
  git push origin "HEAD:refs/heads/${verify_branch}" &&
  gh pr create --draft --base main --head "$verify_branch" \
    --title "Verify checkout v7 for PR #7" \
    --body "Temporary verification PR for #7. Close after checking Actions."
```

作成された PR の番号を使い、`gh pr checks PR_NUMBER --watch` で `Comment`、`Test`、`Static analysis` を確認します。検証用 PR の **Files changed** にワークフロー YAML と `go/excellent/main.go` が含まれていることを確認し、各ジョブのログで `actions/checkout@v7` が使われ、表の合格条件を満たしたことを確認します。`Comment` は検証用 PR の会話欄でも確認できます。

3本が揃わない場合はワークフローの有効状態と変更ファイルを確認します。失敗した場合は、checkout ステップと後続ステップのどちらで失敗したかをログで特定してからマージを判断します。

## 5. 検証環境を片付ける

`gh pr close PR_NUMBER` で検証用 PR を閉じます。検証のために有効化したものだけを `gh workflow disable ファイル名` で元に戻します。元のローカルブランチに戻り、リモートの検証ブランチを削除します。削除時も、条件に合う有効な `push` ワークフローが起動する場合があります。[GitHub Docs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#push)

```bash
git switch -
git push origin --delete "$verify_branch"
```

## 6. 検証済みの PR をマージする

元の PR #7 を取り込むときは、手順2で控えた SHA を指定します。別のシェルで実行する場合は、`$verified_sha` を控えた SHA に置き換えます。

```bash
gh pr merge 7 --merge --delete-branch --match-head-commit "$verified_sha"
```

PR #7 の先端が変わっていた場合は、新しい先端で検証し直します。#9 が先にマージされた場合は、両方が変更する `0514-cache.yml` の差分と `Cache` の実行結果を確認します。[GitHub CLI マニュアル](https://cli.github.com/manual/gh_pr_merge)
