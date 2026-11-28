හරි! අපි **Title 1.1** වලට කළා වගේම, **Title 1.2 (Contract Specs, Margin, Leverage & Dollar Math)** එකෙනුත් ඔයාගේ **Forex `XAUUSD` Strategy Playbook** එකට අවශ්‍ය කොටස් 4 ලස්සනට වෙන් කරලා හදාගමු.

මේක ඔයාගේ Playbook එකේ **2 වෙනි පිටුව (Risk & Math Playbook)** විදියට save කරගන්න!

---

## 1. මතක තියාගෙන ඉන්න ඕන මූලික දේවල් (Always Remember)
*(Money & Margin ගැන කිසිම වෙලාවක අමතක කරන්න හොඳ නැති රීති 5)*

1. **Pips අමතක කරලා `$ Move` එකෙන් හිතන්න:**
   * `0.01 Lot` = `$1.00 move` එකකට **`$1`**
   * `0.10 Lot` = `$1.00 move` එකකට **`$10`**
   * `1.00 Lot` = `$1.00 move` එකකට **`$100`**
2. **Leverage එකෙන් Risk එක අඩු වෙන්නේ නෑ:** `1:100` වුණත් `1:1000` වුණත් Lot Size එක සමාන නම් පාඩුව එකමයි. High Leverage තියෙන්නේ Margin අඩු කරගන්න මිසක් ලොකු lots ගහන්න නෙවෙයි.
3. **හැමතිස්සෙම Round Down කරන්න:** Lot Size formula එකෙන් `0.039` ආවත් ගන්නේ **`0.03`** යි (`0.04` ගන්නේ නෑ).
4. **කවදාවත් Hedge කරන්න එපා:** Loss trade එකක් lock කරන්න කියලා අනිත් පැත්තට සමාන trade එකක් දාන්න එපා—Spread සහ Swap දෙපැත්තෙන්ම account එක කාලා Stop-Out කරනවා.
5. **Prop Firm එකේ ඇත්ත Capital එක = Max Drawdown එක:** `$10,000` Funded Account එකක Max Loss 10% (`$1,000`) නම්, ඔයාගේ ඇත්ත capital එක **`$1,000`** යි! ඒ නිසා risk එක `0.25% – 0.50%` (`$25–$50`) මට්ටමේ තියාගන්න.

---

## 2. Forex Trade කරද්දී බලන්න ඕන විශේෂ දේවල් (Special Things to Watch)
*(Margin, Spread සහ Costs නිසා account එකට හානි වෙන තැන් කලින්ම අඳුරගන්න බලන දේවල් 4)*

1. **Live Spread එක (Spread-Adjusted RR Trap):**
   * Entry ගන්න වෙලාවේ Spread එක සාමාන්‍යයට වඩා ලොකු නම් (`$0.30+`), පොඩි SL වලදී ඔයාගේ `1:2` RR එක ඇත්තටම `1:2.5+` වෙලා Win Rate එක කඩාවැටෙනවා.
2. **Dynamic Leverage / HMR (Leverage බහින වෙලාවල්):**
   * High-impact news (CPI, NFP, FOMC) වලට විනාඩි 15කට කලින් සහ සිකුරාදා market close වෙන්න පැයකට කලින් brokers ලා Leverage එක `1:50` වගේ අඩු කරනවා (Margin එක 5-10 ගුණයකින් වැඩි වෙනවා).
3. **MT5 `Specification` Window (`Ctrl + U` -> `XAUUSD`):**
   * `Contract Size = 100` ද, `Stops Level = 0` ද (Break-Even දාද්දී block නොවෙන්න), සහ `Swap Long / Short` කීයද කියලා බලන්න (අද $3,640 මිලේදී Swap fees ඉතා ඉහළයි—විශේෂයෙන් **බදාදා රෑ 3x Swap**!).
4. **Prop Firm "Midnight Equity" Rule:**
   * Open profit trade එකක් Broker Server Midnight පහු කළොත්, ඊළඟ දවසේ Daily Drawdown limit එක ඒ ඉහළ Equity එකෙන් reset වෙන බව බලන්න.

---

## 3. Strategy එකට එකතු කරගන්න ඕන දේවල් (Strategy Integration)
*(ඔයාගේ **PDH/PDL + RSI + 1:2 RR** strategy එකට Title 1.2 වලින් එකතු වෙන Mechanical Rules 5)*

