# CryptoLab Personal (beta)

CryptoLab is a research lab of AIs that learn from real crypto, stock, gold and oil prices and trade with **pretend money**, so you can see which ones are actually any good. It also follows Kalshi's 15-minute crypto markets and shows the AIs' odds next to Kalshi's own.

> **Pretend money only.** CryptoLab never places a real trade. The "Buy" and "Sell" buttons only show a review screen. Nothing here is financial advice, and no strategy in it is proven to make money.

## Download

**[Download CryptoLab Personal for Windows](https://github.com/mjhub900/cryptolab-releases/raw/main/download/CryptoLab-Personal-Setup.exe)** (Windows 10 or 11, 64-bit)

Version, size and SHA-256 checksum: see [download/SETUP-INFO.txt](download/SETUP-INFO.txt).

## What you need

- Windows 10 or 11, 64-bit.
- About **50 GB free** disk space to start (it grows slowly over time). A fast SSD is best.
- An internet connection. No accounts or keys are needed.
- The PC left on while the lab runs. It learns around the clock.

## Installing

1. Run `CryptoLab-Personal-Setup.exe`.
2. Windows will probably show **"Windows protected your PC"**, because the installer isn't signed with a paid code-signing certificate. Click **More info**, then **Run anyway**.
3. Choose:
   - **where to install**;
   - **where the lab keeps its data** (an SSD with 50 GB+ free);
   - **which markets to follow**;
   - **how hard the PC should work** (on a powerful PC, pick **Full**).
4. The installer downloads the official Python 3.12 from python.org (it checks Python's signature) and sets everything up.
5. CryptoLab opens in **one window**:
   - First it runs its self-tests, then downloads price history and trains the AIs.
   - The **first start takes a while** (often 1–2 hours; faster on a strong PC). Later starts are quick.
   - When the lab is running, the window turns into the dashboard.

Closing the window leaves the lab running in the background. Clicking the CryptoLab icon brings it back.

## The dashboard

- **Home:** how the AIs are doing, in plain words, each area labelled **Proven**, **Too early**, **No edge** or **Losing** with strict statistical rules. Expect **Too early** for the first weeks.
- **Kalshi 15-min:** Kalshi's live **Buy Up / Buy Down** prices with multipliers (e.g. 62% = 1.61x), the AIs' chance of "up", and when to sell.
- **Invest:** trade ideas only from rules that passed a test on years of price history, sized for your budget.
- **Settings:** looks (Clean, Dark, Hacker, Custom), which markets and AI teams to follow, and this computer's status.

## Updates

CryptoLab updates itself from this page:
- Every few hours it checks [updates/latest.json](updates/latest.json).
- It downloads a newer release only if the file's size and checksum match.
- It then installs it only if the update is **signed with the CryptoLab release key** and passes its self-tests on your PC.

An update that isn't properly signed is rejected, even if it is posted here. Your data and everything the AIs have learned are kept across updates.

## Beta testers: sending a report

The app writes a status report every few minutes to `OneDrive\CryptoLab-Personal\Diagnostics-<your PC name>`. If you don't use OneDrive, the same folder is created in your user folder.

Send these files to whoever gave you CryptoLab:
- `STATUS-SUMMARY.json`
- `APP-LOG.txt`
- `UPDATE-STATUS.txt`
- `REPORT-CARD.txt`

They contain no passwords or keys.

## Privacy and safety

- Everything runs on your PC. CryptoLab *downloads* public market data and its own updates.
- It sends nothing anywhere, unless you turn on **AI sync** (Settings → AI sync) with a key you were given. Then each night it uploads only what its AIs have learned (numbers and scores, no personal data) to a private GitHub repository shared by the beta group, and downloads the best versions back.
- Its reports go to a folder on your PC. If that folder is inside OneDrive, your own OneDrive syncs it to your own account, nowhere else.
- Pretend money only; it never connects to a brokerage or exchange account.
- Third-party parts it uses are listed, with checksums, in the program's `vendor\VENDOR-README.txt`.
