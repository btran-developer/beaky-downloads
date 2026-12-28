<p align="center"><img src="images/icon.png" width="112" alt=""></p>
<h1 align="center">Beaky</h1>
<p align="center">A friendly penguin for your Mac that remembers what you copy,<br>tidies it, and guards anything sensitive.</p>
<p align="center"><a href="../../releases/latest/download/Beaky.dmg"><img src="images/download.png" height="48" alt="Download Beaky for Mac"></a></p>
<p align="center">Free. macOS 14 or later, Apple silicon and Intel. <a href="#install-it">How to install it</a></p>

<p align="center"><img src="images/secret.png" width="400" alt="Beaky's window: a search box and a list of recent copies. A copied access key is hidden, and is gone in 48 seconds"></p>

Copy as you always do. When you want something from earlier, press **Control Command V**, pick it, and press **Return**. Beaky pastes it where you were typing.

When Beaky recognizes a password or key, as in the picture, it hides it in the list, never saves it to disk, and forgets it after a minute. If it misses one, right-click the copy and choose **This is a secret**.

For something you paste often, such as your home address, press **Command R** and give the copy a name. Beaky then keeps it, and it comes first when you type that name.

## What it does

<table>
<tr>
<td width="50%" valign="top"><h3>Hides private details from AI</h3>Beaky swaps names, emails and order numbers for stand-ins before you paste into a chatbot, and puts the real ones back when you copy the answer.<br><br><img src="images/standins.png" width="380" alt="A message with its private details swapped for yellow stand-ins"></td>
<td width="50%" valign="top"><h3>Warns you about traps</h3>Beaky speaks up when a copied command could harm your Mac, or when a bank account number changes right after you copy it.<br><br><img src="images/careful.png" width="380" alt="A warning about a copied command that downloads and runs a program"></td>
</tr>
<tr>
<td width="50%" valign="top"><h3>Cleans up what you paste</h3>Tracking codes, odd fonts and broken lines come off.<br><br><img src="images/clean.png" width="380" alt="A link before and after its tracking codes are removed"></td>
<td width="50%" valign="top"><h3>Finds it from a description</h3>Type what you remember, such as where a copy came from or when. Beaky reads the words in pictures too.<br><br><img src="images/ask.png" width="380" alt="A search for the address from Notes, with the matching address found"></td>
</tr>
<tr>
<td width="50%" valign="top"><h3>Pastes several things in order</h3>Copy everything in one trip, then paste each one into its own field. Handy for forms.<br><br><img src="images/gather.png" width="380" alt="Three copies in order: the first is pasted and the second is next"></td>
<td width="50%" valign="top"><h3>Spots the difference</h3>See what changed between your last two copies.<br><br><img src="images/compare.png" width="380" alt="Two versions of a payment term with the changed numbers highlighted"></td>
</tr>
</table>

Beaky can also share the copies you choose with a coding agent such as Claude Code. The manual inside the app covers everything.

## Install it

1. Open the download and drag Beaky onto the **Applications** folder.
2. Open Beaky from Applications. macOS says it could not check it. Click **Done**.
3. Open **System Settings**, then **Privacy & Security**. Scroll down, click **Open Anyway**, and enter your password.
4. Beaky opens and walks you through the rest. It asks to be allowed to paste for you, which you can skip.

You do this once. After that, Beaky keeps itself up to date.

> **Why does macOS warn me?** Apple only checks apps from makers who pay a yearly fee, and Beaky is a free passion project. Only go on if you downloaded it from this page.

<details>
<summary>Check that nobody changed your download</summary>

Run `shasum -a 256 ~/Downloads/Beaky.dmg` in Terminal, and compare the result with `Beaky.dmg.sha256` in the [latest release](../../releases/latest).

</details>

## Privacy

- **Your copies stay on your Mac.** There is no account, no cloud and no tracking. Your history is in an encrypted file.
- **Secrets are not saved.** Passwords and keys that Beaky recognizes never go into that file. Copies that a password manager marks as private are not kept at all, and you can name apps whose copies Beaky should never keep.
- **Beaky has no internet access.** macOS blocks it. A separate helper asks GitHub once a week whether there is a new version. GitHub then sees your internet address, as with any website. You can switch this off in Settings.
- **You choose what leaves.** That is a copy you paste somewhere, or copies you put on the agent tray for a coding agent to read.

**What Beaky can't do:** the Mac's own clipboard is open to other apps. Beaky marks a password it recognizes as private there, keeps it off your other devices, and clears it within a minute. Until then, an app that ignores the mark can still read it. To close most of that gap, switch on **Only Beaky can paste secrets** in Settings. Beaky then takes a password off the clipboard right after you copy it, and you paste it with Control Command V.

## Remove it

Quit Beaky from its menu bar icon and move it to the Trash. Your history is in `~/Library/Containers/app.beaky.Beaky`, so delete that folder too.

<sub>Beaky updates itself with <a href="https://sparkle-project.org">Sparkle</a>.</sub>
