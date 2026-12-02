---
type: memo
title: "Hedge Decision: Film-Rights EUR Receivable"
scenario: film-rights
date: 2026-12-01
hypothesis: ""
llm_used: "Claude Opus 5.5 (arranged my decisions and the model's figures into the template); Grok Bot (independent validation run)"
---

# Hedge Decision: Film-Rights EUR Receivable

**To:** Chief Financial Officer  
**From:** Nicholas Cancimilla  
**Created by:** Nicholas Cancimilla  
**Updated by:** Nicholas Cancimilla  
**Date Created:** December 1, 2026  
**Date Updated:** December 1, 2026  
**Version:** 1.0  
**LLM Used:** Claude Opus 5.5 (arranged my decisions and the model's figures into the template); Grok Bot (independent validation run)

---

## Executive Summary

I recommend buying a EUR put struck at today's spot, 1.0894, on the full €3.6 million. It costs $80,640 now ($83,325 at settlement with financing), sets a floor of $3,838,515, and keeps the upside if the euro recovers. The bank's forward at 1.1756 would pay more in every scenario short of a 10% euro rally, but that quote sits 6.7% above the rate interest-rate parity supports, and I don't think it's tradeable. Against a fairly priced forward, the put gives up $126,487 in exchange for the upside. If the bank confirms 1.1756 in writing, take the forward instead.

---

## A · Exposure Summary

We receive €3,600,000 from the Spanish streaming platform in 273 days. At the Nov 30 ECB rate of 1.0894, that's worth $3,921,840 today, down $115,920 since Nov 2, when the rate was 1.1216. Every 1% the euro falls costs us about $39,218.

---

## B · Hedge Outcomes

All figures are USD at settlement, from the live Nov 30 workbook. An independent LLM run matched them to within $0.81, and my hand calculations matched to the cent.

- **Unhedged:** $3,725,748 to $4,117,932 across a ±5% move. Doing nothing leaves the full exposure in place: the range is $392,184 wide.
- **Forward at the bank's quote (1.1756):** $4,232,160, the highest result in the grid. But it's only as good as the quote (see D).
- **Money market:** $3,965,002. This is what a fairly priced forward pays, because it is built from the same spot and interest rates. It needs a €3,522,358 euro loan.
- **Purchased put (strike 1.0894):** a floor of $3,838,515 at or below spot, rising to $4,034,607 at +5%. The floor is $83,325 (2.1%) below today's value: that's the premium.
- **Purchased call:** not a hedge for a receivable. It pays only when the euro rises, which already helps us. At −5% it's the worst result in the grid ($3,585,882). Excluded.

---

## C · Sensitivity Interpretation

**If the euro weakens,** the fixed strategies win: the forward and money market don't move, and the put stops at its floor. The put's floor is $126,487 below the money market. That is the price of keeping the upside.

**If the euro strengthens,** the ranking reverses. Unhedged captures everything. The put follows unhedged, $83,325 behind. The money market stays at $3,965,002. The put overtakes a fairly priced forward once the euro reaches **1.124535 (+3.22%)**. It overtakes the bank's 1.1756 quote only above **1.198746 (+10.04%)**.

The choice is between certainty at a fair rate ($3,965,002) and a slightly lower floor ($3,838,515) with participation in a recovery. After a 2.9% fall in the euro since Nov 2, a recovery is a real possibility, and the put lets us keep it.

---

## D · Recommendation

**Buy the EUR put at 1.0894 on €3.6 million.**

**The bank's quote and the CIP forward don't agree.** From Nov 30 spot and 273-day government rates, the CIP-implied forward is **1.101389**. The bank's 1.1756 is **0.074211 per euro higher, worth $267,158** on our receivable. I think the quote is stale. It was set on Oct 18 as an indicative rate and never moved, while the euro fell from 1.1216 to 1.0894. Even on Nov 2 it was already about 3.6% above that day's CIP forward of 1.134201. A bank won't let us lock in a rate that beats the money market by $267,158 without someone taking a guaranteed loss, so the forward's apparent lead is unlikely to hold up.

**The gap is the reason for the put.** If the bank honors 1.1756, the forward wins up to a 10% rally and we should take it. A forward requoted near fair value, about 1.1014, pays $3,965,002. Against that, the put costs $126,487 of downside and keeps every dollar of a euro recovery above +3.22%. I would rather pay that than give up the upside.

---

## E · Executive Justification

- **Cash-flow stability:** the worst case is fixed at $3,838,515 no matter how far the euro falls.
- **Budget certainty:** budget on the $3,838,515 floor. Anything above it is upside.
- **Liquidity:** one $80,640 premium today. No euro loan, no forward credit line, and no collateral calls.
- **Optionality:** we keep the euro's upside above the strike, less the premium. The forward and money market give it up completely.
- **Premium cost:** $83,325 at settlement, about 2.1% of the receivable's value. I treat it as acceptable insurance: a known, fixed cost for a floor plus upside. It's paid even if the option expires unused.

---

## Limitations & Next Steps

- **Premiums are scenario assumptions,** not live option quotes. Before buying, get a dealer quote for a 273-day EUR put at 1.0894. If it's well above $0.0224 per euro, rerun the floor.
- **Ask the bank to requote the forward.** If it confirms 1.1756 in writing as tradeable, switch to the forward; at that rate it beats the put up to +10.04%.
- **Rate conventions:** the T-bill rate is on a discount basis and the ECB rate is continuously compounded, while the model treats both as ACT/360 simple interest. Converting them moves the quote gap by about $4,600; it doesn't change the recommendation.
- **Excluded:** bank fees, spreads, taxes, and counterparty risk.

---

## References

- European Central Bank. (2026, November 30). [Euro foreign exchange reference rates](https://data-api.ecb.europa.eu/service/data/EXR/D.USD.EUR.SP00.A).
- European Central Bank. (2026, November 30). [Euro area AAA government yield curve, 9-month spot rate](https://data-api.ecb.europa.eu/service/data/YC/B.U2.EUR.4F.G_N_A.SV_C_YM.SR_9M).
- Federal Reserve Bank of St. Louis. (2026, November 30). [6-month](https://fred.stlouisfed.org/series/DTB6) and [1-year](https://fred.stlouisfed.org/series/DTB1YR) Treasury bill rates.
- Cancimilla, N. (2026). [Market data memo](../../data/2026-12-01-film-rights-market-data-memo.md), [validation analysis](../../analysis/2026-12-01-film-rights-validation-analysis.md), and [workbook](../../capabilities/fx-hedging/model.xlsx).
- Stauffer, A. (2026). [Stage 5: Validate & decision memo](https://adamwstauffer.github.io/ai-lms/fx-hedging-stage5.html).
