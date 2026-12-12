# GitHub Releases による自動リリース

## 前提となるファイル

`.github/release.yml`
`.github/workflows/0904-release.yml`

## 手順

```bash
git switch -c feature/release
```

```bash
git commit -m ""
```

```bash
git push -u origin feature/release
```

```bash
gh pr create --fill-first --label ""
```

```bash
gh pr merge --merge --delete-branch
```

```bash
git tag v0.3.0
```

```bash
git push origin v0.3.0
```
