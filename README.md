# Docker Soju

Docker image for [soju](https://soju.im) IRC bouncer.

## Usage

```bash
docker run -d --name soju ghcr.io/kejadlen/soju:latest
```

## Creating Images for New Releases

A scheduled workflow checks Codeberg once a day for the latest soju
release. If GitHub has no matching release yet, it builds and
publishes that version automatically.

To build a version by hand, use the Justfile:

```bash
just release 0.8.2
```

Or manually via the GitHub Actions UI:

1. Go to the [Actions tab](../../actions/workflows/build.yml)
2. Click "Run workflow"
3. Enter the soju version (e.g., `0.8.2`)
4. Click "Run workflow"

This builds and publishes the Docker image to `ghcr.io/kejadlen/soju`
with the specified version tag, then creates a matching `v`-prefixed
GitHub release.
