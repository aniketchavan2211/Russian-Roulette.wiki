# 🔐 Releases & Checksums

All builds are published in GitHub Releases along with SHA-256 checksums for integrity verification.

---

## ✅ Verify Downloads (Linux/macOS/Termux)

```bash
sha256sum -c SHA256SUMS.txt
```

## Verify Downloads (Windows)

```pwsh
Get-FileHash russian_roulette.exe -Algorithm SHA256
```
Compare the output with the value in `SHA256SUMS.txt`.
