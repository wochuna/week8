# Hackathon #2 Reflection

*Template — personalize names, exact hours, and specifics before submitting;
this is drafted around the Week 8 supply-chain-optimization deliverable so
the structure and content are ready to adapt.*

Our team split along the natural fault lines of the problem. One member
owned **forecasting** — building and validating the Prophet model, choosing
the external regressor, and running the train/test evaluation. A second
owned **optimization** — the safety-stock/reorder-point math, the stockout
simulation, and the PuLP distribution model. A third owned **presentation**
— turning results into the management narrative, the slide deck, and
anticipating leadership questions. We overlapped daily to keep the three
threads consistent rather than working in silos until the end.

The biggest analytical hurdle was **connecting forecast uncertainty to the
inventory decision** correctly — it's tempting to size safety stock off raw
demand variance, but that double-counts what the forecast already explains.
Settling on using the *forecast error distribution* instead took real
back-and-forth and a re-run of the evaluation step.

To keep the recommendation actionable, we anchored every result to a number
a non-technical stakeholder could act on — stock-out days avoided, dollars
of shipping cost saved — and paired each recommendation with an explicit
ROI estimate and a named assumption, rather than leaving the math to speak
for itself.
