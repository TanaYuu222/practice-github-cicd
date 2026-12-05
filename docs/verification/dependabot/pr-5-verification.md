# PR #5 のマージ前検証手順

[PR #5](https://github.com/TanaYuu222/practice-github-cicd/pull/5) は、2本のマトリックスワークフローで `actions/setup-node` を `v4` から `v6` に更新します。PR の先端コミットを検証用ブランチに push し、各ジョブで指定した Node.js が使われることを確認します。

| ワークフロー | 確認する組み合わせ |
| --- | --- |
| `0511-multi-dimension-matrix.yml` | Ubuntu と macOS のそれぞれで Node.js 18 と 20。計4ジョブ |
| `0512-manual-matrix.yml` | Ubuntu で Node.js 20、macOS で Node.js 18。計2ジョブ |

## 1. ワークフローの状態を確認する

リポジトリのルートで `gh workflow list --all` を実行し、2本の元の状態を控えます。無効だったものだけ、該当するコマンドで有効化します。

```bash
gh workflow enable 0511-multi-dimension-matrix.yml
gh workflow enable 0512-manual-matrix.yml
```

2本とも `on: push` で起動します。有効化すると、検証ブランチ以外でも条件に合う push で起動します。[GitHub Docs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows)

## 2. PR の先端を検証ブランチに push する

`verify/pr-5` は GitHub 上で未使用の名前を選びます。すでに使われていれば、下の `verify_branch` に別名を指定します。マージ時にも使うため、検証対象の SHA を控えます。

```bash
verify_branch=verify/pr-5
git fetch origin refs/pull/5/head &&
  verified_sha=$(git rev-parse FETCH_HEAD) &&
  git push origin "${verified_sha}:refs/heads/${verify_branch}"
printf '%s\n' "$verified_sha"
```

同じ push で、条件に合う他のワークフローも起動することがあります。

## 3. 実行結果を確認する

```bash
gh run list --branch "$verify_branch" --event push \
  --json databaseId,workflowName,headSha,status,conclusion
```

`Multi-dimension matrix` と `Manual matrix` を探し、それぞれの `headSha` が `$verified_sha` と一致することを確認します。一覧への反映に時間がかかる場合は、少し待って再表示します。

両方の実行 ID（`databaseId`）について、`gh run watch <RUN_ID> --exit-status` で完了を待ちます。続いて `gh run view <RUN_ID> --log` でログを確認します。**計6ジョブが成功し、各ジョブの `node --version` が表の指定どおり `v18.x` または `v20.x` を表示していれば検証完了です。** 失敗やバージョンの不一致があれば、マージを保留して原因を確認します。

## 4. 検証環境を片付ける

検証のために有効化したワークフローだけ、対応する `gh workflow disable <ファイル名>` で元の状態に戻します。その後、リモートの検証ブランチを削除します。先に無効化することで、そのワークフローがブランチ削除をきっかけに起動するのを防げます。[GitHub Docs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#push)

```bash
git push origin --delete "$verify_branch"
```

## 5. 検証済みのコミットをマージする

検証が成功し、PR #5 を取り込める状態なら、検証に使った SHA を指定してマージします。別のシェルで実行する場合は、`$verified_sha` を手順2で控えた SHA に置き換えます。

```bash
gh pr merge 5 --merge --delete-branch --match-head-commit "$verified_sha"
```

`--match-head-commit` は、検証後に PR の先端が変わっていた場合にマージを止めます。その場合は新しい先端で検証し直します。ここでの `--delete-branch` はマージ後に PR のソースブランチを削除します。[GitHub CLI マニュアル](https://cli.github.com/manual/gh_pr_merge)
