# December 2026

- [removed] Sentry and unused dependencies.
- [changed] Gamend 1.1.1641 at least.
- [security] Dependencies with known vulnerabilities updated, among them Phoenix, LiveView, Mint, Oban Web, Postgrex and Apple sign-in.

# November 2026

- [added] Release images on GHCR, and a bare `docker build .` builds the release.
- [added] A welcome redemption code and a link to gamend.org on the home page.
- [changed] Core's stylesheet is one import, with Gamend's colours.

# October 2026

- [added] Demo content on an empty server's first boot.
- [removed] Play from the navigation, for now.

# September 2026

- [changed] Elixir 1.20, gamend from Hex or a sibling checkout, and updated dependencies.
- [changed] Content pages, WebRTC servers and token lifetimes come from core.
- [fixed] The Docker image, digested assets, branding and a generated `.env.example`.
- [removed] Dead OAuth config and `Dockerfile.postgres`.

# August 2026

- [added] CI, and dependencies that match gamend's.

# July 2026

- [breaking] Renamed to Gamend, with `GAMEND_*` settings and UUIDv7 ids.
- [added] Quests, matchmaking, tournaments, lobby state and data retention.
- [removed] Achievements, replaced by quests.

# April 2026

- [added] Native HTTPS, account activation, sitemap, roadmap and three languages.

# March 2026

- [added] Achievements, rate limiting, and WebSocket and WebRTC updates.

# February 2026

- [added] Groups, parties, notifications, chat, the changelog and the blog.
