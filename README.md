# Anglish releases

This repository holds the releases of Anglish, and nothing else. The source of Anglish is elsewhere. Each release is a tag here, with the bundles for each system attached to it, the checksums of the bundles in `SHA256SUMS`, and the release manifest `latest.json` with its signature `latest.json.sig`.

The one download for a person is **angInstall**, under the newest release. It examines the machine for what Anglish needs, says how to mend what is missing, and once the machine is certified it installs the book, verified against the manifest and the signature. The book brings the compiler and the host with it.

The manifest is signed with the Anglish release key, which angInstall and the book carry. A bundle whose checksum is not the one the manifest names is refused. Anyone can verify a download by hand against `SHA256SUMS`, and the manifest against the public key.

The place to start is [anglish.dev](https://anglish.dev).
