# first-sha256-repo

My first SHA-256 Git repository.

## Purpose

This is an empty test repository, created with Git `--object-format=sha256`.
Used to test and verify compatibility of SHA-256 object format repo.

### Test Environment

- Git object format: **sha256**
- Git GUI: Fork (macOS) v2.73.0
- Reference: GitHub documentation for Git SHA-256 repositories

## Create SHA256 repo locally

```bash
git init --object-format=sha256 first-sha256-repo
cd first-sha256-repo
# Check object format
git rev-parse --show-object-format
# Should output: sha256
```

> ⚠️ Notes
> - SHA-1 and SHA-256 repos are **not directly interoperable**. Cannot push/fetch between them directly.
> - Repository hash format is fixed on creation; cannot convert an existing sha1 repo to sha256 in-place.
> - Requires Git >= 2.30 for sha256 object format support.

## References

- https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories#about-sha-256-repositories
- https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/
- https://git-scm.com/docs/hash-function-transition
