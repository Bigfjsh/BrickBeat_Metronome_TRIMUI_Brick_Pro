# BrickBeat release checklist

This is a preparation checklist, **not** a claim that a public release is ready.

## Code and provenance
- [ ] Obtain the matching complete BrickBeat source archive and verify the version and Git commit.
- [ ] Review repository contents for secrets, personal configuration, generated backups, logs, and binary leftovers.
- [ ] Determine a source-code license suitable for the code you own; do not apply it indiscriminately to third-party content.
- [ ] Record notices and permissions for every bundled sound, artwork, font, and library.
- [ ] Exclude or replace every asset that is not cleared for redistribution (see [asset review](THIRD_PARTY_ASSETS.md)).

## Build and test
- [ ] Build for TrimUI Brick Pro StockOS (Linux AArch64) from the chosen source commit.
- [ ] Verify launcher paths and required dependencies.
- [ ] Install a full application package on a clean SD-card application directory.
- [ ] Test tempo, accents, subdivisions, Basic Sound Sets, Tight/Round, independent Custom states, Master Volume, input navigation, timer, and vibration alarm.
- [ ] Test persistence across preset switches and app restarts.
- [ ] Record device-tested firmware version and any remaining limitations.

## Publish
- [ ] Prepare README and authentic device screenshots.
- [ ] Create a Git tag matching the tested version.
- [ ] Build a complete application ZIP with a clear installation layout.
- [ ] Generate and publish SHA-256 checksums.
- [ ] Create a GitHub Release only after licensing and device checks pass.

**Current status:** No public release has been approved. Local development archives are for private evaluation, not redistribution.
