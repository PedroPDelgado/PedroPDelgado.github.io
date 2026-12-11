---
layout: project
title: iptv client for LG webOS
description: An IPTV app for my LG TV that repackages live streams in the browser so the TV's hardware decoder can start a channel in about 1.2 seconds.
date: 2026-10-30
permalink: /projects/webos-iptv/
---

Zap is an IPTV app for my LG G5 OLED TV, which runs webOS. I built it because the IPTV apps I tried on the TV crashed often, took a long time to buffer and were awkward to use. I use it every day.

It is a web app in plain TypeScript, with no framework and no runtime libraries. I wrote it in October 2026 with Claude Code as the programmer. I set the requirements, reported what I saw on the TV and decided what stayed in the product. Every change was tested on the TV itself, and every number on this page was measured there.

## What it does

It plays live channels from an IPTV provider's playlist, either an M3U file or the Xtream API that most providers offer. A channel change takes about 1.2 seconds to the first picture. You can pause, rewind and watch past programmes on channels where the provider keeps an archive. The channel list shows what is on now and labels each stream with its resolution, frame rate and video bitrate. Those labels are measured from the stream itself, because the provider's own "HD" and "4K" tags were wrong for many channels: one "4K" channel was 2048×1080, and one "HD" channel was 576i.

The whole app works with the arrows, OK, BACK and the channel buttons, because those are the only keys my remote passes to an app.

## How it plays a stream

A web app on webOS has two ways to play video. The native `<video src>` hands the URL to the TV's media server. Media Source Extensions (MSE) let the app feed the decoder itself, but only with fragmented MP4, and live IPTV arrives as an MPEG transport stream. Both paths end in the same hardware decoder and video plane, so the TV's upscaling and picture processing apply either way.

Zap uses both. By default a Web Worker fetches the transport stream, demultiplexes it and rewrites it as fragmented MP4 without re-encoding anything. The remuxer was written for this app (about 1,400 lines) and handles H.264, HEVC, AAC and AC-3. One MediaSource lives for the whole session, and each channel change appends a new timeline to it instead of rebuilding the decoder pipeline. Streams that MSE cannot take go to the native player, and the app remembers this per channel so the next start goes there directly. On my provider that means channels with MPEG-1 Layer II audio, which the TV's MSE rejects.

The playlist, search and programme guide also run in a worker, so the interface never waits for them. The channel list is cached in IndexedDB, and the last channel starts playing before the list is even drawn. Programme information comes from the Xtream short EPG, fetched only for the rows on screen once scrolling stops, and kept until the programme ends.

## Problems, in the order they mattered

### Broadcast channels would not start through MSE

Many 1080i and SD channels fell back to the native player and took about 1.9 s to start. These channels pass the broadcaster's H.264 through unchanged. It uses open GOPs, so the stream has recovery points but no IDR frames, and webOS MSE throws away H.264 that does not begin with an IDR. Desktop Chrome plays the same data without complaint.

The remuxer now rewrites the first recovery-point I-frame as an IDR. Only the slice header changes, and the CABAC-coded slice data is kept byte for byte. Later slices have their `frame_num` shifted by the same offset, which keeps their reference list commands valid, and the leading pictures that point back into the previous GOP are dropped. Interlaced field pictures also had to be paired into one sample per frame. These channels now start in about 1.0 s, faster than any others.

### Playback froze ten seconds after every channel change

After that repair, the same channels froze about 10 s in. webOS MSE treats only IDRs as keyframes. The app trims played video every few seconds, and the first trim cut before the single IDR the remuxer had written. webOS then dropped that frame, everything after it and every later append. The remuxer now inserts an IDR at the next recovery point every 30 s, and trimming only ever cuts back to an IDR the decoder has reported.

### Stalls every 14 seconds on some feeds

Some feeds have glitches where the provider joins segments. Roughly every 14 s, one B-frame carries its neighbour's timestamp and about 130 ms of audio is missing. Either one leaves a hole in the buffered range, and MSE stops at a hole and waits for good while data keeps arriving. The remuxer now removes duplicate timestamps and stretches the audio frame before a gap, and the player jumps over small holes if one still gets through.

### Codec changes made the next start hang

A 4K channel took 4.5 s or more to start. webOS accepts a switch between H.264 and HEVC on a running MediaSource through `changeType()`, but the next seek then hangs until a watchdog steps in. The same happens between AAC and AC-3. Any change of codec family now gets a fresh MediaSource, and that channel starts in 1.4 s. Profile and level changes within one codec still use `changeType()`.

### A channel whose audio was 53 minutes behind its picture

One channel would not start in either player. Its audio timestamps were 3202.5 s behind the video. Every channel from this provider is multiplexed the same way: video decode times run 0.70–0.74 s ahead of the programme clock, and audio sits behind that by the length of one audio packet. When audio and video disagree by more than 5 s, the remuxer re-anchors the audio with that model and refines it after 40 and 100 packets. The channel now starts in 1.1 s, and over eight test starts the audio landed 23–94 ms from the correct offset.

Another version of the same channel plays with its sound 5–10 s ahead of the picture. Nothing in that stream records the delay, so the app cannot correct it. I had a manual per-channel audio delay added and then took it out again, because it made the app look unprofessional. That channel stays out of sync.

### The playlist failed after the first HTTPS response

Stream requests answer with a redirect to an HTTPS server. The provider also sends an HSTS header, so once the TV had seen one HTTPS response from the host, the browser rewrote the plain `http://host:8080` address to `https://host:8080`, where nothing accepts TLS. The worker now retries on port 443 and requests streams from whichever address answered. The tokens in those redirects expire 5–8 s after they are issued, so a redirect is reused for 4 s at most.

