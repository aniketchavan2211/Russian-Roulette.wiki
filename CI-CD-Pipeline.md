
# ⚙️ CI/CD Pipeline

This project uses GitHub Actions to automatically build and publish release binaries when a tag is pushed.

## Trigger
A new workflow run starts on tags matching:

- `v*`

Example:

- `v1.3.0`

## Platforms built

- Linux (x86_64)
- Windows (x86_64)
- macOS (ARM64)
- Android (aarch64-linux-android)

## Output

Artifacts are uploaded to GitHub Releases automatically.