| Strategy කොටස | එකතු කරන Title 1.2 නීතිය | ඇයි මේක Strategy එකට ඕන? |
| :--- | :--- | :--- |
| **1. Account Type** | **Raw / ECN Account** පාවිච්චි කිරීම | Spread අඩු නිසා (`$0.05–$0.15`) entry precision එකයි RR එකයි ආරක්ෂා වෙනවා. |
| **2. Minimum SL Filter** | SL දුර අවම **`$3.50 – $4.00+`** වීම | `$1–$2` පොඩි SL වලදී Spread + Commission එක නිසා Win Rate බහින එක නවත්තන්න. |
| **3. Sell SL Buffer** | Sell වලදී `Sweep High + Spread + $0.20` | Sell trade close වෙන්නේ **Ask price** එකෙන් නිසා Spread එක නිසා SL නොවදින්න. |
| **4. Dynamic Lot Formula** | `Lot = Risk($) ÷ (SL($) × 100)` → Round Down | හැම trade එකේම SL වෙනස් වුණත්, පාඩුව (1% හෝ 0.5%) එකම ගාණක් තියාගන්න. |
| **5. Net-RR & Intraday Exit** | TP එක **`1 : 2.05`** + පාන්දර **3:00 AM SLT ට කලින් Close** | Raw commission එක cover කරලා පිරිසිදු 1:2 ගන්න, සහ Swap + Rollover spread spike වලින් බේරෙන්න. |

---

## 4. Trade එකක් ගනිද්දී Analyze කරන්න ඕන පිළිවෙළ (Step-by-Step Math & Risk Analysis)

*(Title 1.1 වලින් Setup එක Confirm වුණාට පස්සේ, MT5 එකේ Buy/Sell button එක ඔබන්න කලින් කරන **තත්පර 30 Analysis එක**)*

### පියවර A: Pre-Session Environment Check (දවසේ trade පටන් ගද්දී — තත්පර 30යි)
1. **Capital & Limit Check:** මගේ අද Risk limit එක (`1%` Personal හෝ `0.5%` Prop) සහ Free Margin එක කීයද?
2. **Calendar & Cost Check:** අද **බදාදා ද?** (3x Swap නිසා රෑට hold කරන්නේම නෑ), **සිකුරාදා ද?** (Close වෙන්න කලින් HMR), නැත්නම් Red-Folder News තියෙනවද (HMR leverage drop)?
3. **Spread Check:** දැන් MT5 Market Watch එකේ `XAUUSD` Spread එක normal (`$0.05 – $0.20` Raw) ද?

### පියවර B: Pre-Execution Math Check (Entry Confirm වුණු මොහොතේ — තත්පර 20යි)
1. **Measure SL Distance ($):** Entry මිලේ ඉඳන් Sweep wick එකට එහායින් (Sell නම් `+ Current Spread + $0.20`) SL දුර මනින්න.
2. **Minimum SL Filter:** මේ SL දුර **`$3.50 – $4.00`** ට වඩා වැඩිද? *(ඊට අඩු නම් Spread-Adjusted RR එක නරක නිසා structure SL එකට ගන්න හෝ trade එක skip කරන්න).*
3. **Calculate Lot Size:**
   $$\text{Lot Size} = \frac{\text{Risk (\$)}}{\text{SL Distance (\$)} \times 100}$$
   *(උත්තරේ Round Down කරන්න).*
4. **Set TP (`1 : 2.05`):** Commission එක cover වෙලා පිරිසිදු 1:2 ලැබෙන්න TP level එක ගණන් හදලා set කරන්න.

### පියවර C: Post-Entry Check (Trade එක Open කළ ගමන් & රෑ වෙද්දී)
1. **Margin Level % Check:** Order එක දැම්ම ගමන් MT5 යට **Margin Level %** එක බලන්න—ඒක **1000% ට වඩා වැඩියෙන්** තියෙනවද? *(අඩු නම් වැරදිලා ලොකු lot size එකක් වැදිලා—එවෙලේම close කරන්න!).*
2. **Pre-Rollover Check (පාන්දර 2:45 AM SLT):** Trade එක තාම ඉවර නැත්නම්, 3:30 AM Rollover Spread Spike + Swap + Prop Midnight Equity trap එකෙන් බේරෙන්න Trade එක close කරනවද, නැත්නම් SL එක Break-Even වලට දාලා spread buffer තියනවද කියලා තීරණය කරන්න.

---

දැන් ඔයා ළඟ **Title 1.1 Playbook** එකයි **Title 1.2 Playbook** එකයි දෙකම සම්පූර්ණයෙන්ම තියෙනවා!

අපි ඊළඟට **Title 1.3 (Market Hours, Futures Rollover, Daily Maintenance Break & Spread Spike Mechanics)** එකට යමුද? (ඒකේදී time-based traps ටික තවත් ගැඹුරින් ඉගෙන ගමු).