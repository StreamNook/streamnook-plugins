# Ad-Free Playback changes

## 0.5.1 (2026-12-17)

- Eliminated preroll and midroll ad leaks, DCM ad slips, and settings-panel race conditions so streams stay clean through ad breaks and settings changes.
- Declines cleanly when no proxy or relay sources are enabled, refuses subscriber-only streams instead of retrying, and falls back from embed to site playback tokens when needed.
- Requires a clean auth peek on settings pivots and hardens the down-timer re-enable guard so streams recover smoothly without false resets.

Needs StreamNook 8.10.1 or later.

## 0.5.0 (2026-12-14)

- Cleaner settings panel in Integrations: see live blocking status and ad-break stats at a glance, with Region, Source order, custom proxies/servers, and a live Sources health check tucked inside Advanced.
- Faster, more reliable failover: pruned 8 dead shared servers down to the 5 live ones, checks backup sources concurrently when an ad break slips through without restarting an active preroll, holds transient CDN sequence hiccups cleanly, and preserves room for your own proxy when shared servers stall. Requested by FlasH_Sr (SN-609).
- Settings stay with the plugin: migrates your existing ad-blocking settings automatically, scores shared servers by real playback answers, and switches streams back cleanly if the plugin stops or updates.

Needs StreamNook 8.10.1 or later.

## 0.4.6 (2026-12-03)

- The backup stream during an ad break works on Windows. Since December 1, Twitch had been sending Ad-Free Playback empty answers when it asked for a second copy of the stream, so it fell back to removing the ads every time.

## 0.4.5 (2026-12-02)

- When an ad break reaches the live edge, the stream switches to a copy of the same channel, at the same quality, that has no ad there, and moves on if that copy starts showing ads too. When no copy is clean, the ad segments are still removed or the region switched, as before.
- A midroll no longer freezes the stream into a restart.

## 0.4.4 (2026-11-24)

- A stream no longer gets stuck on an ad that replays every time you reset it. When the stream started during an ad break, the player now keeps getting the stream until the real video has caught up, so it never stalls long enough to restart. Reported by Lemithehater.
- Ad-Free Playback writes what it is doing to its log (a stream starting, what it serves during an ad break, a region switch, a connection that failed and came back), so a report with logs shows what happened.

## 0.4.3 (2026-11-16)

- An ad break no longer makes the stream glitch or stop. Now only the newest unbroken stretch of the stream is served, numbered as Twitch numbered it: during a break the player plays what it already has, then picks up right after the ads. Reported by Lemithehater (SN-276).
- 1440p and higher keep playing when an ad is cut out next to the segment those qualities start from.
