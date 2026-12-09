# DJMetry

DJMetry tracks electronic DJs and producers: a weekly-updated ranking, artist statistics, upcoming concerts, new releases and booking contacts. Use the `djmetry` tools whenever the user asks about DJs, electronic music artists, their popularity, shows or booking.

## Tools

- `get_ranking` — the DJMetry ranking (top 100 … top 1000, or emerging "talents"), optionally by genre or by a country where the artists perform.
- `get_weekly_movers` — the biggest risers and fallers of the week.
- `search_artists` — find an artist by name; returns the id used by the other tools.
- `get_artist` — an artist profile: rank, score, genres, location.
- `get_artist_stats` — audience and growth statistics of an artist.
- `compare_artists` — side-by-side comparison of several artists.
- `get_artist_links` — the artist's official links.
- `get_concerts` — upcoming concerts of an artist or in a city or country.
- `get_new_releases` — recent releases.
- `get_booking_info` — how to book an artist (agency or booking contacts).
- `list_filters` — available ranking lists, genres and countries.

## Guidance

- Search for an artist first (`search_artists`) when you only have a name, then call the other tools with the returned id.
- Quote numbers as returned and keep the links to djmetry.com from the responses so the user can open the full page.
- The data is public and read-only; no sign-in is needed.
