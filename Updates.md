# Updates

Brim **updates itself** from the [releases on GitHub](https://github.com/ghiboz/BrimApp/releases), without interrupting you.

## How it works

1. 15 seconds after it starts, and then **every 3 hours** (Brim usually stays open for days), Brim checks whether there's a newer version.
2. If there is, it **downloads it in the background** next to `Brim.exe` and checks that it's intact (SHA-256 published by GitHub).
3. A notification says **"Brim 0.x is ready"**. From here:
   - **do nothing**: the new version is installed **when you quit Brim** (or shut down the PC), and starts next time;
   - or **click the notification** (or the menu item below) to **restart now** with the new version. If a recording is in progress, Brim asks first.

Brim **never restarts by itself**: you may be in a call or recording.

After an update, a notification says **"Brim has been updated"** with the new version.

## The menu

Right-click Brim's icon in the notification area:

| Item | |
|---|---|
| **Restart to update to 0.x…** | when the new version is ready |
| **Download the update (0.x)** | when automatic updates are off |
| **Check for updates** | checks now and tells you the result |
| **Update automatically** | on by default; off = Brim only tells you that there's a new version |

When a new version is ready, a **blue dot** appears on the **Brim logo** at the top of the bar, and the bar's menu (click the logo) has **Restart to update to 0.x** at the top: you don't need to look for the icon next to the clock.

The same controls are in [Settings](Settings) → **Updates**: **Update automatically**, **Check now**, and **Restart to update** when a new version is ready.

The version you're running is at the top of the bar's menu (click the Brim logo) and in Settings → General.

## Good to know

- Brim replaces its own exe, so it needs to be in a folder **you can write to** (e.g. `Documents\Brim`). In `Program Files` it can't: it opens the releases page and you update by hand.
- Name and folder don't change: shortcuts and **Start with Windows** keep working.
- During the update you may briefly see `Brim.new.exe` or `Brim.old.exe` next to `Brim.exe`: they're removed by themselves.
- What's new in each version is written in the release on GitHub.
