# Raido Dex Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for open-source Windows applications built by [Raido Dex](https://raidodex.vercel.app).

## Usage

Add the bucket once:

```powershell
scoop bucket add raidodex https://github.com/raidodex/scoop-bucket
```

Then install or update packages:

```powershell
scoop install raidodex/omendeck
scoop install raidodex/streamlite
```

## Available Packages

| Manifest | Version | Description | Links |
|---|---|---|---|
| `omendeck` | `1.4.3` | Zero-WinRing0 battery life optimizer and thermal control center for HP OMEN and Victus laptops. | [Website](https://omendeck.vercel.app) · [GitHub](https://github.com/raidodex/OmenDeck) · [Release](https://github.com/raidodex/OmenDeck/releases/tag/v1.4.3) |
| `streamlite` | `1.2.3` | Lightweight Windows application for navigating and organizing access to streaming websites (portable build). | [Microsoft Store](https://apps.microsoft.com/detail/9PLT2DMBKMH5) · [Website](https://getstreamlite.vercel.app) · [GitHub](https://github.com/raidodex/StreamLite) · [Release](https://github.com/raidodex/StreamLite/releases/tag/v1.2.3) |

## Verification & Notes

- For most Windows users, **StreamLite** is also officially published on the [Microsoft Store](https://apps.microsoft.com/detail/9PLT2DMBKMH5) (`Product ID: 9PLT2DMBKMH5`), offering managed updates and isolated MSIX storage. Scoop installs the separate portable `v1.2.3` release archive.
- Every manifest points directly to official published GitHub Release ZIP archives with verified SHA-256 checksums.
- New or unsigned downloads may trigger Windows Defender SmartScreen warnings depending on file-hash reputation; verify hashes or build from source in each repository.
- Application configuration and logs reside in `%LOCALAPPDATA%\OmenDeck` and `%LOCALAPPDATA%\StreamLite`.
