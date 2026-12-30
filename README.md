# Titan Dolos

An **offline-only** cheat launcher for single-player games on Windows. Pick your cheats and press Play. Titan Dolos starts the game with them turned on and puts everything back when the game closes.

**Download the latest version:** [Releases → Latest](https://github.com/rogerstech/titan-dolos-releases/releases/latest)

> ⚠️ **Offline and single-player only.** Never take a cheated character or save online. Doing that can get your account flagged or banned, and it ruins the game for other people.

---

## Supported games

### Demon's Souls (Regaliant)

Titan Dolos turns on the game's own developer settings when it starts. Nothing is injected into the game's memory.

**Confirmed working:**

| Cheat | Notes |
|---|---|
| God mode | You take no damage from hits. **Long falls still kill you.** That's on purpose: keep some fear of death. |
| Infinite stamina | Stamina refills almost instantly. |
| One-hit kills | |
| Carry more items | Raises the item weight limit, so big stacks fit. |
| Skip the start-up logos | |
| Cutscene skip without the confirm prompt | You still hold the skip button. |
| Add souls | Set the amount in the app. |
| Add items | Search the built-in item list by name, set the amount, press **Add to list**. Works for goods (stones, consumables), weapons, shields, armor and rings. |
| Learn every spell and miracle | **Permanent:** the spells stay after you untick it. |
| Unlock all magic slots | Only while it's ticked. |
| Give 1 of every item | ⚠️ Also adds unused "no data" items that **can't be dropped**. Back up your save first. |
| World tendency | Pure White (+200), Neutral (0) or Pure Black (-200) for all worlds at once or per world (Boletarian Palace, Stonefang Tunnel, Tower of Latria, Shrine of Storms, Valley of Defilement). Saved to your game, so set "Don't change" afterwards if you want it to move normally again. |
| Show tendency numbers | Shows the real tendency values on the World/Character Tendency screen. |

**Untested:** adding a single spell by ID (`s ID`). Use **Learn every spell and miracle** instead.

**Not available:** infinite MP and infinite arrows. The game ignores those settings.

Tips:
- Items arrive a minute or two after your save loads. You can change the delay in the app.
- Big stacks can fail all at once if you're over the weight limit. Turn on **Carry more items**.
- Regaliant backs up your save before each session's first change:
  `%APPDATA%\Regaliant\save-backups\`

### Bloodborne (bbport, game version 1.09)

- Point the app at `Bloodborne.exe` in your bbport folder once.
- **Play with cheats** starts the game with your saved bbport settings, or connects to it if it's already running. Your `user\` save folder is backed up first.
- Online play stays on (bbport's servers are community-run). Tick **Block Bloodborne's internet while cheating** to keep a session offline (one admin prompt).
- **Add Blood Echoes** (any amount, max 999,999,999) and **Ctrl+F4** for +100,000. **Confirmed working.**
- **Insight:** add or remove (0 to 99). **Confirmed working.**
- **No HP loss (Ctrl+F1):** HP goes back to full as soon as you're hurt. **Confirmed working.**
- **Infinite stamina (Ctrl+F2):** stamina refilled 20 times a second. **Confirmed working.**
- **No frenzy (Ctrl+F3):** the frenzy meter kept empty, 20 times a second. Untested.
- **Infinite consumables (Ctrl+F6):** while it's on, using an item doesn't use it up. Putting items in storage or giving them away copies them instead. **Confirmed working.**
- **One-hit kills (Ctrl+F5):** anything that takes damage dies from it, except you (NPC helpers too, if they get hit). **Offline only:** it works only when the game was started with **Play with cheats** while **Block Bloodborne's internet while cheating** is ticked, so it can't be used on other players. Confirmed working.
- **Weapons and armor:** search the built-in list, pick the upgrade (+0 to +10; Uncanny and Lost versions are listed separately) and press **Give**. The item arrives through the game's own pickup code. **Confirmed working.**
- **Blood gems and Caryll runes:** same list and Give button. Search by name or effect; **Strongest only** shows the top rating of each. Each gem has the one effect listed. **Confirmed working.**
- **Materials** (Blood Stone Shards to Blood Rock, chalice ritual materials) **Confirmed working**, and **consumables** (Blood Vials, Quicksilver Bullets, Molotovs, papers, Coldblood, Vermin and the four One Third of Umbilical Cord, which change the ending; Vermin and cords **confirmed working**): both come with an amount (1 to 99).
- bbport's own launcher already has never die, stealth, silent footsteps, Rally that never fades and enemy control (its Cheats page).

### Elden Ring (Steam)

- **Play with cheats (offline)** starts the game without Easy Anti-Cheat, blocks its internet for the session (one admin prompt), and backs up your save first.
- Cheats: Infinite HP, Infinite FP, Infinite stamina, +100,000 runes, One-hit kills, Infinite items. Each has a hotkey (Ctrl+F1 to Ctrl+F6).
- **Separate cheat save (recommended):** turn **off** Steam Cloud for Elden Ring first. Your normal save is moved aside during the session and put back afterwards.
- **Play online (no cheats)** starts the game normally with Easy Anti-Cheat.

### Armored Core VI (Steam)

- **Play with cheats (offline)** starts the game without Easy Anti-Cheat, so it runs in its own offline mode (no PvP, no online parts). It blocks the game's internet for the session (one admin prompt) and backs up your save first.
- Cheats: God mode (Ctrl+F1), Infinite EN (Ctrl+F2), Infinite ammo (Ctrl+F3), +1,000,000 COAM (Ctrl+F4, or any amount), One-hit kills (Ctrl+F5), No overheat (Ctrl+F6). **All untested in game so far.**
- One-hit kills and No overheat change a few bytes of the game's code while ticked. The game sometimes undoes them and Dolos puts them back. No overheat affects every weapon in the fight. One-hit kills can also finish an allied AC that an enemy hits.
- **Separate cheat save (recommended):** turn **off** Steam Cloud for Armored Core VI first. Your normal save is moved aside during the session and put back afterwards.
- **Play online (no cheats)** starts the game normally with Easy Anti-Cheat.

### Mortal Shell II (Steam)

- The cheats run inside the game through a small mod for [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (an open-source Unreal mod loader, MIT licence, shipped with Titan Dolos). **Install cheat mod** puts it in the game folder and **Remove cheat mod** takes it out again. **Play with cheats** installs or updates it for you.
- **Play with cheats (offline)** starts the game through Steam and blocks its internet for the whole session (one admin prompt; decline it and cheats don't start). The mod also switches every cheat off if a co-op session is ever active, and within 10 seconds of Titan Dolos closing. Your save folder is backed up first.
- Cheats: God mode (Ctrl+F1), Infinite Resolve (Ctrl+F2), Infinite sidearm ammo (Ctrl+F3), Add Coin (Ctrl+F4, any amount; Gloom has its own button), One-hit kills (Ctrl+F5, enemies only), Infinite healing charges (Ctrl+F6). The game has no stamina bar, so there's no stamina cheat. **All untested in game so far.**
- **Give items:** a searchable list of 236 items taken from the game's own files: currency, Tarforge materials, weapons, sidearms, shells, seals, tarstones, Nektar and key items. Items arrive through the game's own add-item code and are saved like a pickup. Key items can skip a puzzle or confuse a quest, so only give them if you mean to.
- **Play normally (cheats off)** starts the game through Steam. The mod does nothing unless a Titan Dolos cheat session is running.

---

## Install

1. Download **TitanDolos-Setup-x.y.z.exe** (installer) or **TitanDolos-x.y.z-portable.zip** (no install) from [the latest release](https://github.com/rogerstech/titan-dolos-releases/releases/latest).
2. **Windows SmartScreen** will say "Windows protected your PC" because the app isn't code-signed. Click **More info → Run anyway**.
3. The installer needs no admin rights. It installs to:
   ```
   %LOCALAPPDATA%\Programs\Titan Dolos
   ```
4. Updates: press **Update now** in the app. It downloads from this page and checks the file's SHA-256 before installing.

Needs Windows 10 or 11 (.NET Framework 4.8, already built in).

---

## Windows Defender

Cheat tools change how games run, so antivirus software often flags them as "HackTool" or "Trainer" even when they're harmless. If Defender quarantines or deletes Titan Dolos, you can add an exclusion for **its folder only**.

### ⚠️ Read this before adding an exclusion

- **Defender stops scanning everything inside an excluded folder.** Anything that lands there later, including malware, won't be checked.
- **Exclude only the Titan Dolos folder.** Never exclude a whole drive, `Downloads`, `Desktop`, `C:\Users\<you>` or `%LOCALAPPDATA%` as a whole.
- **Download only from this page.** A copy from anywhere else (Discord re-uploads, mirrors, "cracked" versions) could be anything. Don't exclude it.
- **Check the file hash first.** Every release has a `SHA256SUMS.txt`. In PowerShell:
  ```
  Get-FileHash .\TitanDolos-Setup-*.exe -Algorithm SHA256
  ```
  The result must match the line in `SHA256SUMS.txt` exactly. If it doesn't match, delete the file and don't run it.
- **Remove the exclusion when you uninstall** Titan Dolos.

### How to add the exclusion

1. Open **Windows Security** → **Virus & threat protection**.
2. Under *Virus & threat protection settings*, click **Manage settings**.
3. Scroll to **Exclusions** → **Add or remove exclusions** → **Add an exclusion** → **Folder**.
4. Pick the install folder (paste this into the address bar):
   ```
   %LOCALAPPDATA%\Programs\Titan Dolos
   ```
   If you use the portable zip, pick the folder you unzipped it into instead.

If Defender already quarantined it: **Windows Security → Virus & threat protection → Protection history**, open the entry and choose **Restore**. Only do that if you downloaded the file from this page and the hash matched.

To remove the exclusion later, go back to **Add or remove exclusions** and remove the folder.

---

## If something goes wrong

- Elden Ring, Armored Core VI and Bloodborne: your save folder is zipped to `Documents\Titan Dolos\Save Backups` before every cheat session.
- Demon's Souls: Regaliant keeps its own save backups (see the tips above).
- The app's log is at:
  ```
  %APPDATA%\TitanDolos\dolos.log
  ```
- For Demon's Souls, the game's own log is the `dsport.log` in the newest folder under `%LOCALAPPDATA%\Regaliant\logs\`.

---

## Credits

The Demon's Souls item list comes from [sekhnat/des-save-editor](https://github.com/sekhnat/des-save-editor) (MIT licence, © 2026 sekhnat). The licence text ships with the app as `THIRD-PARTY-des-items-LICENSE.txt`. The Bloodborne 1.09 memory addresses come from [ASNH0/Bloodborne-shadps4-mod-menu](https://github.com/ASNH0/Bloodborne-shadps4-mod-menu) (MIT licence, © 2026 ASNH0). The Bloodborne stamina address comes from the [GoldHEN cheat repository](https://github.com/GoldHEN/GoldHEN_Cheat_Repository)'s Bloodborne 1.09 cheats. The game's add-item address comes from [billymooreq/bloodborne-practice-tool](https://github.com/billymooreq/bloodborne-practice-tool) (MIT licence, © 2026 billymoore). Bloodborne weapon and armor names and IDs come from [Noxde/Bloodborne-save-editor](https://github.com/Noxde/Bloodborne-save-editor) (GPL-3.0). The Armored Core VI memory offsets come from [The Grand Archives' ARMORED CORE VI Cheat Engine table](https://github.com/The-Grand-Archives/ARMORED-CORE-VI-CT-TGA) (GPL-3.0). The Mortal Shell II cheats run on [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) v4.0.0 and its Mortal Shell II config (MIT licence, © UE4SS-RE); its licence ships with the app as `data\ue4ss\LICENSE-UE4SS.txt`.

Titan Dolos isn't affiliated with FromSoftware, Bandai Namco, Sony, Bluepoint, Cold Symmetry, Playstack, the Regaliant project or bbport.
