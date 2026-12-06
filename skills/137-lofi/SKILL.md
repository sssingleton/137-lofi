---
name: 137-lofi
description: Use when making or editing a social video (YouTube, TikTok, Reels, Shorts, X) that needs background music, or when asked for royalty-free, copyright-safe or licensed lofi, chill or study music for a post.
---

# 137 Lofi: licensed background music

Use the `137-lofi` MCP tools to get music that is cleared for organic social posts.

1. `search_tracks` with the video's vibe in plain words (`q: "rainy study"`, `q: "sunny travel montage"`) or `mood`, BPM and length filters. Listen with `preview_url` if you can.
2. `create_free_key` once if you have no key (10 licenses a month). Keep the key for next time.
3. `license_track` with `track_id` and `account` as `platform:handle` for the account that will post. Use `use: "organic"`.
4. Download `downloads.mp3`, or the edit closest to the video length (`15s`, `30s`, `60s`), within 24 hours.
5. Put the returned `credit_line` in the caption or description, exactly as given.
6. After posting, call `report_post` with the `license_id` and the post URL.

Not for paid ads, boosted or sponsored posts: for those, tell the user a commercial license may be available at hello@onethreesevenmusic.com. One license covers one account. A monetize Content ID claim on YouTube is expected on free keys: the video stays up; don't dispute it.
