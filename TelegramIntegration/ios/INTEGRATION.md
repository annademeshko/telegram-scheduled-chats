# iOS integration

## Upstream

Telegram-iOS 13.5, commit `4334a025cfdfcbf10ed5d98d5f07914797e7c19f` (30 November 2026).
The base project specifies Xcode 27.1 and Bazel 9.2.0 in `versions.json`. The original simulator recording was built locally with Xcode 27.2 (27B52), Bazel 9.2.0 and the Apple Metal Toolchain.

## Patches

| Layer | Change |
| --- | --- |
| Postbox | A scheduled-only synthetic list index and separate scheduled preview. Ordinary history namespaces remain unchanged. |
| TelegramCore | Pass the optional preview through EngineChatList. Restrict scheduled-only previews to CloudUser peers. |
| ChatListUI | Forward the optional preview, format the Scheduled label, date and clock using existing native controls. |
| ChatListV2 | Select a scheduled-only row by opening the native scheduled-message subject. |
| Optional simulator fixture | Seed fictional peers and scheduled messages into an isolated Postbox; exercise scheduling, navigation and simulated Send Now without using the user's account. |

The feature patch is independent of demo logic. No live DustEffect shader modifications, third-party avatar images, credentials, provisioning profiles, build cache or binary app packages are included. The particle reveal and key-press indicators in the film are editorial.

## Apply

From this repository:

```sh
python3 TelegramIntegration/ios/install.py /path/to/Telegram-iOS --check
python3 TelegramIntegration/ios/install.py /path/to/Telegram-iOS
```

For a simulator-only demo, install the additional patch too:

```sh
python3 TelegramIntegration/ios/install.py /path/to/Telegram-iOS --demo
```

The installer intentionally refuses a different HEAD. For checking a newer upstream revision, port the changes in a separate branch and run the upstream tests. The installer does not reset or commit any working-tree changes.

## Build and launch

Follow the pinned project's [compilation guide](https://github.com/TelegramMessenger/Telegram-iOS/blob/4334a025cfdfcbf10ed5d98d5f07914797e7c19f/README.md). Install Xcode, the Metal Toolchain, and the dependencies required by the upstream project.

Use your own API configuration and signing setup, never a shared real account or checked-in credentials. For the optional offline demo the bundle identifier must be exactly `org.scheduledchats.preview`. The fixture is gated to this bundle and to simulator launch arguments.

For example, after preparing your own local configuration following the upstream guide, generate an Xcode project:

```sh
cd /path/to/Telegram-iOS
python3 build-system/Make/Make.py --cacheDir="$HOME/telegram-bazel-cache" \
    generateProject --configurationPath=/absolute/path/to/local-configuration.json \
    --xcodeManagedCodesigning --disableProvisioningProfiles
```

Select an iOS simulator in Xcode. For the optional demo, add the launch arguments `--scheduled-chats-demo` and optionally `--scheduled-chats-film` in the Run scheme. Alternatively, once the dedicated bundle has been built and installed on a booted simulator:

```sh
xcrun simctl launch booted org.scheduledchats.preview --scheduled-chats-demo
# Automated demo scenario:
xcrun simctl launch booted org.scheduledchats.preview --scheduled-chats-demo --scheduled-chats-film
```

For a seeded list that automatically opens the scheduled queue, pass `--scheduled-chats-demo --scheduled-chats-open-queue` instead.

These are setup instructions based on the upstream build system and the actual simulator workflow, not a claim that the cleaned package was rebuilt on a new machine. The previously compiled recording fixture used a generated local configuration and a direct Bazel simulator target. Its credentials and signing data are intentionally not included.

## Verification and remaining work

Verified in the original native simulator: scheduled preview and time, placement below pinned chats, direct scheduled queue navigation, native context menus, and the local transition to regular history after Send Now.

Verified for the distributed patch set: clean application in a temporary Git index at the exact base commit; Swift frontend parse for changed Swift files. The portrait-free fixture and removal of recording-only hooks are publication cleanup; the exact published package has not been freshly compiled.

Before production use: verify real server enqueue/acknowledgment, editing/rescheduling and cancellation of the last pending message, list updates after process restart and on other devices, existing-account migration, draft precedence, folders and archive behavior, localization, and performance with large queues. No live integration or Android build is claimed.

