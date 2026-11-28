# Module 1 — Gold Market Mechanics & Contract Math

[පාඩම් මාලාව](../README.md) · [Roadmap](../00-introduction/README.md)

රත්තරන් වෙළඳපොළේ අභ්‍යන්තර යාන්ත්‍රණය සහ ගණිතය. කොටස් 1.1–1.6 පිළිවෙළට කියවලා අවසානයේ ප්‍රශ්න තුනට උත්තර දෙන්න. මේ පදනම ඉදිරියේදී Macro, Liquidity සහ Strategy පාඩම්වලට යොදාගන්නවා.

## 1.1 Gold Market Ecosystem — Spot (XAUUSD) vs COMEX Futures

- **COMEX Gold Futures (GC, MGC, 1OZ)** — CME Group යටතේ තියෙන මධ්‍යගත exchange එකේ බැංකු, hedge funds සහ අනෙකුත් traders order දානවා. Exchange එක එක් එක් contract එකට price සහ traded volume වාර්තා කරනවා.
- **Spot Gold (XAUUSD / CFD)** — MT4/MT5 වැනි platform එකක broker දෙන XAUUSD contract එක OTC CFD එකක් විය හැකියි. CFD එකකින් physical Gold delivery එකක් ලැබෙන්නේ නැහැ. Quote එක broker ගේ pricing feed එක අනුව වෙනස් වෙන්න පුළුවන්.
- **Basis** — Spot මිල සහ නිශ්චිත expiry එකක් තියෙන Futures contract එකේ මිල අතර පරතරය. Financing, storage සහ expiry දක්වා ඉතිරි කාලය වැනි කරුණු ඒකට බලපානවා. Entry, stop-loss (SL) සහ take-profit (TP) levels mark කරනකොට ඔයා order දාන symbol එකේ chart එක භාවිත කරන්න.

## 1.2 Contract Specifications — Pips, Ticks & Dollar Value Math

Pip හෝ point එක broker අනුව වෙනස් වෙන්න පුළුවන්. මුලින්ම Gold මිල **troy ounce එකකට dollars කීයකින්** වෙනස් වුණාද බලන්න. ඒ වෙනස position එකේ ounces ගණනෙන් ගුණ කළාම costs වලට කලින් ලාභයේ හෝ පාඩුවේ ප්‍රමාණය ලැබෙනවා.

| Market | Symbol / size | Troy oz | Price increment | Increment එකක වටිනාකම | $1.00 move එකක වටිනාකම |
| --- | --- | ---: | ---: | ---: | ---: |
| Futures | GC · 1 contract | 100 | $0.10 | $10.00 | $100.00 |
| Futures | MGC · 1 contract | 10 | $0.10 | $1.00 | $10.00 |
| Futures | 1OZ · 1 contract | 1 | $0.25 | $0.25 | $1.00 |
| CFD | XAUUSD · 1.00 lot | 100 | $0.01 | $1.00 | $100.00 |
| CFD | XAUUSD · 0.10 lot | 10 | $0.01 | $0.10 | $10.00 |
| CFD | XAUUSD · 0.01 lot | 1 | $0.01 | $0.01 | $1.00 |

