# Nightjar OS Downloads

Official public release destination for Nightjar OS and its companion iBox utility.

## Downloads

Release assets will appear under [GitHub Releases](https://github.com/ebk1996/nightjar_os_downloads/releases) after the private source repository completes a tagged build and publishes the artifacts here.

Each release is expected to include:

- `nightjar-amd64.iso` — bootable Nightjar OS image.
- `iBox-linux-x86_64.zip` — iBox local QEMU/KVM VM manager package.
- `SHA256SUMS` — checksums for verifying the downloaded files.
- Release notes identifying the source revision and known limitations.

No release asset is published yet. Do not treat the repository's source ZIP or GitHub auto-generated source archive as a bootable installer.

## Verify a download

Download the ISO, iBox archive and `SHA256SUMS` from the same release. In the download directory run:

```bash
sha256sum --check SHA256SUMS
```

Do not install or boot an image if verification fails.

## Source and documentation

- Private source repository: https://github.com/ebk1996/nightjar_os
- NOVA Systems hub: https://fleet.novacode.win/systems/
- Nightjar guide: https://fleet.novacode.win/nightjar/
- iBox guide: https://fleet.novacode.win/ibox/

The source repository is public at https://github.com/ebk1996/nightjar_os. This repository is the public binary distribution channel only.
