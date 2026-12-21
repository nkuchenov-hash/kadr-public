# KADR Public

This repository is the canonical public distribution layer for KADR / КАДР.

## What belongs here

- Public website and documentation
- Public release history
- Versioned Windows installer release assets
- Versioned Android Companion APK release assets
- Public checksums / build metadata

## What does not belong here

The private KADR application source, signing material, internal architecture, private CI implementation, credentials, and development-only files remain in the private `nkuchenov-hash/KADR` repository.

## Distribution rule

The official download page links to versioned GitHub Release assets listed with their checksums and source commits in `version.json`. The current stable Windows release is offered separately from the newer Windows and Android release candidates. The site also offers a separate macOS preview through `assets/site.js`.

A stable matched Windows/Android pair requires validation through the private **Integrated Release** workflow. Independently built candidates must not be presented as a validated pair or promoted to stable based only on build success.

Old public releases remain versioned in GitHub Releases for traceability.

Public site: https://nkuchenov-hash.github.io/kadr-public/
