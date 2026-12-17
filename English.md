# GT-BMS — English overview

**A free, read-only Bluetooth battery-management-system (BMS) monitor for Android and GNU/Linux.** Arabic, English and French.

- **Live**: state of charge, voltage, current, power, cell difference, temperatures, protection flags, range and charge-time estimate.
- **Cells**: every cell in mV, highest/lowest marked, deviation chart, long-term cell tracking.
- **Reports**: charges (with what ended them), GPS trips (distance, Wh/km, regen, map, cost), stationary discharges, daily summary,
  and **Consumption** for a week/month/year/all with the same distance in fuel, each report at the prices of its own day.
- **Alarms and advice**: charge complete, battery low, cell difference; every note says how serious it is (normal / acceptable /
  needs a check / dangerous), why, and what to do. The full-charge reminder weighs the cell difference at the top of the last charge.
- **Several batteries** (2.1): when the battery in use is gone, the app listens for all saved batteries and connects to the strongest
  (the bike you are on), never leaving one that is still heard. Tap the battery name to switch by hand; nearby ones are marked.
- **Computer**: GT-BMS Desktop for GNU/Linux (AppImage, deb, rpm), reads the battery over BlueZ and syncs with the phone on the home network.
- **Supported BMS**: Bestway BWBM (tested), JBD/Xiaoxiang/Overkill, PowerQueen/LiTime/Redodo, 123SmartBMS, JK-BMS and Daly (experimental).
- **Privacy**: no account, no ads, no tracking; data stays on your device. Only read commands are ever sent to the BMS.

Download: [latest release](https://github.com/SalehGNUTUX/GT-BMS/releases/latest) · Site: https://salehgnutux.github.io/GT-BMS/ · License: GPL-3.0-or-later.
