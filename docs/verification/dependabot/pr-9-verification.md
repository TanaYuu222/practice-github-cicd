# PR #9 のマージ前検証手順

[PR #9](https://github.com/TanaYuu222/practice-github-cicd/pull/9) は、`0514-cache.yml` の `actions/cache` を `v4` から `v6` に更新します。検証ブランチで `Cache` を実行し、`dummy` のキャッシュを保存できることと、同じコミットで再実行するとそのキャッシュを復元できることを確認します。

## 1. PR の差分とワークフローの状態を確認する

```bash
gh pr diff 9
gh workflow list --all
```

PR #7 も同じ YAML を変更しているため、#9 の差分で `checkout` の更新を戻していないことを確認します。#7 がすでに `main` に入っていて #9 の先端がまだ `checkout@v4` を使っている場合は、#9 に最新の `main` を反映してから検証します。

`Cache` の元の状態を控え、無効だった場合は push の前に有効化します。`Cache` は `on: push` で起動し、有効化はリポジトリ全体に適用されます。[GitHub Docs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows)

```bash
gh workflow enable 0514-cache.yml
```

## 2. PR の先端を検証ブランチに push する

`verify/pr-9` には GitHub 上で未使用の名前を選びます。最後に表示される SHA を控え、実行結果の照合とマージに使います。

```bash
verify_branch=verify/pr-9
git fetch origin refs/pull/9/head &&
  verified_sha=$(git rev-parse FETCH_HEAD) &&
  git push origin "${verified_sha}:refs/heads/${verify_branch}" &&
  printf '%s\n' "$verified_sha"
```

同じ push で、条件に合う他のワークフローも起動することがあります。

## 3. 初回実行でキャッシュの保存を確認する

```bash
gh run list --workflow 0514-cache.yml --branch "$verify_branch" --event push \
  --json databaseId,workflowName,headSha,status,conclusion
```

`Cache` の `headSha` が `$verified_sha` と一致することを確認し、`databaseId` の値を実行 ID として控えます。一覧にまだ出ていなければ、少し待って再表示します。以下の `RUN_ID` はその数値に置き換えます。

```bash
gh run watch RUN_ID --exit-status
gh run view RUN_ID --log
```

`cache` ジョブが成功し、ログから `actions/cache@v6` の使用、`ls -lh` による `dummy` の表示、ジョブ終了時のキャッシュ保存を確認します。保存キーは `test-Linux-<検証対象のSHA>` です。初回に `restore-keys` の接頭辞で既存キャッシュを復元した場合も、この完全一致キーでの保存をログで確認します。

## 4. 再実行でキャッシュの復元を確認する

同じ実行 ID を再実行します。再実行では元の SHA とブランチを使うため、キャッシュキーを変えずに復元を確認できます。[GitHub Docs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)

```bash
gh run rerun RUN_ID
gh run watch RUN_ID --exit-status
gh run view RUN_ID --log
```

Actions の実行画面またはログで、再実行分を確認します。**`test-Linux-<検証対象のSHA>` の完全一致でキャッシュが復元され、`ls -lh` が `dummy` を表示し、ジョブが成功すれば検証完了です。** 保存または復元を確認できなければ、マージを保留してログを確認します。

## 5. 検証環境を片付ける

検証のために `Cache` を有効化した場合は、`gh workflow disable 0514-cache.yml` で元の状態に戻します。その後、リモートの検証ブランチを削除します。ブランチ削除でも、条件に合う有効な `push` ワークフローが起動する場合があります。[GitHub Docs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#push)

```bash
git push origin --delete "$verify_branch"
```

## 6. 検証済みのコミットをマージする

検証が成功し、PR #9 を取り込める状態なら、検証に使った SHA を指定してマージします。別のシェルで実行する場合は、`$verified_sha` を手順2で控えた SHA に置き換えます。

```bash
gh pr merge 9 --merge --delete-branch --match-head-commit "$verified_sha"
```

PR の先端が検証後に変わっていた場合は、`--match-head-commit` がマージを止めます。新しい先端で検証し直してください。[GitHub CLI マニュアル](https://cli.github.com/manual/gh_pr_merge)
