# Troubleshooting

## Table of Contents
- [ghcr.io-image-pull-401-despite-public-package](#ghcr.io-image-pull-401-despite-public-package)

---

## ghcr.io-image-pull-401-despite-public-package

### Symptom
Kubernetes pods fail to pull a ghcr.io image with `401 Unauthorized` even after
setting the package visibility to public on GitHub.

### Cause
GitHub's CDN and auth services cache package visibility settings. A visibility
change may not propagate immediately, leaving containerd unable to fetch an
anonymous pull token.

### Fix
1. Go to `github.com/<username>?tab=packages`
2. Click the package → **Package settings**
3. Set visibility to **Public** again even if it already shows as public
4. Wait 60 seconds and retry

### Verification
Test anonymous token fetch directly from the affected node:
```bash
curl "https://ghcr.io/token?scope=repository:<username>/<image>:pull&service=ghcr.io"
```
A successful response returns HTTP 200 with a token. A 401 means the cache
has not propagated yet — wait and retry.
