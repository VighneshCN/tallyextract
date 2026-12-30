# Tally data copy

This small tool makes a copy of the books in TallyPrime, so that they can be used to test accounting software.

It only **reads** TallyPrime. It changes nothing, installs nothing and sends nothing anywhere.

## Download

**[Download Tally-data-copy.zip](https://github.com/VighneshCN/tallyextract/raw/main/Tally-data-copy.zip)**

You need a Windows computer with TallyPrime (or TallyPrime Edit Log). Download it on that computer.

## What the file it makes holds

The file holds the **full books** of the companies you pick, so pick only companies you are allowed to share.
For a company with more than five years you choose the last five (counted from its last entry) or all of them;
the year before the first one chosen is read too, in full.
It includes every ledger and entry, party and buyer names and tax numbers, bank details on entries, stock details
and a short note about your computer. [NOTICE](NOTICE) lists everything.

## Steps

The reading can take from minutes to hours, but your own part is about five minutes.

1. **Unzip.** Right-click the downloaded zip, choose **Extract All...**, then **Extract**. Do not run it from inside the zip.
2. **Open TallyPrime** (or TallyPrime Edit Log) with the companies you want to share. Close other programs.
   Plug the computer in and keep the lid open.
3. **Double-click START HERE** in the new folder. If a blue box says "Windows protected your PC", click
   **More info**, then **Run anyway**. If a small box asks, click **Run**.
   It lists your companies. Press Enter for all of them, or type their numbers (like `1,3`) and press Enter.
   If something is wrong, it tells you what to do.
   For a company with more than five years it shows the last five years and asks once: press Enter to read those,
   type `ALL` for every year, or type `CHANGE` to pick another last year.
4. **Wait** for "DONE" (or "Finished, except ..."). A folder opens with one file selected, called
   `Tally data <date> ... .zip`. Share that file, not a zip of the folder that you make yourself. If it stops half way (sleep, power cut, full disk), double-click START HERE
   again and it carries on.

## How to share the result

Share that one file **privately, only with the person who asked you**.

- **Google Drive:** go to drive.google.com, choose New, then File upload, and pick the file. Right-click it,
  choose Share, type that person's email address and click Send.
- **OneDrive:** go to onedrive.com, upload the file, choose Share and type that person's email address.

Do not choose "Anyone with the link". Do not send it by email or WhatsApp.

**Never upload the file to GitHub, and never open an issue or anything else here with your data attached.**

When the person has the file, you can delete the folder the window named at the start (usually `C:\Tally data copy`).

## Questions

Ask the person who sent you this page.
