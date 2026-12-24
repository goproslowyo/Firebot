# Firebot 5.67.0 + Gift 'Em All fix (unofficial)

This branch is the official v5.67.0 plus one fix. It is not affiliated with CrowbarTools.

## The bug

Twitch sends a "Gift 'Em All" as one `channel.chat.notification` with `notice_type`
`gifted_drops_summary` (added to EventSub on 2026-10-01). Twurple 8.2.0 throws on notice types it
doesn't know, EventSubBase only logs the error, so Firebot never sees the gift and fires no
event. Firebot's log shows:

    [ERROR] [Twurple] Caught an unhandled error in EventSub event handler for subscription channel.chat.notification...
    Message: Unknown chat notification type: gifted_drops_summary

## The fix

- `vendor/twurple-eventsub-base-8.2.0-gifted-drops.tgz`: `@twurple/eventsub-base` 8.2.0 plus
  goproslowyo/twurple@`fix/gifted-drops-summary` (adds `gifted_drops_summary` /
  `shared_chat_gifted_drops_summary`, and hands unknown notice types on as `type: "unknown"`
  instead of throwing). Wired in with an npm override in `package.json`.
- `gift-sub.ts`: `triggerGiftedDropsSummary` fires **Community Subs Gifted** with
  `subCount = recipient_count`, `subPlan = "1000"` (Twitch sends no tier), no `giftReceivers`
  (Twitch sends no names).
- `eventsub-client.ts`: handles `gifted_drops_summary`, and logs unknown notice types at warn level.

## The macOS build

Firebot's Twitch client ID ships encrypted (`secrets.gpg`), so a source build can't log in to
Twitch. The release DMG is the official `firebot-v5.67.0-macos-arm64.dmg` with only these files in
`app.asar` replaced by this branch's `npx tsc` output and the vendored package:

- `build/backend/streaming-platforms/twitch/events/gift-sub.js(.map)`
- `build/backend/streaming-platforms/twitch/api/eventsub/eventsub-client.js(.map)`
- `node_modules/@twurple/eventsub-base/`

The asar is repacked with `--unpack "**/@tursodatabase/**/*.node"`, `ElectronAsarIntegrity` in
`Info.plist` is set to the new header's SHA-256, and the app is re-signed ad hoc:

    codesign --force --deep --sign - Firebot.app
    codesign --force --sign - --identifier Electron --preserve-metadata=entitlements,flags,runtime Firebot.app

The second line gives the app the official build's signing identifier, `Electron`. macOS ties the
Local Network permission to it: v5.67.0-giftfix.1 was signed as `com.electron.firebot`, so macOS
blocked it from reaching OBS on another computer, while System Settings still showed Firebot as
allowed. Fixed in v5.67.0-giftfix.2.