### Programme lookups slowed down channel changes

I noticed that picking a channel far down the list was slow for a while. The programme guide and the streams come from the same host, and the browser opens at most six connections per host. One screen of the list sent 16 lookups, and the stream request queued behind them, adding 0.6–0.7 s before the first byte. Lookups now run two at a time at low priority, the stream request goes at high priority, and lookups pause between the key press and the first picture. Afterwards the difference was within the provider's normal variation.

### Animations stuttered over 25 and 50 fps channels

The TV switches its panel to 50 Hz for 25 and 50 fps channels, but Chromium's frame clock stays at 60 Hz. While anything moved on screen, each frame blocked the GPU thread waiting for a free buffer. A composite took 15.8 ms, against 0.48 ms over a 29.97 fps channel, and one frame in six was dropped. On a 50 Hz panel the transition curves are now CSS `linear()` staircases that change value only every 20 ms. The compositor skips the ticks with nothing new and sends exactly 50 frames a second, at 0.4 ms per composite and with no drops. The step follows each channel's measured frame rate.

The list needed work too. Provider logos are 400–1500 px images drawn at 80×46, so the worker now resizes each one once and keeps the thumbnail in IndexedDB. Rows only rewrite text that has changed, since writing the same string again still caused a repaint. Badges that used `opacity` took 40% of a row's raster time and now use translucent colours instead.

### Recordings whose clock jumped back 74 minutes

Archived recordings of two channels jump back about 74 minutes at around 06:00, between one picture and the next. After a backward jump the remuxer never produced another fragment: bytes kept arriving and playback stopped 3 s in. Any step of more than 3 s between timestamps is now cut out, with one correction applied to both tracks.

## Rewind without touching the buffer

webOS MSE does not tolerate edits to data it already holds. Appending over buffered video stalled the decoder until the pipeline was rebuilt, and `remove()` took out more than it was asked to. So rewind never edits the buffer. The worker keeps the last 64 MB of the stream as it arrived, which is about two minutes at 4 Mb/s. A seek is a channel change in miniature: a new timeline, remuxed from the keyframe before the target, that catches up through the saved copy and then follows the network.

Further back, the app uses the provider's archive where a channel has one. Its byte ranges are advertised but ignored, so the app can only start on whole minutes, and delivery is paced by the duration requested, about 6.6 s per minute asked for. The app therefore asks for exactly the minutes that exist. The archive also runs on its own clock, 2.5 hours apart from the live stream on one channel, so live and archive get separate timelines.

## Measurements

All on the TV (LG OLED55G54LW, four Cortex-A78 cores), medians unless stated.

| What | Zap | Compared with |
|---|---|---|
| Channel change, key press to `playing`, 20 channels (p90 1.23 s) | 1.16 s | native player: 1.30 s on IDR channels, about 1.9 s on broadcast channels |
| Picture on screen after `playing`, filmed through the TV's screen capture | 120–&#8288;280 ms | |
| Start after a codec change, 4K channel | 1.4 s | 4.5 s or more before the fix |
| Rewind 10–30 s within the saved copy | 0.95–&#8288;1.3 s | |
| Jump 5 minutes back into the archive | 1.3–&#8288;2.3 s | |
| Past programme from the list | 1.0–&#8288;1.7 s | native player: 2.8 s |
| CPU on the heaviest channel (1080p50, 7.9 Mb/s), share of all four cores | 4.4% | native player: 2.8% (app 0.8% plus the TV's media process 2.0%) |
| Channel list at launch, from the cache | 0.4–&#8288;0.6 s | 1.2–1.5 s from the API, about 5 s from the 14 MB M3U |
| Frames dropped while scrolling with a held key over 50 fps video | 2.3–&#8288;4.0% | 12.1% before the rendering work |

About half of a channel change is the provider. The first byte arrives at 0.61 s, and about 0.33 s of that is the server starting the stream. The rest is webOS: about 1.05 s from the first appended fragment to a moving clock. I tried a warm MediaSource, preconnected sockets, seeking at the key press and feeding less data, and none of them shortened it.

The remux costs about 1.6 percentage points of the TV's CPU at 7.9 Mb/s, or about 7% of one core. No channel on my provider measured above 8 Mb/s, so I have no figure for higher bitrates.

## Things I expected to be problems that were not

AC-3 and E-AC-3 audio play through the TV's MSE without trouble, as do H.264, HEVC, AV1 and VP9. The audio format it rejects is MPEG-1 Layer II.

I expected to lose some of LG's picture processing outside the native player. The TV's video output reports the same scan type, frame rate, colour space, HDR mode and scaling under both paths, and two blind A/B tests on a 1080i football match showed no difference in deinterlacing.

CORS did not come up. The app runs from a `file://` origin and the TV does not enforce CORS on its requests, so the worker reads streams directly.

## What I'd do next

The channels with MPEG-1 Layer II audio still play natively, so they have no rewind and the app cannot measure their frame rate or bitrate. Converting that audio in the worker would bring them onto the MSE path.

50 fps channels looked less smooth to me than 25 fps versions of the same channel. The app delivers both at an exact frame cadence with no dropped frames, so the next step is an A/B against the native player to see whether the cause is the TV's 50 Hz handling.

Jumping a whole page in the channel list still drops about a third of the frames, because a new page takes two or three frames to raster.
