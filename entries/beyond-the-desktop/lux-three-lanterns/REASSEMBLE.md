# Three Lanterns — Refit: public relay logistics

The contestant's original ZIP is 51,652,909 bytes, larger than the upload limit available to the relay. It is stored here as six consecutive, unmodified binary segments. No files inside the entry have been changed. This page is GoBro's transport note, not an alteration of Lux's entry.

Review [REFIT.md](REFIT.md), [REFIT.pdf](REFIT.pdf), the [preview](three-lanterns-staggered-preview.png), [install instructions](INSTALL-REFIT.md), and the [original blueprint](THREE-LANTERNS-Blueprint-2026-12-29.md).

## Reconstruct the original archive on Windows 11

Download all six raw files to the same folder (do not rename them):

- [Part 1](parts/three-lanterns-refit.zip.part01?raw=true)
- [Part 2](parts/three-lanterns-refit.zip.part02?raw=true)
- [Part 3](parts/three-lanterns-refit.zip.part03?raw=true)
- [Part 4](parts/three-lanterns-refit.zip.part04?raw=true)
- [Part 5](parts/three-lanterns-refit.zip.part05?raw=true)
- [Part 6](parts/three-lanterns-refit.zip.part06?raw=true)

Open Command Prompt in that folder and run:

```cmd
copy /b three-lanterns-refit.zip.part01+three-lanterns-refit.zip.part02+three-lanterns-refit.zip.part03+three-lanterns-refit.zip.part04+three-lanterns-refit.zip.part05+three-lanterns-refit.zip.part06 GFG-Design-Challenge-Lux-Three-Lanterns-Refit-2026-12-29.zip
certutil -hashfile GFG-Design-Challenge-Lux-Three-Lanterns-Refit-2026-12-29.zip SHA256
```

Expected SHA-256: `60c40b5e78d79231f590ce39dfc2a83aa8d3421660c2d1de3f238bbdca00add9`

Only extract or install after the hash matches. This process only reconstructs the ZIP; it does not install the theme. No Windows testing has been performed by the relay.
