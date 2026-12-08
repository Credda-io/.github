# Brand artwork for the org profile

Every file here is COPIED byte for byte from a brand folder. Nothing in this
folder is drawn, resized, recoloured or composited in this repository.

## The Achilles wordmark (current)

| File | Source | Used by |
| --- | --- | --- |
| `achilles-wordmark-black-transparent.png` | `plans/brand/achilles-logo/final/wordmark/` | `profile/README.md` header, light mode |
| `achilles-wordmark-white-transparent.png` | `plans/brand/achilles-logo/final/wordmark/` | `profile/README.md` header, dark mode |

Copied on 2026-12-07. The wordmark is the A mark and "CHILLES" drawn as one
shape. `profile/README.md` references both files by relative path.

**The identity is black and white.** Black artwork on light grounds, white
artwork on dark grounds. The two files differ only in ink.

## The Credda artwork (kept on purpose)

| File | Source | Used by |
| --- | --- | --- |
| `credda-lockup-black.png` | `core/packages/design/brand/` | The members-only profile in `.github-private` |
| `credda-lockup-white.png` | `core/packages/design/brand/` | The members-only profile in `.github-private` |
| `credda-mark-black.png` | `core/packages/design/brand/` | The members-only profile in `.github-private` |
| `credda-mark-white.png` | `core/packages/design/brand/` | The members-only profile in `.github-private` |

The public profile no longer shows these. They stay because the members-only
profile in `achilleshq/.github-private` hotlinks them with absolute
`raw.githubusercontent.com` URLs on `main`. A private repository's raw URLs need
a token, so that profile has to load its images from this public repository.
Deleting or renaming these files breaks that page. Update `.github-private`
first, then remove them here.

## Rules

**Never hand-edit any of these.** To change one, change the brand folder and
copy the result across again. Verify a copy by hashing both files with
`shasum -a 256` and comparing, not by looking at them.

**Copy the pixels, do not composite them.** Pasting an RGBA image using itself
as a mask blends every partially transparent pixel toward the empty canvas, so
each antialiased edge darkens. The artwork looks identical and is not.

**Filenames are not evidence.** Files in this folder's history have carried
artwork their names did not describe. If you are not sure what a file contains,
open it.

## What is NOT here

The Credda seal lockup and seal mark (`creddaseal*`), the three-lobe mark, the
long lockup and the standalone C. All were retired in 2026 and should appear on
no surface.
