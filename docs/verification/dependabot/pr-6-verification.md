# PR #6 のマージ前検証手順

[PR #6](https://github.com/TanaYuu222/practice-github-cicd/pull/6) は、`0515-artifacts.yml` の `actions/upload-artifact` を `v4` から `v7` に更新します。PR の先端コミットを検証ブランチに push し、`v7` でアップロードした `date.txt` を、同じ実行内で既存の `actions/download-artifact@v4` が取得できることを確認します。

## 1. ワークフローの状態を確認する

リポジトリのルートで `gh workflow list --all` を実行し、`Artifacts` の元の状態を控えます。無効だった場合は、push の前に有効化します。

```bash
gh workflow enable 0515-artifacts.yml
```

`Artifacts` は `on: push` で起動します。有効化すると、検証ブランチ以外への push でも起動します。[GitHub Docs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows)

## 2. PR の先端を検証ブランチに push する

`verify/pr-6` が GitHub 上ですでに使われていれば、`verify_branch` に未使用の名前を指定します。最後に表示される SHA を控え、実行結果の照合とマージに使います。

```bash
verify_branch=verify/pr-6
git fetch origin refs/pull/6/head &&
  verified_sha=$(git rev-parse FETCH_HEAD) &&
  git push origin "${verified_sha}:refs/heads/${verify_branch}" &&
  printf '%s\n' "$verified_sha"
```

同じ push で、条件に合う他のワークフローも起動することがあります。

## 3. アップロードとダウンロードを確認する

```bash
gh run list --workflow 0515-artifacts.yml --branch "$verify_branch" --event push \
  --json databaseId,workflowName,headSha,status,conclusion
```

`Artifacts` の `headSha` が `$verified_sha` と一致することを確認し、実行 ID（`databaseId`）を控えます。まだ一覧に表示されなければ、少し待って再表示します。`<RUN_ID>` を実際の ID に置き換えて実行します。

```bash
gh run watch <RUN_ID> --exit-status
gh run view <RUN_ID> --log
```

| ジョブ | 合格条件 |
| --- | --- |
| `upload` | `date.txt` を生成し、`actions/upload-artifact@v7` が `uploaded` という名前でアップロードに成功する |
| `download` | `actions/download-artifact@v4` が `uploaded` を取得し、`cat downloaded/date.txt` が日時を出力する |

両方のジョブが成功し、表の条件を満たせば検証完了です。失敗した場合はマージを保留し、該当するジョブのログを確認します。

## 4. 検証環境を片付ける

検証のために `Artifacts` を有効化した場合は、`gh workflow disable 0515-artifacts.yml` で元の状態に戻します。その後、GitHub 上の検証ブランチを削除します。ブランチ削除でも、条件に合う `push` ワークフローが起動する場合があります。[GitHub Docs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#push)

```bash
git push origin --delete "$verify_branch"
```

## 5. 検証済みのコミットをマージする

検証が成功し、PR #6 を取り込める状態なら、検証に使った SHA を指定してマージします。別のシェルで実行する場合は、`$verified_sha` を手順2で控えた SHA に置き換えます。

```bash
gh pr merge 6 --merge --delete-branch --match-head-commit "$verified_sha"
```

PR の先端が検証後に変わっていた場合は、`--match-head-commit` がマージを止めます。新しい先端で検証し直してください。ここでの `--delete-branch` は、マージ後に PR のソースブランチを削除します。[GitHub CLI マニュアル](https://cli.github.com/manual/gh_pr_merge)
