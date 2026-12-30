# Morphe YouTube Custom Patches

A standalone Morphe patch source for YouTube **21.35.448**.

## Included patches

1. **Hide Shorts Dimming** — removes the targeted dark overlays from the Shorts player.
2. **Auto-Expand Video Description** — automatically expands the full description when the video description panel opens.
3. **Shorts Play/Pause Feedback Background** — removes the dark circular background behind the centered Shorts play/pause feedback icon.
4. **Scroll Comments to Top** — tapping the comments panel heading scrolls the comments list to the top.
5. **Timestamp Quality Menu** — tapping the player timestamp opens the video quality menu; double-tapping retains the elapsed/remaining-time toggle.
6. **Shorts Search Filter Fix** — keeps Shorts hidden in general search results while allowing them when the explicit Type → Shorts filter is selected.
7. **Pause on Audio Interrupt** — pauses playback instead of lowering YouTube's volume when another app plays a sound.
8. **Hide Members-Only Shorts** — hides members-only Shorts only from a channel's Shorts tab; Home feed and general Shorts lists are unaffected.

## Compatibility

- YouTube: `21.35.448`
- Package: `com.google.android.youtube`
- Morphe Patches base: `2.9.0-dev.4`
- Bundle version: managed automatically through `patches-bundle.json` and the latest successful test build.

## Installation

In Morphe Manager, open **Sources** → **+** → **Remote**, then add this repository URL:

`https://github.com/dlgudtjq123-collab/morphe-youtube-patches-release`

The repository metadata is `patches-bundle.json`.

## Build and release process

Successful builds from the private development source are checked for patch discovery, archive integrity, DEX payload, and English patch descriptions. A successful eight-patch build is published as a versioned GitHub pre-release, and `patches-bundle.json` is updated to point Morphe Manager to the newest build.

No manual MPP download or source URL change is needed for each test build.

When a pre-release passes device testing, that same version can be promoted to a stable release. Earlier versions remain in GitHub Releases for rollback and comparison.

## Verification status

The eight-patch development build v0.1.10 has passed GitHub Actions compilation, eight-patch discovery, MPP archive-integrity, DEX payload, and English-description checks. Actual behavior on a device has not yet been confirmed. In particular, Auto-Expand Video Description is a known non-working item pending repair and must not be treated as verified. Build success is not proof of runtime functionality.

## Development

The development source is maintained separately in a private repository.
