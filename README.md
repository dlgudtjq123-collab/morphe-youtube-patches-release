# Morphe YouTube Custom Patches

A standalone Morphe patch source for YouTube **21.35.448**.

## Included patches

1. **Hide Shorts Dimming** — removes the targeted dark Shorts overlays.
2. **Auto-Expand Video Description** — automatically expands the video description.
3. **Shorts Play/Pause Feedback Background** — removes the dark circular background behind the centered Shorts play/pause feedback icon.
4. **Scroll Comments to Top** — tapping the comments heading scrolls the comments list to the top.
5. **Timestamp Quality Menu** — tapping the timestamp opens the quality menu; double-tapping retains the elapsed/remaining-time toggle.
6. **Shorts Search Filter Fix** — keeps Shorts hidden in general search while allowing the explicit Type → Shorts filter.

## Compatibility

- YouTube: `21.35.448`
- Package: `com.google.android.youtube`
- Morphe Patches: `2.9.0-dev.4`
- Current bundle version: `0.1.1` (automated test pre-release)

## Installation

In Morphe Manager, open **Sources** → **+** → **Remote**, then add this repository URL:

`https://github.com/dlgudtjq123-collab/morphe-youtube-patches-release`

The repository metadata is `patches-bundle.json`.

## Build and release process

Every successful build from the private `fix-six-runtime-verification` branch is automatically checked and published as a versioned GitHub pre-release. The `patches-bundle.json` metadata is updated to point Morphe Manager to the newest build. No manual MPP download or source URL change is needed for each test build.

When a pre-release passes device testing, that same version can be promoted to a stable release. Earlier versions remain in GitHub Releases for rollback and comparison.

## Verification status

The current `v0.1.1` pre-release passed CI compilation, six-patch discovery, MPP archive-integrity, and resource checks. Actual behavior on a device has not yet been confirmed for all six patches. Build success is not proof of runtime functionality.

## Development

The development source is maintained separately in a private repository.
