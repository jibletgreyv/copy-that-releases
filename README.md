# Copy That!

A lightweight Mac backup app built for post-production and ingest. It does two jobs well:

- **Mirrors** — keeps a backup drive an exact 1:1 copy of your project folders, automatically, on a schedule.
- **Offload** — copies camera cards, recorder drives and finished projects onto one or more archive drives, and proves every file arrived intact before you wipe or remove anything.

### ⬇️ [Download the latest version](https://github.com/jibletgreyv/copy-that-releases/releases/latest)

Open that link and click the **.dmg** file under **Assets**.

---

## Requirements

- Any Mac — Apple Silicon or Intel
- macOS 14 Sonoma or later

## Installing (one time)

1. Open the downloaded **.dmg** and drag **Copy That!** onto the **Applications** folder.
2. Open **Copy That!** from Applications. macOS will say it can't verify the developer — click **Done** or **Cancel** (not Move to Trash).
3. Open **System Settings → Privacy & Security**, scroll down to the message about Copy That!, and click **Open Anyway**. Enter your password.
4. Copy That! opens and a ring icon appears in your menu bar.
5. In Copy That!, click the **gear icon** (Settings):
   - Turn on **Open Copy That! when I log in** — backups only run while the app is running.
   - Follow the **Full Disk Access** steps (System Settings → Privacy & Security → Full Disk Access → add Copy That!). Then quit and reopen Copy That!.

That's the only setup. **Updates install themselves** — Copy That! checks once a day and updates when no backup is running. Your mirrors, history and permissions carry over.

---

## Mirrors — always-on project backups

Pick a source folder (or a whole drive) and a backup drive. Copy That! keeps the backup an exact copy.

- **Runs on a fixed schedule** — for example every hour, on the hour.
- **Only what changed is copied**, and every copy is read back and fingerprint-checked before it counts.
- **Identical names and folder structure**, so project file links hold up if you ever have to work from the backup.
- **Finder tags carry over** and stay in sync as you change them.
- **Grace period** — deleted or replaced files are held on the backup for 1–30 days (your choice) before they're cleared, in case you need them back.
- **Safety check** — if a run would delete a large part of the backup (for example, the source drive didn't mount properly), it stops and asks first.
- **Full verify** — on a schedule you set, every file on both drives is fingerprinted and compared.
- **Travels with your drives** — mirror settings are stored on the drives themselves. Plug the pair into another Mac running Copy That! and it picks up right where it left off. If both drives are unplugged it pauses quietly; if only one is missing, you get a single notification.

## Offload — verified copies to archive drives

Drag in what you're copying and the drives it's going to. Every source is copied to every destination, and every file is checksum-verified on every drive. Nothing is ever deleted or overwritten. Progress shows how much is left and roughly when it'll finish.

Offload has two modes. Copy That! picks one based on what you drop in, and you can switch it with the toggle at the top.

**Footage Dump** — for camera cards and recorder drives from a shoot
- Organized automatically into `Event / Shoot date / Source name /` on each destination.
- The shoot date is suggested from the clips — always double-check it.
- Camera folder structures are copied exactly as-is, never rearranged.

**Project Archive** — for finished projects and other folders
- Each folder is copied as-is, with its **exact name**, onto each archive drive — at the top level, or inside a folder you choose.
- No event folders, dates or renaming, so project links keep working from the archive.
- If a folder is already on the archive drive, matching files are checked and skipped; anything different is never overwritten and is listed in the report.

**Both modes**
- Each destination shows its **format and free space** (APFS, ExFAT, Mac OS Extended…). Copy That! warns you before starting if a drive can't take the job — for example FAT32 drives can't hold files of 4 GB or more, and Macs can't write to NTFS drives.
- A **pass/fail report** and checksum list are saved on each destination in `_Copy That Reports`.

> **Don't wipe a card or remove the originals until Copy That! says _VERIFIED_.**
> If anything fails, the report lists exactly which files and why. Run it again — files that already passed are skipped.

---

## The menu bar

The ring icon shows status at a glance — teal when everything's fine, amber when something needs a look, red when there's a problem — plus the time until the next backup (you can change this in Settings). Click it for a quick view of every mirror, live progress, and a **Back up now** button.

## Questions or problems

This is an early version and it's improving quickly. If something looks wrong or confusing, take a screenshot and send it to daniel@sweeneyandsons.tv.
