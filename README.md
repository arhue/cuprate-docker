# cuprate-docker

Unofficial container images of [Cuprate](https://github.com/Cuprate/cuprate), the Monero node written in Rust.

```
ghcr.io/arhue/cuprated:0.1.0-preview
```

| Tag | What it is |
|---|---|
| `<version>` | The Cuprate release `cuprated-<version>`, for `linux/amd64` and `linux/arm64` |
| `latest` | The newest Cuprate release |

Each image is built from the release's own source and Dockerfile, both unmodified except for one linker flag on arm64 (`-lgcc`, which RandomX needs there). A daily job looks for a new release, builds it on native runners for both architectures, checks that the binary reports the release's commit and that a node starts and answers RPC, and only then publishes it. The build has provenance and an SBOM attached.

This isn't made or endorsed by the Cuprate project. If the project publishes its own images ([Cuprate/cuprate#689](https://github.com/Cuprate/cuprate/pull/689)), use those.

## Running it

Cuprate is beta software. Its developers advise against using it for anything serious.

The image runs as user 1000 and has no shell. The blockchain goes in `/home/cuprate/.local/share/cuprate`, which needs a few hundred GB on an SSD.

```bash
mkdir -p data cache && sudo chown 1000:1000 data cache
docker run --rm ghcr.io/arhue/cuprated:0.1.0-preview --generate-config > Cuprated.toml

docker run -d --name cuprated --restart unless-stopped --stop-timeout 120 \
  -p 18080:18080 \
  -v "$PWD/data:/home/cuprate/.local/share/cuprate" \
  -v "$PWD/cache:/home/cuprate/.cache/cuprate" \
  -v "$PWD/Cuprated.toml:/home/cuprate/.config/cuprate/Cuprated.toml:ro" \
  ghcr.io/arhue/cuprated:0.1.0-preview
```

To connect a wallet, set `enable = true` under `[rpc.restricted]` and publish port 18089. Settings are described in the [Cuprate user book](https://user.cuprate.org).

## License

Cuprate is licensed under [AGPL-3.0 and MIT](https://github.com/Cuprate/cuprate/blob/main/LICENSE), depending on the crate. Each image's `org.opencontainers.image.url` label links to the exact source it was built from. The files in this repository are MIT licensed.
