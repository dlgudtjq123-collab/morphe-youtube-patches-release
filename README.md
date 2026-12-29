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
- Bundle version: `0.1.0`

## Installation

In Morphe Manager, open **Sources** → **+** → **Remote**, then add this repository URL:

`https://github.com/dlgudtjq123-collab/morphe-youtube-patches-release`

The repository metadata is `patches-bundle.json`.

## Verification status

The CI build completed successfully and the generated `.mpp` archive passed archive-integrity and patch-discovery checks. Actual behavior on a device has not yet been confirmed for all six patches. Do not treat the build checks as proof of runtime functionality.

## Development

The development source is maintained separately in a private repository.
