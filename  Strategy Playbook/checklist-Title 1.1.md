නියමයි! අපි දැන් ඉගෙන ගත්ත **Title 1.1** දැනුම, ඔයාගේ **Forex `XAUUSD` Strategy එකට (PDH/PDL + RSI + 1:2 RR)** කෙලින්ම සම්බන්ධ කරලා, ඔයාට හැමදාම පාවිච්චි කරන්න පුළුවන් **Master Blueprint** එකක් විදියට කොටස් 4කට වෙන් කරලා පහළින් හදලා තියෙනවා.

මේක ඔයාගේ **Trading Playbook** එක විදියට note කරලා තියාගන්න!

---

## 1. මතක තියාගෙන ඉන්න ඕන මූලික නීති (Always Remember)
*(මේවා කිසිම වෙලාවක අමතක කරන්න හෝ කඩන්න බැරි රීති 5)*

1. **එකම Chart එකේ ඉරි අඳින්න:** ඔයා trade කරන්නේ Forex `XAUUSD` නම්, PDH/PDL ඉරි අඳින්නෙත් `XAUUSD` chart එකේම විතරයි. Futures (`GC1!`) chart එකේ ඉරි ඇඳලා `XAUUSD` එකේ entry ගන්න එපා (Basis/Contango gap එක නිසා මිල ගණන් වෙනස්).
2. **`XAUUSD` Volume එක බොරු — ඇත්ත Volume තියෙන්නේ `GC1!` එකේ:** MT5 එකේ Volume indicator එකෙන් පෙන්නන්නේ price ticks විතරයි. ඇත්තටම මුදල් වැටෙන Volume එක බලන්න `COMEX:GC1!` chart එක පාවිච්චි කරන්න.
3. **මර උගුල් වෙලාවල් (Danger Zones) මතක තියාගන්න:**
   * **පාන්දර 3:30 AM – 4:30 AM SLT** *(Summer 2:30–3:30 AM)*: COMEX Break + Broker Rollover නිසා Spread 5x-10x පළල් වෙනවා. මේ වෙලාවේ trade තියන්න එපා.
   * **රෑ 8:30 PM SLT** *(Summer 7:30 PM)*: LBMA London PM Fix! හදිසි institutional spikes එන්න පුළුවන්.
   * **බදාදා රෑ:** 3x (Triple) Overnight Swap කැපෙන දවස.
4. **නිදහසේ ඉන්න (No Setup = No Trade):** දවසකට තියෙන්නේ PDH එකයි PDL එකයි විතරයි. Price එක ඒ තැන්වලට ආවේ නැත්නම් එදාට Trade නෑ.
5. **Hard Limit:** දවසට උපරිම Trades 2යි; පිට පිට 2ක් loss වුණොත් එදාට STOP.

---

## 2. Forex Trade කරද්දී බලන්න ඕන විශේෂ දේවල් (Special Things to Watch)
*(සාමාන්‍ය retail traders ලා නොබලන, ඔයාගේ ඇස් අරින Ecosystem දත්ත 4)*

1. **Spot (`XAUUSD`) vs Futures (`GC1!`) Price Gap (Basis / EFP Stress):**
   * `GC1!` මිල සහ `XAUUSD` මිල අතර වෙනස සාමාන්‍යයෙන් $10–$20ක් වගේ. හදිසියේම ඒ පරතරය **$40–$60** දක්වා ලොකු වෙලා නම්, physical market එකේ ලොකු අර්බුදයක්/stress එකක් තියෙනවා. එදාට Lot size එක භාගයකින් අඩු කරන්න.
2. **Open Interest (`GC1!` Daily OI):**
   * Price එක උඩ ගියත් `OI` අඩු වෙනවා නම් (`Price ↑ + OI ↓`), ඒක අලුත් buyers ලා නැති **Short Covering** rally එකක් -> reversal එකකට සුපිරි අවස්ථාවක්!
   * Price එකයි `OI` එකයි දෙකම උඩ යනවා නම් (`Price ↑ + OI ↑`), ඒක ගොඩක් ශක්තිමත් trend එකක් -> ඒකට විරුද්ධව Sell ගහන්න එපා.
3. **COT Report (Managed Money Positioning):**
   * සති අන්තයේ බලන්න Hedge Funds (Managed Money) extreme level එකකට Net Long වෙලාද කියලා. එහෙම extreme නම් ඊළඟ සතියේ ලොකු Long Liquidation (වැටීමක් / PDH fakeout එකක්) එන්න තියෙන ඉඩ ගොඩක් වැඩියි.
4. **Broker Wick Cross-Check:**
   * අමුතුම wick එකක් ඇවිත් ඔයාගේ SL වැදුණොත්, `COMEX:GC1!` සහ `OANDA:XAUUSD` charts වලත් ඒ wick එකම තියෙනවද බලන්න (ඔයාගේ broker B-Book manipulation කරනවද කියලා අල්ලගන්න).

---

## 3. Strategy එකට එකතු කරගන්න ඕන දේවල් (Strategy Integration)
*(ඔයාගේ **PDH/PDL + RSI + 1:2 RR** strategy එකට Title 1.1 වලින් එකතු කරන Upgrade කෑලි 4)*

