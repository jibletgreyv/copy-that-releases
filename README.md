# Copy That!

A lightweight Mac backup app built for post-production and ingest. It does two jobs well:

- **Mirrors** — keeps a backup drive an exact 1:1 copy of your project folders, automatically, on a schedule.
- **Offload** — copies camera and recorder media onto one or more archive drives and proves every file arrived intact before you wipe the card.

### ⬇️ [Download the latest version](https://github.com/jibletgreyv/copy-that-releases/releases/latest)

Open that link and click the **.dmg** file under **Assets**.

---

## Requirements

- Mac with Apple Silicon (M1 or newer)
- macOS 15 Sequoia or later

## Installing (one time)

1. Open the downloaded **.dmg** and drag **Copy That!** onto the **Applications** folder.
2. Open **Copy That!** from Applications. macOS will say it can't verify the developer — click **Done** (not Move to Trash).
3. Open **System Settings → Privacy & Security**, scroll down to the message about Copy That!, and click **Open Anyway**. Enter your password.
4. Copy That! opens and a ring icon appears in your menu bar.
5. In Copy That!, click the **gear icon** (Settings):
   - Turn on **Open Copy That! when I log in** — backups only run while the app is running.
   - Follow the **Full Disk Access** steps (System Settings → Privacy & Security → Full Disk Access → add Copy That!). Then quit and reopen Copy That!.

That's the only setup. **Updates install themselves** — Copy That! checks once a day and updates when no backup is running. Your mirrors, history and permissions carry over.

---

## Mirrors — always-on project backups

Pick a source folder (or a whole drive) and a backup drive. Copy That! keeps the backup an exact copy.

- **Only what changed is copied**, and every copy is read back and fingerprint-checked before it counts.
- **Identical names and folder structure**, so project file links hold up if you ever have to work from the backup.
- **Finder tags carry over** and stay in sync as you change them.
- **Grace period** — deleted or replaced files are held on the backup for 1–30 days (your choice) before they're cleared, in case you need them back.
- **Safety check** — if a run would delete a large part of the backup (for example, the source drive didn't mount properly), it stops and asks first.
- **Full verify** — on a schedule you set, every file on both drives is fingerprinted and compared.
- **Travels with your drives** — mirror settings are stored on the drives themselves. Plug the pair into another Mac running Copy That! and it picks up right where it left off. If both drives are unplugged it pauses quietly; if only one is missing, you get a single notification.

## Offload — verified ingest

Drag in your source drives (camera cards, recorder SSDs) and your destination drives (archive drives). Every source is copied to every destination.

- **Organized automatically:** `Event / Shoot date / Source name /` on each destination. The shoot date is suggested from the clips — always double-check it.
- **Copied exactly as-is.** Camera folder structures are never rearranged.
- **Nothing is deleted or overwritten**, ever.
- **Every file is checksum-verified on every destination.**
- **A pass/fail report** is saved next to the footage in `_Copy That Reports`, along with a checksum list.

> **Don't wipe a card until Copy That! says _VERIFIED · SAFE TO WIPE_.**
> If anything fails, the report lists exactly which files and why. Run the offload again — files that already passed are skipped.

---

## The menu bar

The ring icon shows status at a glance — teal when everything's fine, amber when something needs a look, red when there's a problem — and the time until the next backup (you can change this in Settings). Click it for a quick view of every mirror, live progress, and a **Back up now** button.

## Questions or problems

This is an early version and it's improving quickly. If something looks wrong or confusing, take a screenshot and send it to [your name / email].
