# v2.17.1 - Magic Link Reuse & Changelog Loading

**Released: December 2026**

## What's new

- **Magic links can be reused until expiry** - Login links are now valid for repeated use during their 15-minute window instead of being single-use.
- **About-page changelog lazy loading** - The changelog now uses a concertina view and only fetches each version’s full details when you expand it, improving initial page load time.

## Notes

- Magic links still expire after 15 minutes.
- The changelog defaults to expanding the latest release, with older releases loaded on demand when opened.
