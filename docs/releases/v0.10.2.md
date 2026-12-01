# Bloodborne for Apple Silicon 0.10.2

A faster Metal renderer, online play that speaks The Hunter's Dream's current protocol, a Low
memory mode that keeps its textures in check, a fix for scenery that could be drawn stretched, and
support for RecompLauncher.

What's new:

- **Faster with the Metal renderer.** Many of the game's shaders worked out where each colour goes
  on every draw. Now that is settled once per pipeline. In Iosefka's Clinic on an M3 Pro: 46.7
  instead of 40.1 FPS, and the slowest frames gained the most. The first start after updating
  prepares the game's shaders again, so it takes a little longer once.
- **Online: ready for The Hunter's Dream's co-op, invasions and PvP.** The server now pairs players
  only with clients that set up a real connection between them, and the game used to only pretend
  to. It now does it the way the server expects (as bbhost 0.2.35 does). Other players also see
  your character's name instead of a blank one, and while nothing happens the game asks the server
  every 25 seconds instead of four times a second. Co-op, invasions and PvP haven't been played
  with a second player on this version yet: please tell us how it goes. Thanks to SEKY443.
- **The launcher tells you when your sign-in has expired.** If The Hunter's Dream no longer accepts
  your saved sign-in, the game stays offline instead of trying all session, and the Online page
  says so, with a Sign in button.
- **Low memory mode limits textures too.** The texture cache used to keep the textures of every
  area you had visited. It now stays under a fixed budget: in a 30-minute walk the GPU memory
  stayed at 3.5–3.6 GB, where it used to grow to 4.8 GB, with full-detail textures and the same
  frame rate.
- **No more stretched scenery from a GPU bookkeeping bug.** The list of memory ranges the GPU
  keeps track of could corrupt itself with the libraries macOS provides. In another Mac port of
  the game this showed as stretched shapes on clothing after respawning. The list is now written
  without that library (a fix by Adam Durham).
- **Get it on RecompLauncher.** [RecompLauncher](https://recomplauncher.com) can now install and
  update Bloodborne for you: it checks your game folder and opens the launcher with it. Under
  RecompLauncher, the launcher keeps its saves and settings in RecompLauncher's folder for the
  game, and leaves updates to RecompLauncher.

## Known issues

See [Known issues](https://github.com/bloodborne-native/bloodborne-mac/blob/main/docs/guide/troubleshooting.md#known-issues)
in the troubleshooting guide.

## Install or update

Download the Apple Silicon DMG and replace Bloodborne.app. Saves and settings remain in
`~/Library/Application Support/bloodborne_mac`; the launcher backs up your saves before every
start. No game files are included: supply your own Bloodborne dump with update 1.09. To go back,
install 0.10.1 again from the releases page.

RecompLauncher installs the `macos-arm64.zip` of this release by itself.

## Community

Join the [bloodborne-native Discord](https://discord.gg/QS6vHz45xA): help, release news and development.
