# v3.0.0 - Theme Suggestions & Richer Track Discovery

**Released: December 2026**

## What's new

- **Community theme suggestions** - Users can now suggest future mixtape themes with a proposed title, description, and max submissions value.
- **Upvote-only voting** - Suggested themes support positive voting so communities can signal what they want next.
- **Better mobile theme browsing** - Theme filters animate into their sticky state on mobile, with voting controls kept neatly aligned.
- **Featured users on mixtapes** - Mixtapes now support a `feat.` section so community members can receive credit on mixtape details.
- **Richer Spotify track details** - Track listings now show featured artists, album name, human-readable album release date, duration, and explicit status.
- **Clear submission eligibility feedback** - Spotify search keeps tracks visible while explaining when they do not meet a mixtape's duration, release-year, or explicit-content rules.
- **Total mixtape playing time** - Released mixtapes now show a human-readable total duration beside the track count.
- **Homepage mixtape gallery** - The latest open mixtape and newest released mixtapes each receive a responsive homepage row. Released artwork moves continuously, pauses and grows on hover, and reveals track, album, submitter, and mixtape details.
- **Remembered carousel controls** - A global pause control stops every homepage carousel and remembers the preference across page views.
- **Improved track listings** - Artwork sizing, consistent mobile artwork, spacing, metadata icons, artist styling, description dividers, and like alignment have been refined throughout the app.
- **Sharing and reliability improvements** - Share metadata, authentication, and critical save and conversion flows received additional hardening.
- **Angular 22 migration** - Mixtapes frontend apps were migrated to Angular 22 for current framework support.

## Notes

- The homepage shows the latest Open mixtape without exposing submissions, followed by recent Released mixtapes. Released artwork respects existing visibility and anonymity rules.
- Track eligibility rules are optional and disabled by default for existing and newly created mixtapes.
- Version 2.18.0 was promoted to 3.0.0 before release to reflect the size of the update.
