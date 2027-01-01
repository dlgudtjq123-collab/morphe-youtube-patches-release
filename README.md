# Morphe YouTube Custom Patches

A standalone Morphe `.mpp` source for YouTube **21.35.448**, containing ten distinct custom patches.

## Included patches

1. **Hide Shorts Dimming** — removes the dark translucent overlay displayed on the Shorts player.
2. **Auto-Expand Video Description** — automatically expands the full description when its player panel opens.
3. **Remove Shorts Control Background** — removes the dark circular feedback background behind the Shorts play/pause icon.
4. **Scroll Comments to Top** — tapping the comments panel header scrolls the comments list to the top.
5. **Timestamp Quality Menu** — tapping the player timestamp opens the video-quality menu; double-tapping retains YouTube's elapsed/remaining-time action.
6. **Shorts Search Filter Fix** — keeps Shorts hidden in general search results while showing them when Type → Shorts is explicitly selected.
7. **Pause on Audio Interrupt** — pauses YouTube when another app starts playing audio.
8. **Hide Members-Only Shorts** — hides membership-only Shorts only in a creator's channel-page Shorts tab; the Home feed and general Shorts lists are not targeted.
9. **Show Upload Dates** — replaces relative upload-age text on feed and compact video cards with the video's public publication date.
10. **Visual Preferences Icons** — adds icons to YouTube, Morphe, and ReVanced preference entries, with seven selectable RVX settings-menu icon styles.

## Dependencies and coexistence

- **Show Upload Dates** requires Morphe's native **Translate posts** patch. Keep Morphe's native **Hide upload time** setting disabled; otherwise YouTube removes the relative-age text before this patch can replace it.
- **Hide Members-Only Shorts** and **Shorts Search Filter Fix** require Morphe's native **Hide Shorts components** patch.
- **Pause on Audio Interrupt** has behavior opposite to Morphe's native **Ignore audio focus** option. Turn **Ignore audio focus** off when using the custom pause option; do not enable both.
- Hide Search and Hide Subscriptions launcher shortcuts are available through Morphe's native **Navigation bar** patch. The duplicate custom Hide Shortcuts patch was removed to avoid editing the same `main_shortcuts.xml` entries twice.

## Intentionally excluded

- **Custom DPI** — excluded because it previously caused the Morphe settings screen to lose its dark appearance.
- **Dual Captions** — not duplicated because the needed capability is already available in Morphe.
- **Disable Auto Chapters** — overlaps the native Morphe patch set.
- **Hide Shortcuts** — replaced by Morphe's native Navigation bar options to avoid XML patch conflicts.

Other functions already present in Morphe, such as its flyout-menu, accessibility-dialog, feed-flyout, channel-search, video-card, Shorts-history, transcript-copy, reverse-playlist, and volume-normalization options, are not re-added.

## Upstream basis

Cross-checked on January 1, 2027 against [Anddea v5.0.0](https://github.com/anddea/revanced-patches/releases/tag/v5.0.0), [Reseam v1.26.0](https://github.com/Reseam/patches/releases/tag/v1.26.0), and the Morphe v2.9.0-dev.8 target baseline.

- Six patches adapt Anddea features: Shorts dimming, description auto-expand, Shorts control background removal, comments scroll-to-top, timestamp quality menu, and Visual Preferences Icons.
- Pause on Audio Interrupt and Show Upload Dates are independent Morphe-targeted implementations of features also available in Reseam. They are not binary copies of the newer Reseam runtime.
- Shorts Search Filter Fix and channel Shorts-tab-only membership hiding are Morphe-specific integrations.

Anddea v5.0.0 uses a different patch runtime, and Reseam v1.26.0 lists YouTube 21.40.166 and 21.51.370 as tested versions. This bundle is adapted to the Morphe Patcher and YouTube 21.35.448 target; upstream project version numbers do not imply device-side verification of this bundle.

## Compatibility

- Package: `com.google.android.youtube`
- YouTube: `21.35.448`
- Morphe Patches baseline: `2.9.0-dev.8`

## Installation

In Morphe Manager, open **Sources** → **+** → **Remote**, then add this repository:

`https://github.com/dlgudtjq123-collab/morphe-youtube-patches-release`

Or use the Manager add-source link:

https://morphe.software/add-source?github=dlgudtjq123-collab/morphe-youtube-patches-release

The source metadata is `patches-bundle.json`. The source URL does not change between bundle versions; refresh the existing source to receive the newest published build.

## Release and verification

GitHub Actions builds the standalone MPP, verifies exactly ten named custom patches are discoverable, checks archive integrity and required resources, and validates English and Korean setting labels. Successful builds are published as versioned test pre-releases. A successful CI build verifies packaging and patch discovery, not actual device behavior; runtime testing remains a separate step.

Previous versions remain in GitHub Releases for rollback and comparison.

## Attribution

- Visual Preferences Icons, Shorts dimming, description auto-expand, Shorts control background removal, comments scroll-to-top, and timestamp quality menu are adapted from [Anddea revanced-patches](https://github.com/anddea/revanced-patches) (GPL-3.0). Original Visual Preferences Icons author: anddea.
- Shorts Search Filter Fix integrates with Morphe's GPL-3.0-licensed ShortsFilter implementation.
- Pause on Audio Interrupt and Show Upload Dates are independent implementations of behavior also available in [Reseam patches](https://github.com/Reseam/patches). No Reseam source files are copied into this bundle.