# Scheduled Chats — a Telegram iOS concept

[Русская версия](README.ru.md)

**Schedule a first message. Find the conversation where you expect it.**

When you schedule the first message to someone you have never chatted with, the conversation is missing from the chat list. To edit or reschedule it, you have to search for that person again.

This concept makes a scheduled-only conversation visible in the existing chat list, with a blue **Scheduled:** preview, a clock and the planned delivery time. Tapping the row opens the native Scheduled Messages screen. Once the message is sent, the conversation becomes a regular chat.

<p align="center">
  <a href="media/Scheduled_Chats.mp4"><img src="media/scheduled-row.jpg" alt="Scheduled Chats — preview on iPhone 17 Pro" width="520"></a>
</p>

<p align="center"><b><a href="media/Scheduled_Chats.mp4">Watch the short demo</a></b> · <a href="media/Scheduled_Chats_full.mp4">Watch the full flow, including Send Now</a></p>

## Behavior

- Only conversations with no regular history or active draft use the scheduled-only preview.
- The next scheduled delivery supplies the preview and date. The chat is ordered by its local activity timestamp, not its future delivery time; existing pinned chats retain their priority.
- The row opens the native Scheduled Messages screen, where the normal edit, reschedule, delete and Send Now controls remain available.
- When ordinary history or a draft exists, the normal chat preview takes precedence.
- The intended behavior is to remove a scheduled-only row when its last pending message is removed and no history or draft remains.

## What's inside

```
TelegramIntegration/
  ios/
    UPSTREAM_COMMIT              pinned Telegram-iOS source revision
    install.py                  apply or check patches
    INTEGRATION.md              implementation and build notes
    patches/
      01-scheduled-chats.patch  feature: Postbox, engine and native chat list
      02-offline-demo.patch     optional isolated simulator fixture
media/
  Scheduled_Chats.mp4           16-second submission film
  Scheduled_Chats_full.mp4      complete interaction, including Send Now
  scheduled-row.jpg             preview
  composer.jpg                  native multiline input
```

## Integrate into Telegram iOS

The feature is a Swift patch for [Telegram-iOS 13.5](https://github.com/TelegramMessenger/Telegram-iOS/tree/4334a025cfdfcbf10ed5d98d5f07914797e7c19f), pinned to commit `4334a025cfdfcbf10ed5d98d5f07914797e7c19f`. It modifies both the legacy list and ChatListV2. It is not a standalone iOS app.

```sh
git clone https://github.com/TelegramMessenger/Telegram-iOS.git ../Telegram-iOS
git -C ../Telegram-iOS checkout 4334a025cfdfcbf10ed5d98d5f07914797e7c19f
git -C ../Telegram-iOS submodule update --init --recursive
python3 TelegramIntegration/ios/install.py ../Telegram-iOS
```

Run the installer from this repository's directory, with the upstream checkout next to it (adjust the path as needed). For the offline fixture, add `--demo`. Use `--check` to validate against the pinned source without changing the checkout.

See [integration notes](TelegramIntegration/ios/INTEGRATION.md) for build configuration, simulator launch arguments and the separation between feature code and demonstration data.

## Verification & scope

The original modified Telegram 13.5 client was compiled and launched on an Apple Silicon Mac with Xcode 27.2 and an iPhone 17 Pro simulator (iOS 27.2). The native list, scheduling menu, calendar, scheduled queue, direct navigation and local Send Now transition were exercised.

The published patches apply cleanly to the pinned upstream tree; Swift syntax checks cover the modified files. The distributed simulator fixture has been cleaned of bundled sample portraits and recording-only dust hooks. This cleaned package has not been independently rebuilt from a fresh clone.

The demo uses fictional contacts, an isolated Postbox and simulated server acknowledgments. No real account, production message delivery, multi-device synchronization, migration of existing accounts, or Android implementation has been verified. This is a working native concept, not a released Telegram feature or a production-ready fork.

The films use the native UI recorded from the simulator. The device framing, touch indicators, keyboard key previews and directional particle reveal are post-production effects. The particle effect is not included as a live feature in the integration patch.

## Author & license

Design and concept implementation by [Anna Demeshko](https://github.com/annademeshko).

An independent, unofficial concept based on [Telegram-iOS](https://github.com/TelegramMessenger/Telegram-iOS). Telegram is not affiliated with or endorsing this project. The code patches are distributed under GNU GPL v2 or later, consistent with the [upstream iOS license](https://telegram.org/apps). See [LICENSE](LICENSE). Upstream copyright and third-party notices remain applicable. The video demonstrates Telegram UI with fictional data; third-party visual assets are not relicensed by this repository.

