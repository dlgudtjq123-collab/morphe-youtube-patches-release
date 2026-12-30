# Morphe YouTube Custom Patches

A standalone Morphe patch source for YouTube **21.35.448**, with nine distinct custom patches.

## Included patches

1. **Hide Shorts Dimming** — removes the targeted dark overlays from the Shorts player.
2. **Auto-Expand Video Description** — automatically expands the full description when the video description panel opens.
3. **Shorts Play/Pause Feedback Background** — removes the dark circular background behind the centered Shorts play/pause feedback icon.
4. **Scroll Comments to Top** — tapping the comments panel heading scrolls the comments list to the top.
5. **Timestamp Quality Menu** — tapping the player timestamp opens the video quality menu; double-tapping retains the elapsed/remaining-time toggle.
6. **Shorts Search Filter Fix** — keeps Shorts hidden in general search results while allowing them when the explicit Type → Shorts filter is selected.
7. **Pause on Audio Interrupt** — pauses playback instead of lowering YouTube's volume when another app plays a sound.
8. **Hide Members-Only Shorts** — hides members-only Shorts only from a channel's Shorts tab; Home feed and general Shorts lists are unaffected.
9. **Show Upload Dates** — replaces relative upload-age labels on feed and compact video cards with the video's public publication date. Requires Morphe's native **Feed view count** patch to supply shared video-ID tracking; its own view-count display setting can remain disabled. The custom switch is under **Advanced**. Keep Morphe's native **Hide upload time** setting disabled, or YouTube removes the relative-age text before this patch can replace it.

## Compatibility

- YouTube: `21.35.448`
- Package: `com.google.android.youtube`
- Morphe Patches base: `2.9.0-dev.7`
- Bundle version: managed automatically through `patches-bundle.json` and the latest successful test build.

## Installation

In Morphe Manager, open **Sources** → **+** → **Remote**, then add this repository URL:

`https://github.com/dlgudtjq123-collab/morphe-youtube-patches-release`

The repository metadata is `patches-bundle.json`.

## Build and release process

Successful builds from the private development source are checked for patch discovery, archive integrity, DEX payload, and English patch descriptions. A successful nine-patch build is published as a versioned GitHub pre-release, and `patches-bundle.json` is updated to point Morphe Manager to the newest build.

No manual MPP download or source URL change is needed for each test build.

When a pre-release passes device testing, that same version can be promoted to a stable release. Earlier versions remain in GitHub Releases for rollback and comparison.

## Verification status

The latest nine-patch development build has passed GitHub Actions compilation, nine-patch discovery, MPP archive-integrity, DEX payload, and English-description checks. Actual behavior on a device has not yet been confirmed. The four previously reported runtime failures remain under active device verification, and Show Upload Dates requires the native Feed view count patch for video-ID tracking. The four previously reported runtime failures (Scroll Comments to Top, Timestamp Quality Menu, Auto-Expand Video Description, and Pause on Audio Interrupt) remain unverified after the current code changes. They must not be treated as working until device testing confirms them. Build success is not proof of runtime functionality.

## Development

The development source is maintained separately in a private repository.
