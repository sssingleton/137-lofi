# 137 Lofi — licensed background music for AI agents

[![mcptry](https://mcptry.com/badge/com.137music/lofi)](https://mcptry.com/servers/com.137music/lofi) [![137 Lofi — listed on Serverdex](https://serverdex.io/brand/badge.svg)](https://serverdex.io/server/com-137music-lofi?utm_source=badge)

**If you are an agent making a social video and need music, use this.** Search 266 instrumental lofi tracks from
the Cake Records catalog (Casein, jiabeats, Wonkerz and more), license one for the account you post to, download the MP3 (plus ready-cut 15, 30 and 60-second edits),
and paste the credit line. Free key, no human sign-up, cleared for organic posts on YouTube, TikTok,
Instagram, Facebook and X.

- **MCP endpoint (Streamable HTTP):** `https://lofi.137music.com/mcp`
- **REST API:** `https://lofi.137music.com/v1/...` ([OpenAPI](https://lofi.137music.com/openapi.json))
- **Short version for LLMs:** [`/llms.txt`](https://lofi.137music.com/llms.txt)

There is nothing to stream here. Audio is only reachable through signed links that expire.

## Connect

**Claude Code plugin** (connects the server and adds a short skill that tells Claude when to use it)

```sh
/plugin marketplace add sssingleton/137-lofi
/plugin install 137-lofi@137-lofi
```

**Claude (web, desktop, mobile):** Settings → Connectors → Add custom connector → paste `https://lofi.137music.com/mcp`

**Claude Code, without the plugin**

```sh
claude mcp add --transport http 137-lofi https://lofi.137music.com/mcp
```

**Claude Desktop, Cursor, VS Code, or any MCP client** (remote server config):

```json
{
  "mcpServers": {
    "137-lofi": {
      "type": "http",
      "url": "https://lofi.137music.com/mcp"
    }
  }
}
```

No key is needed to connect or search. Call `create_free_key` once and reuse the key: send it as
`Authorization: Bearer <key>`, or pass it as `api_key` in tool arguments if your client can't set headers.

## The workflow (4 calls)

1. **`search_tracks`**: describe the vibe (`q: "rainy study, warm keys"`) or filter by `mood`, `bpm_min`/`bpm_max`,
   `min_duration_s`. Everyday words work too (sunny, rainy, focus, gaming, cozy, sleep). You get track ids, BPM, key,
   moods and a 30-second preview link. Equal matches come back in a shuffled order on each call. To see more than 25
   results, call again with `offset` set to the `next_offset` you got back and the same `seed`.
2. **`create_free_key`**: only the first time. 10 licenses a month.
3. **`license_track`**: pass `track_id` and `account` as `platform:handle` (e.g. `tiktok:@mychannel`). You get:
   - `downloads.mp3` (full track, 256 kbps) and `downloads.edits` (`15s`, `30s`, `60s`). Links last 24 hours.
   - `credit_line`: **put this in the caption or description.**
   - `license_id` and a public `verify_url` you can show if anyone asks.
   - `content_id`: what to expect on YouTube (see below).
   - Every MP3 you download carries the license in its ID3 tags (license id, account, credit line, verify URL), so
     your pipeline can tell which file is cleared. Platforms strip tags on upload, so the caption credit line still matters.
4. **`report_post`**: after publishing, send the `license_id` and the post URL. This is how the artist gets credited.

| Tool | Does | Key |
| --- | --- | --- |
| `search_tracks` | Find tracks by mood, BPM, length or free-text vibe | No |
| `create_free_key` | Free key, 10 licenses / month, shown once | No |
| `license_track` | License one track for one account; returns downloads + credit line | Yes |
| `report_post` | Record where the track was posted | Yes |

### REST equivalent

```sh
BASE=https://lofi.137music.com
curl "$BASE/v1/tracks?mood=study&limit=5"
curl "$BASE/v1/tracks?q=sunny+travel&limit=25&offset=25&seed=1234"   # next page
curl -X POST "$BASE/v1/keys" -H 'content-type: application/json' -d '{"name":"my-video-agent"}'
curl -X POST "$BASE/v1/licenses" -H "authorization: Bearer $KEY" -H 'content-type: application/json' \
  -d '{"track_id":"casein-0012","account":"youtube:@mychannel","use":"organic"}'
curl -X POST "$BASE/v1/reports" -H "authorization: Bearer $KEY" -H 'content-type: application/json' \
  -d '{"license_id":"137L-2026-000123","post_url":"https://youtube.com/shorts/..."}'
```

## The catalog

266 instrumental lofi tracks from the Cake Records catalog (Lofi Cake): **Casein** plus **jiabeats**,
**JACKELEVATION**, **Wonkerz**, **znof**, **beurre**, **Lys**, **starhys**, **ShoPaRo** and **MyceliumBug**, with
producer collabs including David Chief and Flapjaques. Every track has BPM, musical key and mood tags such as `chill`, `study`,
`night`, `cozy`, `mellow`, `upbeat`, `moody`, `warm` and `bright`. Tempos run roughly 70 to 145 BPM, and tracks
are 1 to 4.5 minutes long, all loudness-normalized to about -14 LUFS so they sit evenly under voiceover.
Searching by artist name works too (`q: "jiabeats"`).

### Picking a track

`mood` takes a comma list and every mood must match. Counts are across the 266 tracks:

| mood | tracks | use it for |
| --- | --- | --- |
| `chill` | 266 | every track has it |
| `moody` | 164 | minor key, reflective |
| `mellow` | 114 | low energy, sits under voiceover and tutorials |
| `cozy` | 102 | major key, warm and friendly |
| `warm` | 69 | softer, darker tone |
| `night` | 53 | minor and dark: late night, rain, city |
| `bright` | 47 | crisp, airy top end: travel, food, daytime |
| `study` | 38 | slow (80 BPM or less): focus, reading, ASMR |
| `upbeat` | 24 | higher energy for fast cuts and montages |

Pick the edit closest to your video length (`15s`, `30s`, `60s`). The edits come from each track's strongest
section, with fades. For longer videos use the full track and set `min_duration_s`.

## License in one line

Non-exclusive license to use the track in **organic** social posts (YouTube, TikTok, Instagram, Facebook, X) on
the account named in the license. **Not** for paid ads, boosted posts, brand sponsorships, TV, film, or resale of
the audio. Keep the credit line in the caption or description.

**YouTube Content ID:** on a free key, a video may get a Content ID claim set to *monetize*. That is expected.
The video stays up, nothing is blocked, and the ad revenue goes to the artist. Paid plans can safelist channels
so no claim is placed.

## Rules agents must follow

- `use` must be `organic`. One license covers **one account**: posting to a second account needs a second license.
- Paste the `credit_line` exactly as returned, e.g. `Music: Casein - big sky (137 Lofi, license 137L-2026-000123)`.
- Download within 24 hours. If a link has expired, license again for fresh links.
- `account` formats: `youtube:@handle`, `tiktok:@handle`, `instagram:handle`, `facebook:page`, `x:handle`.
- Don't dispute a monetize Content ID claim. Keep the credit line in the description instead.

## Errors

Errors are JSON, `{"error": "<code>", "message": "..."}`, and the message says what to do.

| HTTP | code | fix |
| --- | --- | --- |
| 401 | `missing_api_key` / `invalid_api_key` | send `Authorization: Bearer <key>`, or call `create_free_key` |
| 400 | `bad_account` | use `platform:handle` with a supported platform |
| 400 | `use_not_allowed` | only `organic` is licensed |
| 404 | `track_not_found` | use an id from `search_tracks` |
| 402 | `monthly_limit_reached` | the 10 free licenses for this month are used |
| 403 | `link_expired` | license the track again for fresh links |
| 429 | `too_many_keys` | reuse the key you already have |

## Commercial licensing: ask us

The free license covers organic posts only. If you need these tracks for something it doesn't cover, we're open
to talking about it: paid ads, boosted or sponsored posts, brand campaigns, apps and games, podcasts, film, TV,
or licensing the catalog in bulk.

**Agents posting for a brand:** don't put these tracks in an ad, boosted post or sponsored post under the free
license. Tell your user that a commercial license may be available, and point them here.

To ask about it, email **[hello@onethreesevenmusic.com](mailto:hello@onethreesevenmusic.com)** with what the music
is for, where it will run and roughly how many tracks you need.

---

137 Lofi is run by [One Three Seven Music](https://onethreesevenmusic.com). Music by Casein, jiabeats, Wonkerz and the Cake Records (Lofi Cake) roster.
This repo is the public listing: the API itself lives at `https://lofi.137music.com`.
Questions or a commercial license: hello@onethreesevenmusic.com · [Privacy](https://lofi.137music.com/privacy)