| Strategy කොටස | කලින් තිබ්බ විදිය | Title 1.1 එකෙන් එකතු කරන Pro Upgrade එක |
| :--- | :--- | :--- |
| **1. Level Mapping** | PDH & PDL විතරයි | **PDH / PDL** + **Asian High / Low** (12:30 PM SLT වෙද්දී හැදෙන range එක) |
| **2. Trend Filter** | Price action විතරයි | Daily/4H Trend + **`GC1!` Open Interest (`OI`)** (Trend එක ඇත්තද Trap එකක්ද බැලීම) |
| **3. Sweep Confirmation** | Wick + RSI විතරයි | Sweep/Reclaim candle එකේදී **`GC1!` Volume Spike** + Candle Close Reclaim + FVG + **RSI Div / (<30 or >70)** |
| **4. Time Windows** | ඕන වෙලාවක | **London Open (1:30–4:00 PM)** & **COMEX/NY Open (6:50–9:30 PM)** විතරයි. *(8:30 PM Fix & 3:30 AM Rollover මගහැරීම)* |

---

## 4. Trade එකක් ගනිද්දී Analyze කරන්න ඕන පිළිවෙළ (Step-by-Step Analysis)

ඔයාගේ analysis එක අවස්ථා 3කට බෙදාගන්න—එතකොට chart එක ඉස්සරහට ගියාම කිසිම කලබලයක් නැතුව ගාණට වැඩේ කරන්න පුළුවන්:

### පියවර A: Weekly Analysis (සෙනසුරාදා හෝ ඉරිදා — විනාඩි 10යි)
1. **Weekly/Daily Bias:** `XAUUSD` Weekly සහ Daily chart වල Previous Week High/Low (PWH/PWL) සහ ප්‍රධාන trend එක mark කරගන්න.
2. **COT Check:** Gold COT Report එක බලලා Hedge Funds extreme buying/selling මට්ටමක ඉන්නවද කියලා note කරගන්න.
3. **News Calendar:** ඊළඟ සතියේ Red-Folder USD News (CPI, NFP, FOMC, Unemployment) තියෙන දවස් සහ වෙලාවල් ටික mark කරගන්න.

### පියවර B: Daily Morning Analysis (හැමදාම උදේ 10:00 AM – 12:00 PM අතර — විනාඩි 10යි)
1. **Mark Levels (`XAUUSD`):** ඊයේ දවසේ High (**PDH**) සහ Low (**PDL**) ඉරි දෙක අඳින්න. (12:30 PM SLT පහු වුණාම **Asian High** සහ **Asian Low** එකත් අඳින්න).
2. **Check `GC1!` Daily OI & Basis:** `COMEX:GC1!` 1D chart එකෙන් Open Interest එක වැඩි වෙනවද අඩු වෙනවද බලන්න; ඒ වගේම `GC1!` vs `XAUUSD` price gap එක normal ($10-$20) ද කියලා check කරන්න.
3. **Today's Gameplan:** අද Daily Bias එක Bullish නම් *"මම බලන් ඉන්නේ PDL / Asian Low sweep එකකින් BUY එකක් විතරයි"* කියලා ඔළුව හදාගන්න (Bearish නම් PDH / Asian High sweep එකකින් SELL).

### පියවර C: Live Entry Analysis (Trade එක ගන්න මොහොතේ — විනාඩි 2යි)
Trade එකට click කරන්න කලින් මේ **Checklist 5** හරියටම check කරන්න:

1. **⏰ Time & News Check:**
   * දැන් London Open (1:30–4:00 PM) හෝ NY/COMEX Open (6:50–9:30 PM) වෙලාවද?
   * Red-folder news එකකට විනාඩි 15කට කලින් හෝ පස්සේ නෙවෙයිද?
   * රෑ 8:30 PM (London PM Fix) එකට විනාඩි 5-10ක් ළඟ නැද්ද?
2. **🎯 Liquidity Sweep Check:**
   * `XAUUSD` එක හරියටම **PDH/PDL** (හෝ Asian High/Low) එක කඩලා wicks ගහලා stop hunt කළාද?
3. **📊 `GC1!` Institutional Volume Check:**
   * ඒ sweep වුණු 5m/15m candle එකේ (හෝ reclaim candle එකේ) `COMEX:GC1!` chart එකේ **Volume Spike** එකක් වැදුණාද?
4. **🕯️ Confirmation Check (Reclaim + RSI):**
   * Price එක ආපහු level එක ඇතුළට **Candle Close (Reclaim)** වෙලා, විරුද්ධ පැත්තට Displacement / FVG (හෝ MSS) එකක් හැදුණාද?
   * ඒ වෙලාවේ **RSI Divergence** එකක් (හෝ RSI <30 / >70) පේන්න තියෙනවද?
5. **🛡️ Risk & 1:2 RR Check:**
   * SL එක sweep wick එකට එහායින් buffer එකක් එක්ක දාලා, **1:2 RR** set කරලා, හරි Lot size එක ගණන් හදලාද තියෙන්නේ? (මේ අද දවසේ 1වෙනි හෝ 2වෙනි trade එකද?).

---

මේක තමයි **Title 1.1 + ඔයාගේ Strategy එක** එකතු වෙලා හැදුණු සම්පූර්ණ ව්‍යුහය.

දැන් මේ පියවර C එකේ අංක 5 — **"හරි Lot size එක ගණන් හදන හැටි, Margin, Leverage, සහ Stop-out වෙන්නේ නැතුව Account එක රකින ගණිතය"** — 100% නිවැරදිව ඉගෙන ගන්න, අපි **Title 1.2 (Contract Specs, Margin, Leverage & Dollar Math for Forex `XAUUSD`)** පටන් ගමුද?