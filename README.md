# 🚓 CRX Police Customs (`crx_policecustoms`)

An advanced Law Enforcement (LEO) fleet customization and upfitting system for **QBCore**, powered by **`ox_lib`** and **`ox_target`**. Designed specifically for police, sheriff, state trooper, FIB, and tactical units with one-click fleet presets, a silent emergency lightbar tester, callsign plate generation, and flexible department billing.

---

## ✨ Features

* **LEO-Specific Upfitting Tools:**
  * **Department Fleet Presets:** One-click builds for **Marked Patrol**, **Unmarked / Detective Spec** (gloss black, limo tint, livery removed), and **SWAT / Tactical Spec** (matte black, max armor, bulletproof tires).
  * **Silent Emergency Lightbar Tester:** Activate Code 3 emergency lights directly inside the menu with muted sirens so officers can inspect lightbars, patterns, and extras before leaving the bay.
  * **Callsign / Unit Plate Generator:** Automatically pulls the officer's QBCore `callsign` metadata to stamp their unit number onto the cruiser plate, alongside custom plate text and government/exempt plate styles.
  * **Emergency Equipment & Extras:** Toggle lightbars, pushbars, ALPR cameras, antennas, and interior consoles (`Extra #1–#20`) with live preview.
  * **Dual Livery Support:** Cleanly handles both standard vehicle liveries and Modkit `48` division liveries without conflicts.
* **Full Performance & Cosmetic Suite:**
  * Pursuit Engine tunes, Brakes, Transmission, Suspension, Ballistic Armor, Turbo, Xenon Headlight colors, Underglow, Fleet Paint palettes, Rims, and Bulletproof Run-Flat Tires.
* **Flexible Billing & Server Security:**
  * **Department-Covered or Paid Checkout:** Toggle `Config.FreeForPolice = true` for department-funded upfitting, or `false` to charge officers via a validated cart checkout.
  * **Server-Side Job & Duty Verification:** Verifies the player's job and active duty status on the server before applying modifications or updating `player_vehicles` in MySQL.
  * **Automatic Revert on Exit:** Backing out or closing the menu without confirming automatically restores the cruiser to its original state.
* **Dual Interaction Support (`ox_target` + `[E]` Fallback):**
  * Target the fleet mechanic ped with `ox_target` or use the built-in proximity `[E]` TextUI fallback while seated in a cruiser.
  * Job-restricted map blips appear exclusively for authorized LEO jobs.

---

## 📦 Dependencies

Make sure the following resources are installed and started **before** `crx_policecustoms`:

* [`qb-core`](https://github.com)
* [`ox_lib`](https://github.com)
* [`ox_target`](https://github.com)
* [`oxmysql`](https://github.com) *(optional, required if `Config.SaveToDatabase = true`)*

---

## 🛠️ Installation

1. Download or clone the repository and place the folder into your server's `resources` directory.
2. Ensure the folder is named **`crx_policecustoms`**.
3. Edit `config.lua` to configure your authorized jobs (`police`, `bcso`, `lssd`, `sasp`, `fib`, `noose`), locations, presets, and billing preferences.
4. Add the following line to your `server.cfg`:
   ```cfg
   ensure crx_policecustoms
   ```
5. Restart your server.

---

## 📍 Default Station Locations

* **Mission Row Customs** (`police`, `fib`, `noose`, `sasp`)
* **Alta Police Customs** (`police`, `fib`, `noose`, `sasp`)
* **Vespucci Customs** (`police`, `fib`, `noose`, `sasp`)
* **Davis Sheriff Customs** (`bcso`, `lssd`, `fib`, `noose`, `sasp`)
* **Sandy Shores Customs** (`bcso`, `lssd`, `fib`, `noose`, `sasp`)
* **Paleto Bay Customs** (`bcso`, `lssd`, `fib`, `noose`, `sasp`)

---

## ⚙️ Configuration Overview (`config.lua`)

```lua
Config.PedModel = 'ig_trafficwarden'
Config.UseTarget = true
Config.UseTextUIFallback = true -- Allows [E] prompt inside bay if target isn't used

Config.FreeForPolice = true     -- Set to false to require officer payment at checkout
Config.PaymentAccount = 'bank'  -- 'cash', 'bank', or 'both'
Config.SaveToDatabase = true    -- Saves mods to player_vehicles if owned
Config.UseAnimations = false    -- Enable fleet mechanic walk-up & hood animation
```

---

## 👨‍💻 Author & Credits

* **Author:** `I_AM_FULLYCRX` (`fullcrxstiano_7`)
* **Framework:** QBCore + Overextended (`ox_lib` / `ox_target` / `oxmysql`)
