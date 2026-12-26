# Rivals capture workflow

An independent, non-affiliated guide to recording and reviewing your own gameplay. No game bot, mod, launcher bypass, live advantage, or account automation is included.

## Start here

1. Launch the game yourself using Steam's normal Play button or its own shortcut. Sign-in, matchmaking, play, replay navigation, highlight export and normal Quit remain player actions.
2. Set up a local OBS recording profile using the official Auto-Configuration Wizard. Choose an appropriate capture source, save to a drive with measured spare capacity, and record a short test. Do not use a monitor splitter. The publisher's prohibited list names monitor splitters, and people often use them for capture cards. Keep game audio and microphone separate where possible. Choose MKV and use OBS's built-in remux if an editor needs MP4; retain the original.
3. Use OBS's own Start Recording and Stop Recording controls or its own configured hotkeys. For an optional user-initiated recording session, OBS documents startup recording and its authenticated WebSocket controls. Stopping a recording should never close the game. Test with non-game footage first. This guide does not provide a match detector or claim any third-party capture method is approved by the game publisher.
4. After recording closes, check the file has stopped growing and is playable. Use FFprobe locally: `ffprobe -v error -show_format -show_streams -of json "recording.mkv"`. Record duration, dimensions, frame rate, track layout and size; compute a SHA-256 to identify copies. Never upload the original automatically.
5. Log a match label, date, manually observed replay reference, viewpoint and in/out timestamps. Keep one source file linked to any number of requested clips. Example (synthetic): `sample-001 | recording.mkv | 00:01:20–00:01:48 | player POV | review`. Preserve full context, mark missing footage honestly and edit offline on another machine when possible.
6. Keep source, work, and approved output separate. Verify actual cut boundaries, audio and final byte size; review personal information, voices, music and rights before sharing. Do not replace or delete a master until a verified backup or explicit disposal decision exists.

## Scope and terms

The publisher's [Terms of Use](https://protocol.unisdk.easebar.com/release/latest_v487.html) (last updated December 15, 2024) limit the license to personal use (3.1), forbid hosting or streaming the game and copying it unless the Terms permit it (3.2), forbid automation software, macros and simulated input, commercial use and deliberately quitting matches (4.5), and allow account restriction or termination (8.1). Section 2.1 forbids collecting other players' personal data, including account names. [Steam's Subscriber Agreement](https://store.steampowered.com/subscriber_agreement/), section 4, forbids scripts, bots and macros that interact with content on Steam.

**Can I start or stop games automatically?** This guide does not offer a way to do it. Scripts that press the game's buttons or quit matches fall under the rules above. Automate the recorder, not the game.

The Terms do not clearly say that recording or posting clips is allowed. Section 3.2 restricts streaming and copying, so check the publisher's current creator rules before you post or earn money from footage. The prohibited list also names AutoHotkey, Process Monitor, System Informer and virtual machines; close them before you play.

The publisher's [prohibited software list](https://www.marvelrivals.com/guide/20250226/41348_1214569.html) and [enforcement notice](https://www.marvelrivals.com/m/announcements/20260525/40955_1301465.html) reinforce these restrictions. Checked December 25, 2026. Neither replay nor custom-match camera automation is included. Do not modify game configuration, inspect game memory, logs or network state for automatic triggers, simulate game input, or force-close a match. Local recording, OBS control and offline analysis are distinct from controlling the game; they are not a guarantee of account safety or publisher approval. Ask official support before game-specific automation or commercial publication.

## Official tool references

- [OBS Quick Start](https://obsproject.com/kb/Quick-Start-Guide), [Recording Output](https://obsproject.com/kb/standard-recording-output-guide), [Launch Parameters](https://obsproject.com/kb/launch-parameters), [Remote Control](https://obsproject.com/kb/remote-control-guide).
- [OBS WebSocket protocol](https://github.com/obsproject/obs-websocket/blob/master/docs/generated/protocol.md), [FFprobe documentation](https://ffmpeg.org/ffprobe.html).
- No copied client/game code, game assets, footage, accounts, private infrastructure, keys or personal records. This repository contains documentation only.
