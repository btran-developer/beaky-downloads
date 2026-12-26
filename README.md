# Beaky

A friendly penguin that remembers what you copy, tidies it, and guards anything sensitive. Free, for Mac.

**[Download Beaky](../../releases/latest/download/Beaky.dmg)** for macOS 14 or later, on Apple silicon and Intel.

## Install it

1. Open the download and drag Beaky onto the Applications folder.
2. Open Beaky from Applications. macOS says it could not check it. Click **Done**.
3. Open **System Settings**, then **Privacy & Security**. Scroll down and click **Open Anyway**, then enter your password.

You do this once. After that, Beaky keeps itself up to date.

macOS says this because Apple only checks apps from makers who pay a yearly fee, and Beaky is a free passion project. Only go on if you downloaded it from this page.
To check that nobody changed your download, compare its fingerprint with `Beaky.dmg.sha256` in the same release: `shasum -a 256 ~/Downloads/Beaky.dmg`.

## Privacy

- There is no account, no cloud and no tracking. What you copy stays on your Mac, in an encrypted file.
- Passwords and keys are never written to that file, and copies that a password manager marks as private are not kept at all.
- macOS blocks Beaky itself from the internet. A separate helper asks GitHub once a week whether there is a new version. GitHub then sees your internet address, as with any website. You can switch this off in Settings.
- Two things leave Beaky only when you choose it: a copy you paste somewhere, and copies you put on the agent tray for a coding agent to read.

## Remove it

Quit Beaky from its menu bar icon and move it to the Trash. Your history is in `~/Library/Containers/app.beaky.Beaky`, so delete that folder too.

Beaky updates itself with [Sparkle](https://sparkle-project.org).
