# hexwish

`hexwish` v0.1 is an offline EVM vanity-address generator. It creates every candidate with the OS CSPRNG through go-ethereum, matches lowercase address hex, and writes only password-encrypted Web3 V3 keystores.

## Download and verify v0.1.1

From the [v0.1.1 release](https://github.com/otrumb/hexwish/releases/tag/v0.1.1), download `SHA256SUMS` and the archive you need into the same directory:

| Use | Release asset |
| --- | --- |
| Windows (x86-64) | `hexwish-windows-amd64.zip` |
| Linux (x86-64) | `hexwish-linux-amd64.tar.gz` |
| Source for rebuilding and relinking | `hexwish-source-v0.1.1.tar.gz` (see [RELINKING.md](RELINKING.md)) |

Use the named source release asset, not GitHub's automatically generated “Source code” archives, which are not listed in `SHA256SUMS`. Verify the archive before extracting it. If the checksum is missing or does not match, do not use the archive.

Windows PowerShell, from the download directory. For the source archive, set `$archive` to `hexwish-source-v0.1.1.tar.gz` instead.

```powershell
$archive = 'hexwish-windows-amd64.zip'
$actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $archive -ErrorAction Stop).Hash
$pattern = '^[0-9a-f]{64}  ' + [regex]::Escape($archive) + '$'
$entry = Get-Content -LiteralPath 'SHA256SUMS' | Where-Object { $_ -match $pattern }
if (-not $entry -or $actual -ne ($entry -split '\s+')[0]) { throw 'Missing or mismatched SHA-256 checksum' }
```

Linux, from the download directory:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

Confirm the archive you downloaded is reported as `OK`.

## Run a prebuilt binary

After verifying the binary archive, extract it into a new directory. Run these commands from the download directory; no Go installation or `PATH` change is needed.

Windows PowerShell:

```powershell
if (Test-Path -LiteralPath '.\hexwish-v0.1.1-windows-amd64') { throw 'Choose a new extraction directory' }
Expand-Archive -LiteralPath 'hexwish-windows-amd64.zip' -DestinationPath 'hexwish-v0.1.1-windows-amd64' -ErrorAction Stop
.\hexwish-v0.1.1-windows-amd64\hexwish.exe --help
```

Linux:

```sh
mkdir hexwish-v0.1.1-linux-amd64 &&
  tar -xzf hexwish-linux-amd64.tar.gz -C hexwish-v0.1.1-linux-amd64 &&
  ./hexwish-v0.1.1-linux-amd64/hexwish --help
```

## Build from source

Skip this section if you downloaded a prebuilt binary. For the source release asset, follow [RELINKING.md](RELINKING.md).

Use Go 1.25.14 with `GOTOOLCHAIN=local` and `CGO_ENABLED=0`:

```text
go test -shuffle=on -count=1 ./...
go vet ./...
go build -trimpath -o hexwish ./
```

On Windows, use `go build -trimpath -o hexwish.exe ./` for the build step.

## Use

In the examples below, replace `hexwish` with the executable path from the prebuilt steps, or use `./hexwish` (Linux) or `.\hexwish.exe` (Windows PowerShell) from your source build directory.

```text
hexwish estimate --prefix dead --suffix beef --rate 30000
hexwish benchmark --duration 2s
hexwish generate --prefix dead --suffix beef --output key.json --confirm
hexwish verify --file key.json --prefix dead --suffix beef
```

Repeat `--prefix` or `--suffix` for OR within that side. Prefix and suffix sides combine with AND. Patterns contain 1-40 lowercase hexadecimal characters. Passwords are requested through hidden terminal input only after a winner exists. No password, private key, or seed option exists.

Search time is random and unbounded. `estimate` reports exact probability plus geometric p50/p90/p99 trial counts; ETA depends on supplied measured rate. `benchmark` includes OS randomness, secp256k1 public-key derivation, Keccak address derivation, and matching.

No network, RPC, signing, broadcasting, mnemonic, GPU, regex, plugin, telemetry, or raw-key output exists in v0.1.

## Security

Read `THREAT_MODEL.md` and `SECURITY.md`. Verify downloaded release checksums and keep keystores backed up. This software does not guarantee completion time, perfect zeroization, filesystem atomicity across crashes, ACL hardening, or audit coverage.
