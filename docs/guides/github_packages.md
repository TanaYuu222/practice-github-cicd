# GitHub Packages の使い方

## GitHub Packages のリンク

[GitHub Packages](https://github.com/TanaYuu222?tab=packages)

## 手順

### 1. 環境変数のセット

```bash
export GHCR_USER=$(gh config get -h github.com user)
```

```bash
export IMAGE_NAME=auto-link
```

```bash
export REPO_NAME=practice-github-cicd
```

```bash
export SOURCE_URL="https://github.com/${GHCR_USER}/${REPO_NAME}"
```

### 2. 権限の追加

```bash
gh auth refresh --scopes write:packages
```

GitHub CLIのクレデンシャルは、GitHub Packagesへのアクセスがデフォルトで拒否されるため

### 3. GitHub Packagesへログイン

```bash
gh auth token | docker login ghcr.io -u ${GHCR_USER} --password-stdin
```

### 4. イメージのビルドとプッシュ

```bash
docker build \
  -t "ghcr.io/${GHCR_USER,,}/${IMAGE_NAME}:latest" \
  --label "org.opencontainers.image.source=${SOURCE_URL}" \
  --annotation "manifest,index:org.opencontainers.image.source=${SOURCE_URL}" \
  --push \
  docker/example
```

- イメージ名に大文字は使用できないため、",,"で小文字化
- label：イメージのトレーサビリティを確保するため
- annotation：リポジトリとの紐づけ（index）/ パーミッションの継承（manifest）
- 初回push時のVisibilityはデフォルトで Private になるため、Publicに変更する場合はブラウザ画面から手動変更する必要あり
