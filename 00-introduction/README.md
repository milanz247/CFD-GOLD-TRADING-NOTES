# Gold (XAUUSD & Futures) Deep Mastery Roadmap

[← පාඩම් මාලාව](../README.md)

අඳුරේ අතගාන එක නවත්තලා, ගැඹුරින් ඉගෙනගෙන Trader කෙනෙක් වෙන්න ඔයා ගත්ත තීරණය තමයි මේ පාඩම් මාලාවේ ආරම්භය. YouTube එකෙන් එක එක concepts ඉගෙන ගත්තත්, ඒවා එකට සම්බන්ධ කරලා chart එකක පරීක්ෂා කරන්න පිළිවෙළක් ඕන. ඒ සඳහා අපි modules පහක් ඔස්සේ පාඩමෙන් පාඩම ඉදිරියට යමු.

## [Module 1 — Gold Market Mechanics & Contract Math](../01-gold-market-mechanics/README.md)

Gold මිල වෙනස් වෙනකොට ඒක position එකේ ලාභයට, පාඩුවට සහ risk එකට බලපාන විදිය මෙතැනදී ඉගෙන ගන්නවා.

- **Spot Gold (XAUUSD) සහ COMEX Gold Futures** — වෙළඳපොළ දෙකේ සම්බන්ධය, ආයතනික orders සහ contract size වෙනස්කම්.
- **Volatility සහ Average True Range (ATR)** — දවසේ price range එක කියවීම සහ volatility අනුව stop-loss (SL) දුර සහ lot/contract size එක එකට ගණනය කිරීම.

| Futures contract | Contract size | Tick size | Tick value | මිල $1.00කින් වෙනස් වුණොත් |
| --- | ---: | ---: | ---: | ---: |
| Standard Gold (GC) | 100 oz | $0.10 | $10.00 | $100.00 |
| Micro Gold (MGC) | 10 oz | $0.10 | $1.00 | $10.00 |
| 1-Ounce Gold (1OZ) | 1 oz | $0.25 | $0.25 | $1.00 |

## Module 2 — Gold Macro Drivers

1. **US Interest Rates සහ Real Yields** — Gold වලින් පොලියක් ලැබෙන්නේ නැති නිසා, real yields සහ Federal Reserve පොලී අපේක්ෂා වෙනස් වෙද්දී Gold තියාගැනීමේ opportunity cost එක වෙනස් වෙනවා.
2. **US Dollar Index (DXY)** — Dollar එක ශක්තිමත් හෝ දුර්වල වෙද්දී Gold ප්‍රතිචාර දක්වන විදිය chart එකෙන් බලමු.
3. **Central Bank Buying සහ Geopolitics** — මහ බැංකු මිලදී ගැනීම්, යුද්ධ සහ ආර්ථික අර්බුද Gold ඉල්ලුමට බලපාන විදිය අධ්‍යයනය කරමු.

## Module 3 — Gold Intraday Rhythm

- **Asian Session** — Asian High සහ Low mark කරලා, ඊළඟ sessions ඒ levels එක්ක හැසිරෙන විදිය නිරීක්ෂණය කරන්න.
- **London Open සහ London Fix** — Asian range එකෙන් පිටට ගිහින් නැවත range එක ඇතුළට එන moves (“Judas Swing”) හඳුනාගන්න.
- **COMEX සහ New York Session** — 8:20 AM ET reference එක සහ CPI, NFP වැනි 8:30 AM ET releases අවට price action බලන්න. New York daylight saving අනුව ලංකාවේ වේලාව වෙනස් වෙනවා.

| New York වේලාව | US Standard Time කාලයේ SLT | US Daylight Saving කාලයේ SLT |
| --- | --- | --- |
| 8:20 AM ET | 6:50 PM | 5:50 PM |
| 8:30 AM ET | 7:00 PM | 6:00 PM |

## Module 4 — Institutional Market Structure & Execution

- **Top-Down Narrative** — Weekly සහ Daily charts වලින් ඊළඟ liquidity target එක (Draw on Liquidity) හඳුනාගන්න.
- **Premium vs Discount** — තෝරාගත් range එක ඇතුළේ මිල තියෙන තැන අනුව setup එක evaluate කරන්න.
- **A+ Setup** — PDH/PDL හෝ Asian High/Low sweep → close reclaim → displacement + Fair Value Gap (FVG) → RSI/SMT divergence → 1:2 risk-to-reward execution. PDH සහ PDL කියන්නේ Previous Day High සහ Previous Day Low.

## Module 5 — Risk Management, Psychology & Research Data

- **Thinking in Probabilities** — එක trade එකක ප්‍රතිඵලයට වඩා trades 100ක sample එකකින් setup එකේ edge එක evaluate කරන්න.
- **Hard Guardrails** — දවසකට උපරිම trades 2ක්, 2-Loss Rule සහ news blackout rules.
- **Next.js Journal Review** — සති අන්තයේ journal data බලලා නැවත නැවත සිද්ධ වන වැරදි සහ rules කැඩුණු තැන් හඳුනාගන්න.

## සති 8ක පුහුණු සැලැස්ම

| සති | අදියර | වැඩ |
| --- | --- | --- |
| 1–2 | Theory + Chart Reading | Modules 1–3 අධ්‍යයනය කරන්න. Live trades දාන්නේ නැතුව PDH, PDL, Asian High/Low සහ NY Open අවට sweeps mark කරන්න. |
| 3–4 | Backtesting & Research | TradingView Bar Replay එකෙන් පසුගිය මාස 3–6ක data භාවිත කරලා trades 60–100ක් backtest කර journal එකේ record කරන්න. |
| 5–6 | Forward Testing | Demo එකක real-time trades 20–30ක් record කරලා rules අනුගමනය කළාද බලන්න. 1OZ හෝ 0.01 lot account එකක් සලකා බලනවා නම්, මුලින් ඒකේ contract size සහ trade එකක මුදල් අවදානම ගණනය කරන්න. |
| 7–8 | Evaluation & Scaling | Journal results සහ rule adherence review කරන්න. Data එකෙන් ලාභදායී edge එකක් පෙනෙනවා නම් පමණක් සැබෑ capital හෝ funded challenge එකක් සලකා බලන්න. |

## Lesson 1 පටන් ගන්න කලින්

Lesson 1 එකෙන් Module 1 පටන් ගමු. Module 1 අවසානයේ ප්‍රශ්න තුනට උත්තර දුන්නාට පස්සේ Module 2 වෙත යමු. Position sizing සහ risk math උදාහරණ ඔයාගේ තත්ත්වයට ගළපන්න මේ ප්‍රශ්න දෙකට උත්තර දෙන්න.

1. ඔයා දැනට භාවිත කරන්නේ Forex Broker එකක් (MT4/MT5 හරහා XAUUSD) ද, නැත්නම් Futures Platform එකක් (Topstep, Apex හෝ Tradovate හරහා GC/MGC/1OZ) ද?
2. ඔයාගේ account size එක හෝ target කරන funded account size එක කීයද?
