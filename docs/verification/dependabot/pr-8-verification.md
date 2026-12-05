# PR #8 の更新取り込みとマージ前検証手順

[PR #8](https://github.com/TanaYuu222/practice-github-cicd/pull/8) は `actions/setup-go` を2本のワークフローで更新します。教材の `0801-old.yml` は古い Action を意図的に使うため `v4` を維持し、`0403-test.yml` の `v5 → v7` だけを別の PR で取り込みます。元の #8 は保留します。

## 1. 差分とワークフローの状態を確認する

```bash
gh pr diff 8
gh workflow list --all
```

`0403-test.yml` の `go-version` が `1.22` のままであることを確認します。`Test` の元の状態を控え、無効だった場合は検証用 PR を開く前に有効化します。有効化はリポジトリ全体に適用されます。[GitHub Docs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows)

```bash
gh workflow enable 0403-test.yml
```

## 2. 最新の `main` から取り込み用コミットを作る

以下は別の作業ツリーを使う例です。ブランチ名と作業ディレクトリは未使用のものを選び、手順中は同じシェルで作業します。

```bash
git fetch origin main &&
  git worktree add -b update/setup-go-v7 ../setup-go-v7 origin/main &&
  cd ../setup-go-v7
```

`.github/workflows/0403-test.yml` の `actions/setup-go@v5` を `actions/setup-go@v7` に変更します。`git diff` でこの1行だけが変わったことを確認してから、コミットします。

```bash
git add -- .github/workflows/0403-test.yml &&
  git commit -m "Update setup-go to v7 for Go tests" &&
  candidate_sha=$(git rev-parse HEAD) &&
  printf '%s\n' "$candidate_sha"
```

## 3. 検証用 PR で Go 1.22 のテストを実行する

`Test` は `go/**/*.go` が変更された PR で起動します。取り込み用コミットを起点に検証ブランチを作り、`go/excellent/main.go` へコメントだけを追加します。検証用 PR を開くと、設定に応じてコメント投稿など他のワークフローも起動します。

```bash
git switch --create verify/pr-8 "$candidate_sha" &&
  printf '\n// Trigger the setup-go verification workflow.\n' >> go/excellent/main.go &&
  git add -- go/excellent/main.go &&
  git commit -m "Trigger Go tests for setup-go verification" &&
  git diff "$candidate_sha" HEAD
```

差分が追加した Go のコメントだけであることを確認してから push し、検証用 PR を開きます。

```bash
git push -u origin verify/pr-8 &&
  gh pr create --draft --base main --head verify/pr-8 \
    --title "Verify setup-go v7 for PR #8" \
    --body "Temporary verification PR for #8. Close after checking Actions."
```

`gh pr checks VERIFY_PR_NUMBER --watch` の `VERIFY_PR_NUMBER` を検証用 PR の番号に置き換えて、`Test` の `test` ジョブを確認します。

**`actions/setup-go@v7` が Go 1.22 系をセットアップし、`go test go/excellent/*.go` が成功すれば合格です。** `Test` が表示されなければ、有効状態と検証用 PR の **Files changed** を確認します。失敗した場合はログを確認し、修正した取り込み用コミットから検証し直します。

## 4. 取り込み用 PR を作成してマージする

取り込み用ブランチの先端が `$candidate_sha` と一致することを確認し、そのブランチから `main` 向けの PR を作ります。

```bash
git switch update/setup-go-v7 &&
  test "$(git rev-parse HEAD)" = "$candidate_sha" &&
  git push -u origin update/setup-go-v7 &&
  gh pr create --base main --head update/setup-go-v7 \
    --title "Update setup-go to v7 for Go tests" \
    --body "Takes the Go test update from #8 and keeps the old-version exercise on v4."
```

取り込み用 PR の **Files changed** で `0403-test.yml` の1行だけが変わっていることを確認します。検証用 PR のリンクと Go テストの結果を取り込み用 PR に記録します。取り込み用 PR の差分は YAML のみなので、`Test` の結果は検証用 PR で確認します。

マージできる状態になったら、`REPLACEMENT_PR_NUMBER` を取り込み用 PR の番号に置き換えて実行します。別のシェルを使う場合は `$candidate_sha` を手順2で控えた SHA に置き換えます。[GitHub CLI マニュアル](https://cli.github.com/manual/gh_pr_merge)

```bash
gh pr merge REPLACEMENT_PR_NUMBER --merge --match-head-commit "$candidate_sha"
```

## 5. 検証環境と元の PR を片付ける

`gh pr close VERIFY_PR_NUMBER` で検証用 PR を閉じます。`Test` を検証のために有効化した場合は `gh workflow disable 0403-test.yml` で元に戻し、`git push origin --delete verify/pr-8` で検証ブランチを削除します。取り込み用 PR のマージ後、そのリモートブランチも `git push origin --delete update/setup-go-v7` で削除できます。

元の作業ディレクトリに戻り、検証用に作成した作業ツリーを `git worktree remove ../setup-go-v7` で片付けます。

元の #8 には、教材用の `v4` を維持する理由と取り込み用 PR のリンクをコメントし、取り込み完了後に閉じます。今後も教材を自動更新の対象から外す場合は、別の変更で `.github/dependabot.yml` の既存の `exclude-paths` に `.github/workflows/0801-old.yml` を追加します。
