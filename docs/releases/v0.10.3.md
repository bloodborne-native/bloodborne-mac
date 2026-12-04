# Bloodborne for Apple Silicon 0.10.3

A fix for the launcher's save editor: characters you deleted in the game no longer show there.

What's new:

- **Deleted characters are gone from the save editor.** Deleting a character in the game's
  character selection only marks its slot as unused; the character's file stays. The launcher
  listed every file with a character in it, so deleted ones still showed under Saves. It now checks
  which characters the game still lists, as the game does. Thanks to porcow for the report, and to
  Supermedo, whose Windows port fixed the same problem first.

The game itself is unchanged from 0.10.2.

## Known issues

See [Known issues](https://github.com/bloodborne-native/bloodborne-mac/blob/main/docs/guide/troubleshooting.md#known-issues)
in the troubleshooting guide.

## Install or update

Download the Apple Silicon DMG and replace Bloodborne.app. Saves and settings remain in
`~/Library/Application Support/bloodborne_mac`; the launcher backs up your saves before every
start. No game files are included: supply your own Bloodborne dump with update 1.09. To go back,
install 0.10.2 again from the releases page.

RecompLauncher installs the `macos-arm64.zip` of this release by itself.

## Community

Join the [bloodborne-native Discord](https://discord.gg/QS6vHz45xA): help, release news and development.
