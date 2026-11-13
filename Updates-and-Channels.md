Tubify checks for new releases by itself. When one is ready, an update icon with a dot appears in the top right. Click it to see what's new, then choose **Update & Restart**. Nothing downloads until you do.

You can turn off automatic checks in **Settings → Updates**.

## Stable or Experimental

**Settings → Updates → Update Channel** chooses which versions Tubify offers:

- **Stable** offers only finished releases. Most people should use this.
- **Experimental** offers new features as soon as they're merged, which may have rough edges. They're published as [prereleases](https://github.com/Sayarinu/Tubify/releases). It always offers the newest version from either channel. You can switch back to Stable at any time.

Experimental versions have names like **Tubify Experimental 0.7.1b2**. That one is the second test build of what will become **Tubify 0.7.1**. When 0.7.1 is released, experimental users are updated to it automatically.

## Switching channels

After you change the channel, Tubify offers **Switch & Restart**. If you put it off, it asks again after the next restart.

- **Stable to Experimental** installs the newest experimental build.
- **Experimental to Stable** installs the newest stable release. If your current version is already newer than any experimental build, Tubify keeps it.
- On **Linux**, switching back to Stable doesn't ask for your password, as long as that release isn't older than the newest stable release when your build was made. Older versions ask for your password.
- On **macOS**, the updater can't install an older version, so switching back to Stable opens the download page instead.

When you click update or switch, Tubify looks up the newest version again first. An offer that has been waiting a while never installs an out-of-date build.

## What happens during an update

- **Windows:** the installer runs and shows any errors itself.
- **macOS:** the built-in updater shows progress and can recover from a failed update.
- **Linux:** Tubify installs the update after checking its signature. If the install fails or you cancel the password prompt, Tubify tells you when it next starts.

On every system, your settings, sign-in, queue and downloads are kept, and playback resumes paused.

If you run Tubify from source, or installed it some other way, Tubify links to the release page instead of updating itself.
