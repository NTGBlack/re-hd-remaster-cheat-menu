# RE HD Remaster Cheat Menu — in-game cheat menu for Resident Evil HD Remaster

**For Resident Evil / biohazard HD REMASTER (Steam, bhd.exe 1.1.0) · Windows · single-player only · beta · free mod, not for sale**

A mod that adds a cheat menu **inside the game** (one `dinput8.dll`, nothing else to run). Press **Alt+O** (or hold **R1 + Cross** / **RB + A** on a controller), click with the mouse, or use the hotkeys. The game pauses while the menu is open.
Menu languages: English · ไทย · 中文 · 日本語 · 한국어

## ⬇️ Download

**[Latest release](https://github.com/NTGBlack/re-hd-remaster-cheat-menu/releases/latest)** or **[Nexus Mods](https://www.nexusmods.com/residentevilbiohazardhdremaster/mods/276)**: `RE_HD_Remaster_Cheat_Menu_<version>.zip`. Check the SHA-256 in the release notes.

![In-game menu](assets/rehd-mod-menu.jpg)

## Install

1. Back up your save (`Steam\userdata\<id>\304240\remote`).
2. Steam → right-click the game → **Manage → Browse local files**.
3. Extract `dinput8.dll` from the archive into that folder — the same folder as `bhd.exe` (the game's .exe). Updating: extract again and overwrite.
4. Start the game and press **Alt+O**.

Uninstall: delete `dinput8.dll` and the `NTGBlack` folder from the game folder.

## Features

| Key | Feature |
|---|---|
| Alt+O | Open / close the in-game menu (the game pauses) |
| F1 | Full HP + cure poison |
| F2 | God mode (also blocks instant kills: dog, Hunter, Chimera, Tyrant grab + impale, Lisa, big shark — beta) |
| F3 | Ammo never runs out (no reload) |
| F4 | Ink Ribbons never run out |
| F5 | Defense items never run out (Dagger, Flash Grenade / Stun Gun) |
| F6 | One-hit kill |
| F7 / F8 | Damage multiplier up / down |
| F9 | No Crimson Heads |
| F10 | One-shot head burst: every handgun / shotgun / magnum shot bursts a zombie's head |
| F11 / Shift+F11 | Freeze play time / Saves are not counted |
| Insert | Open the item box anywhere |
| Delete · Ctrl+X | Game speed x1 – x4 · hold Ctrl+X for x4 |
| Menu | Add item (any item, first empty bag slot) · remove item (weapons the character can't hold are dimmed) · voice feedback · hotkeys on/off · red **Turn all cheats off** button |

## 🎮 Controller

Xbox, PlayStation and any pad Steam supports.

| Button | Action |
|---|---|
| Hold **R1 + Cross** (Xbox: **RB + A**) ~0.5 s | Open / close the menu |
| Left stick | Move the cursor (it appears when you move the stick) |
| Circle / B | Click / select |
| Cross / A | Back / close |
| Right stick | Scroll |
| D-pad | Move between rows |

## Notes

- **Cheats are remembered**: what you turn on is saved in `NTGBlack\REHD.ini` and comes back after restarting the game. The red **Turn all cheats off** button at the top of the menu puts everything back to OFF / x1.
- Game speed is always x1 while loading, at doors and during events.
- Remove an item: **Add item** tab → **Remove** next to it → **Sure?** (the equipped weapon can't be removed).
- Items you add, play time and the save count are saved with your game. Key items can break the story.
- Extra inventory slots are not possible: the bag size is built into the game.
- **Works with .asi mods** (0.9.3): put the `.asi` file in the game folder, in `scripts\` or in `plugins\` and this menu loads it. You do **not** need Ultimate ASI Loader (its `dinput8.dll` would replace this menu). Turn it off with `LoadAsiMods=0` under `[Prefs]` in `NTGBlack\REHD.ini`.
- **Beta:** "No Crimson Heads" and the damage multiplier have not been fully tested yet.
- Bug reports: attach `NTGBlack\REHD_log.txt` from the game folder → [Discord](https://discord.gg/U4ZAwR6mfP) or the Issues tab.

## ➕ Also try

| Mod | What it does | Links |
|---|---|---|
| **RE HD Remaster Door Skip** | Skips the door scenes (~2 s instead of 7.5 s), works together with this menu | [Nexus Mods](https://www.nexusmods.com/residentevilbiohazardhdremaster/mods/282) · [GitHub](https://github.com/NTGBlack/re-hd-remaster-door-skip) · [Website](https://ntgblack.web.app/resident-evil-hd-door-skip) |
| **RE HD Remaster แปลไทย** | Thai translation of the whole game, works together with this menu | [Nexus Mods](https://www.nexusmods.com/residentevilbiohazardhdremaster/mods/277) · [GitHub](https://github.com/NTGBlack/re-hd-remaster-thai) · [Website](https://ntgblack.web.app/resident-evil-hd-remaster-thai) |

---

### ภาษาไทย
เมนูสูตรโกงในเกมสำหรับ Resident Evil HD Remaster (Steam) เป็นไฟล์ `dinput8.dll` ไฟล์เดียว ไม่ต้องเปิดโปรแกรมแยก · mod ฟรี ห้ามขาย
**ติดตั้ง:** สำรองเซฟก่อน → Steam → คลิกขวาที่เกม → Manage → Browse local files → แตก `dinput8.dll` ไว้ในโฟลเดอร์เดียวกับ `bhd.exe` (ไฟล์ .exe ของเกม) → เปิดเกมแล้วกด **Alt+O**
**จอย:** กด **R1 + กากบาท** (Xbox: **RB + A**) ค้างไว้ประมาณ 0.5 วินาที เปิด / ปิดเมนู · อนาล็อกซ้ายเลื่อนเคอร์เซอร์ · วงกลม / B คลิก · กากบาท / A ย้อนกลับ · อนาล็อกขวาเลื่อนหน้า · ปุ่มทิศทางเลื่อนระหว่างแถว
**จำค่าสูตร:** สูตรที่เปิดไว้จะถูกจำ (`NTGBlack\REHD.ini`) เปิดเกมใหม่ก็ยังอยู่ · ปุ่มสีแดง **Turn all cheats off** ด้านบนเมนู ปิดทุกอย่างกลับเป็น ปิด / x1
**ใช้กับ mod .asi ได้:** วางไฟล์ `.asi` ในโฟลเดอร์เกม, `scripts` หรือ `plugins` ได้เลย ไม่ต้องลง ASI Loader (0.9.3)
**ยิงหัวกระจุย (F10, 0.9.4):** ยิงซอมบี้ด้วยปืนพก / ลูกซอง / แม็กนั่ม นัดเดียวหัวกระจุย
**ถอนการติดตั้ง:** ลบ `dinput8.dll` และโฟลเดอร์ `NTGBlack`
**ลองด้วย:** RE HD Remaster Door Skip — ข้ามฉากเปิดประตู (~2 วินาที แทน 7.5) ใช้ร่วมกับเมนูนี้ได้ · [Nexus Mods](https://www.nexusmods.com/residentevilbiohazardhdremaster/mods/282) · [GitHub](https://github.com/NTGBlack/re-hd-remaster-door-skip) · [เว็บไซต์](https://ntgblack.web.app/resident-evil-hd-door-skip?lang=th)
เวอร์ชันนี้เป็น beta: "ไม่มี Crimson Head" และตัวคูณดาเมจยังทดสอบไม่ครบ

## Links

🟠 [Nexus Mods](https://www.nexusmods.com/residentevilbiohazardhdremaster/mods/276) · 🌐 [Website](https://ntgblack.web.app/resident-evil-hd-remaster-cheats) · 💬 [Discord](https://discord.gg/U4ZAwR6mfP) · 🧡 [Ko-fi](https://ko-fi.com/ntgblack)

**License:** MIT, Copyright (c) 2026 NTGBlack (see [LICENSE](LICENSE)). The release files are covered; the mod source is not published. The mod is free, please don't sell it.

Not affiliated with CAPCOM. Uses Dear ImGui (MIT) and MinHook (BSD-2-Clause); their notices are in `THIRD_PARTY_LICENSES.txt` in the zip.
