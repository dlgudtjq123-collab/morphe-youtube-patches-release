# Morphe YouTube Custom Patches

A standalone Morphe patch source for YouTube **21.35.448**, with twelve distinct custom patches.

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
10. **Hide Shortcuts** — independently removes selected Explore, Subscriptions, Search, and Shorts shortcuts from the YouTube app icon's Android long-press menu. Shorts is selected by default. Explore is skipped when the installed YouTube resources do not contain that shortcut.
11. **Disable Auto Chapters** — removes YouTube-generated automatic chapters while preserving uploader-added chapters.
12. **Visual Preferences Icons** — adds icons to YouTube, Morphe, and ReVanced preference entries, with seven selectable RVX settings-menu icon styles and an option to apply icons to all settings menus. Adapted from Anddea's original GPL-3.0 implementation; original author: anddea.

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

Successful builds from the private development source are checked for twelve-patch discovery, archive integrity, DEX payload, English and Korean setting checks, and required icon resources. A successful twelve-patch build is published as a versioned GitHub pre-release, and `patches-bundle.json` is updated to point Morphe Manager to the newest build.

No manual MPP download or source URL change is needed for each test build.

When a pre-release passes device testing, that same version can be promoted to a stable release. Earlier versions remain in GitHub Releases for rollback and comparison.

## Verification status

A source build and the MPP packaging checks must complete successfully before a release is published. Actual behavior on a device is a separate verification step. The four previously reported runtime failures (Scroll Comments to Top, Timestamp Quality Menu, Auto-Expand Video Description, and Pause on Audio Interrupt) remain unverified until device testing confirms them. Show Upload Dates requires Morphe's native Feed view count patch for video-ID tracking. Hide Shortcuts exposes four independent patch options. Visual Preferences Icons changes settings drawable resources and XML; confirm that YouTube and Morphe settings screens open normally after applying it. Build success is not proof of runtime functionality.

## Hide Shortcuts options

The patch exposes separate Explore, Subscriptions, Search, and Shorts booleans in Morphe Manager's patch options. Only the selected Android launcher shortcuts are removed; the patch does not alter in-app navigation buttons. The default selection hides Shorts only.

## Development

The development source is maintained separately in a private repository.
