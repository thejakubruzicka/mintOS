# MintOS 27 updates

Computers with MintOS 27 look for new versions in the release **[MintOS 27 updates](https://github.com/thejakubruzicka/mintOS/releases/tag/mintos27-updates)** of this repository. People see them in **Settings > System > Software Update**, so there is nothing to download by hand.

The release always holds the newest version, in four files:

| File | What it is |
|---|---|
| `update.json` | the version's name, what it brings, and the size and SHA-256 of every package |
| `update.json.sig` | the signature of that file |
| `mintos-….pkg.tar.zst` | MintOS: the desktop, its apps and settings |
| `mintos-parts-….pkg.tar.zst` | drivers and packages that only some computers need |

Everything else comes from Arch Linux, signed by Arch.

## The key

Every update is signed with MintOS's own key, and a computer takes nothing that is not. [`mintos-2027.pem`](mintos-2027.pem) is the public half of it. Every MintOS from 27.0 Release Candidate 2 on has it built in, in `/usr/lib/mintos/keys`.

- Kind of key: EC P-384, signatures with SHA-384
- Fingerprint (SHA-256 of the key in DER form): `35c007dfb10d1c3ee0af1feda67550e9411a7002204260e79028dae73c8956d5`

To check an update by hand:

```sh
openssl dgst -sha384 -verify mintos-2027.pem -signature update.json.sig update.json
sha256sum *.pkg.tar.zst      # the same sums stand in update.json
```

The secret half is nowhere online. A file that is not signed with this key is not from MintOS.