CFD උදාහරණවල 1 lot = 100 oz සහ price increment එක $0.01 ලෙස ගත්තා. ඔයාගේ platform එකේ symbol specification එකෙන් contract size, tick size සහ lot step බලන්න. Futures පිරිවිතර [CME Metals Product Guide](https://www.cmegroup.com/markets/metals/metals-product-guide) එකෙන් බලන්න පුළුවන්.

- Gold මිල $10කින් වෙනස් වුණොත්, 100 oz position එකක වෙනස $1,000යි. 10 oz එකක $100යි. 1 oz එකක $10යි.
- $5,000 account එකක 100 oz position එකට විරුද්ධව මිල $5ක් ගියොත්, costs වලට කලින් පාඩුව $500යි. ඒක account එකෙන් 10%ක්. Position size තෝරන විදිය 1.6 කොටසේ ගණනය කරමු.

## 1.3 Futures Active Months, Rollover & Daily Break

- **Contract months** — February (G), April (J), June (M), August (Q), October (V), December (Z) කියන month codes හඳුනාගන්න. උදාහරණයක් විදිහට GCZ26 කියන්නේ 2026 December contract එක. GCG27 කියන්නේ 2027 February contract එක.
- **Rollover** — Expiry එක ළං වෙද්දී trading volume එක පසු මාසයක contract එකකට මාරු වෙන්න පුළුවන්. Order එකක් දාන්න කලින් dated contracts වල volume, exchange calendar එකේ First Notice Day සහ broker cutoff බලන්න. TradingView හි GC1! continuous chart එකෙන් chart history බලන්නත්, order එකට platform එකේ dated contract එක තහවුරු කරන්නත් පුළුවන්.
- **Daily settlement** — GC active contract එකේ daily settlement ගණනයට සාමාන්‍යයෙන් 1:29–1:30 PM ET අතර trading activity යොදාගන්නවා. [CME Gold Settlement Procedure](https://www.cmegroup.com/content/dam/cmegroup/notices/ser/2025/12/ser-9637.pdf)
- **Maintenance break** — CME Globex සාමාන්‍ය schedule එකේ සඳුදා සිට බ්‍රහස්පතින්දා දක්වා 5:00–6:00 PM ET අතර trade කිරීම නවතිනවා. Holiday hours වෙනස් වෙන්න පුළුවන්. [CME Gold Futures Contract Specs](https://www.cmegroup.com/markets/metals/precious/gold/specs)

| සිදුවීම | New York වේලාව | US Standard Time කාලයේ SLT | US Daylight Saving කාලයේ SLT |
| --- | --- | --- | --- |
| Daily settlement | 1:30 PM | ඊළඟ දවසේ 12:00 AM | 11:00 PM |
| Maintenance break | 5:00–6:00 PM | ඊළඟ දවසේ 3:30–4:30 AM | ඊළඟ දවසේ 2:30–3:30 AM |

**XAUUSD rollover** — Broker එක අනුව trading break, swap charge සහ triple-swap දිනය වෙනස් වෙනවා. Liquidity අඩු වෙද්දී spread එක පළල් වෙන්න පුළුවන්. ඒ වෙලාවේ tight SL එකකට Bid හෝ Ask quote එක ළඟා වෙන විදිය ඊළඟ කොටසෙන් බලමු.

## 1.4 Bid/Ask Mechanics, Spread & Slippage

MT4/MT5 වැනි platform එකක OTC chart එක සාමාන්‍යයෙන් Bid quote එක පෙන්වනවා. **Ask = Bid + Spread.**

| Position එක | Market entry quote එක | Close quote එක |
| --- | --- | --- |
| Buy | Ask | Bid |
| Sell | Bid | Ask |

Sell trade එකක SL එකට Bid line එක ළඟා වෙලා නැති බව chart එකෙන් පෙනුණත්, Ask quote එක SL එකට ළඟා වුණොත් stop එක trigger වෙන්න පුළුවන්. Spread එක පළල් වෙනකොට මේ වෙනස වඩා පැහැදිලි වෙනවා.

**Slippage** කියන්නේ trigger price එක සහ fill price එක අතර වෙනස. උදාහරණයක් විදිහට sell position එකක stop එක $3,640.00දී trigger වෙලා, news event එකක් හෝ liquidity අඩුවීමක් නිසා $3,643.50දී fill වුණොත් adverse slippage එක oz එකකට $3.50යි.

## 1.5 Gold Volatility & ATR

Gold මිල $1,800 නම් 1%ක move එක $18යි. මිල $3,600 නම් ඒ ප්‍රතිශතයම $36යි. ඒ නිසා එකම $2 SL දුර හැම setup එකකටම යොදනවා වෙනුවට, chart එකේ structure සහ volatility දෙකම බලන්න.

1. TradingView chart එකට **ATR (14)** එක දාගන්න. Average True Range එක gap ඇතුළුව මෑත bars වල price range එක මනිනවා.
2. **Daily ATR (1D)** බලලා $60 TP එකක් මෑත දෛනික ranges එක්ක සසඳන්න. ATR එකෙන් දවසේ ඉතිරි move එක හෝ දිශාව අනාවැකි කියන්න බැහැ.
3. **Entry timeframe ATR (5m / 15m)** එක්ක setup එකේ SL distance එක සසඳන්න. ATR එකේ 1.5×–2× දුරක් හෝ liquidity sweep wick එකට එහා ATR buffer එකක් යොදාගැනීම backtest කරන්න පුළුවන්. Setup එක වැරදි බව පෙන්වන price level එක සහ backtest results අනුව stop එක තෝරන්න.

## 1.6 Position Sizing Formula

Setup එකෙන් SL දුර තීරණය කළාට පස්සේ, කලින් තෝරාගත් dollar risk budget එකට position size එක ගළපන්න.

- **SL දුර ($/oz)** = Entry සහ SL අතර නිරපේක්ෂ වෙනස
- **Position size (oz)** = Risk budget ($) ÷ SL දුර ($/oz)
- **Lots හෝ contracts** = Position size (oz) ÷ lot එකක හෝ contract එකක ounces ගණන

ලැබෙන ගණන platform එක පිළිගන්න lot step එකට හෝ සම්පූර්ණ Futures contracts ගණනට **පහළට round කරන්න**. අවම size එකත් risk budget එක ඉක්මවනවා නම් ඒ setup එක skip කරන්න. පහළ ගණන් SL මිලටම fill වුණා කියලා උපකල්පනය කරනවා. Commissions, මිල ගණන්වලට තවම ඇතුළත් කර නැති spread සහ slippage නිසා සැබෑ පාඩුව වැඩි වෙන්න පුළුවන්.

### උදාහරණය 1 — XAUUSD හෝ 1OZ Futures

$1,000 account එකක 1% risk budget එක $10යි. Entry $3,640.00 සහ SL $3,635.00 නම් දුර $5.00යි. **$10 ÷ $5 = 2 oz**. ඒක 1 lot = 100 oz යන CFD උදාහරණයේ **0.02 lots**, හෝ **1OZ contracts 2ක්**.

### උදාහරණය 2 — MGC Futures

$50,000 funded account උදාහරණයක $250ක risk budget එකක් සහ $8ක SL දුරක් ගමු. **$250 ÷ $8 = 31.25 oz**. MGC එකක 10 oz නිසා **31.25 ÷ 10 = 3.125**. පහළට round කළාම **MGC contracts 3ක්**, ඒ කියන්නේ costs වලට කලින් **3 × 10 × $8 = $240**. Funded account එකේ drawdown limits සහ fees වෙනම ගණන් කරන්න.

## Module 1 — ප්‍රායෝගික පරීක්ෂණය

1. Risk budget එක $100යි. Entry 3650.00 සහ SL 3644.00. Costs නොසලකා, 1 lot = 100 oz සහ 0.01 lot step එකක් යටතේ XAUUSD lot size එක කීයද? MGC contracts කීයද?
2. Sell trade එකක Bid line එක SL එකට $0.30ක් පහළින් තියෙද්දී stop එක trigger වුණා. ඒක සිද්ධ වෙන්නේ කොහොමද?
3. US Standard Time කාලයේ ලංකාවේ පාන්දර 3:30–4:30 අතර COMEX maintenance break එක සහ broker rollover එක සැලකිල්ලට ගන්න. අලුත් order එකක් දාද්දී හෝ tight SL එකක් එක්ක XAUUSD position එකක් hold කරද්දී මොනවා වෙන්න පුළුවන්ද?

Module 2ට යන්න කලින් මේ ප්‍රශ්න තුනට ඔයාගේ ගණන් සහ හේතු එක්ක උත්තර දෙන්න.
