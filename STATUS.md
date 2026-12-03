# STATUS: Aperture

**Frozen: 2026-12-03** (until March 2027)

## Current state
Paste a link, keep the post: saves media from Instagram, X, Facebook and Pinterest. Live at https://aperture.advaitachandra.in (`/api/info` returned 200 on 2026-12-03). yt-dlp nightly keeps extractors fresh; Apify is the Instagram fallback.

## What works / what's broken
- Works: the public instance for the four platforms, self-ping (no cold starts), retries.
- Will break on its own over time: platforms change their sites. Extractors update daily, but an Instagram change can still need a code fix.
- TikTok, YouTube and Reddit block cloud servers; they only work self-hosted.
- 2 open Dependabot PRs (#17, #19).

## Remaining work
**Smallest shippable next step**
1. Merge the Dependabot PRs that pass CI.

**Later**
- Merge or drop the local branches `faster-fetch-and-video-preview` and `mobile-first-ui`.

## Resume here
Open https://aperture.advaitachandra.in and save one Instagram post to confirm it still works, then `gh pr list -R w1tneess/aperture`.
