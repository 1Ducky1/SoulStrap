# Releasing SoulStrap

Updates come from GitHub releases at https://github.com/1Ducky1/SoulStrap/releases.
Every copy of SoulStrap checks the **latest** release when it opens (launcher or a Roblox launch).
If the release is newer than the installed version, it asks "Update and restart", downloads the
`.exe` attached to the release, swaps it in and restarts, continuing the launch.

## First public release (v100.002.00)

1. Open https://github.com/1Ducky1/SoulStrap/releases/new
2. **Choose a tag:** type `v100.2.0` and pick "Create new tag on publish".
3. **Release title:** `SoulStrap v100.002.00`
4. **Description:** what's new, one line per change starting with `-`. The first lines appear in the update prompt.
5. **Attach** `dist\SoulStrap.exe` (drag it onto the "Attach binaries" box). Keep the name `SoulStrap.exe`.
6. Leave "Set as a pre-release" **off** (pre-releases are ignored), then press **Publish release**.

Share this link with people: https://github.com/1Ducky1/SoulStrap/releases/latest
They download `SoulStrap.exe`, open it, and the setup screen installs it.

## Every update after that

1. Make your changes.
2. Raise the version in `SoulStrap.csproj`: `<Version>100.3.0</Version>` shows as **v100.003.00**.
   The tag must match: `v100.3.0`. Versions must always go up, or nobody gets the update.
3. Add an entry at the top of `BuiltInChangelog` in `Core/NewsFeed.cs` (shown on the Changelog page).
4. Run `.\build.ps1`, which writes `dist\SoulStrap.exe`.
5. Test it yourself: run `dist\SoulStrap.exe --no-install -settings`.
6. Publish a new release exactly like above with the new tag and the new exe.

Within seconds, anyone who opens SoulStrap gets the prompt. People who press **Later** are asked again next time.

## Rules that keep updates working

- Attach exactly **one** `.exe` per release, and make it the real build (the updater refuses files under 1 MB).
- Never delete or re-use a tag that people already downloaded; publish a higher version instead.
- To pull a broken release: publish a fixed, higher version. Deleting the bad release alone doesn't roll anyone back.
- The repo must stay **public**, or the update check can't see releases.
- GitHub allows 60 update checks an hour per network without a login, far more than one person opens SoulStrap.

## SmartScreen

Windows shows "Windows protected your PC" for unsigned apps from new publishers. Tell users to press
**More info → Run anyway**. It fades as more people download the exe; a code-signing certificate removes it.
