# Winning the Supply Side

**A Gartner B2B Buying Journey case study applied to Expedia and Booking.com's competition for independent-hotel and short-term-rental supply partners.**

*Michele — Marketing analyst in transition · Hospitality operations background · B2B SaaS builder*

Portfolio piece, independent analysis. Not affiliated with, commissioned by, or reviewed by Expedia Group or Booking Holdings.

## Contents

| File | What it is |
|---|---|
| [`Expedia_B2B_Buying_Journey.pptx`](./Expedia_B2B_Buying_Journey.pptx) | 13-slide deck applying Gartner's six non-linear B2B buying jobs to the Expedia/Booking.com supply-side competition |
| [`Expedia_Monte_Carlo_Analysis.ipynb`](./Expedia_Monte_Carlo_Analysis.ipynb) | Parameterized Monte Carlo simulation (20,000 trials, NumPy-vectorized) of the net financial impact of shifting booking mix from Booking.com to Expedia |
| Research essay | In progress — will be linked here once complete |

## The short version

An early draft of this case study claimed Expedia's hotel commission was clearly lower than Booking.com's. It wasn't — the two headline rates are close enough that a single point estimate on either side doesn't hold up. The notebook here treats every input (commission rate, Genius-discount stacking, booking volume and mix, payout timing) as a distribution rather than a fixed number, and reports a full range of outcomes instead of one misleading average.

**Headline result:** across 20,000 simulated scenarios, the median net annual benefit of shifting booking mix toward Expedia is **+$3,645**, with a P10–P90 range of **-$5,670 to +$20,649** and a **70.1% probability of net benefit**. The Genius-stacking-adjusted commission gap drives ~94% of that average benefit; cash-flow timing contributes the remaining ~6%.

All assumptions are adjustable at the top of the notebook — nothing is hard-coded to a specific property size or market. Open it, change any input, and re-run top to bottom.

## Running the notebook

```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook Expedia_Monte_Carlo_Analysis.ipynb
```
