# Airport Baggage Handling: a Discrete-Event Simulation in Arena

MSc Business Analytics coursework (Heuristics and Simulation, University of Bath, 2026).
Author: **Ela Zribi** · [Portfolio](https://elazribi.netlify.app)

## The question

Where does an airport's baggage handling system get stuck, and what is the cheapest change that unblocks it?

I built a discrete-event simulation of the whole bag journey in **Arena** and used it to find the bottleneck and test staffing alternatives before any real money is spent.

![Baseline: where bags queue](figures/bottleneck_baseline.jpeg)

## Headline findings

- **One stage is the bottleneck: Zone C sorting.** Its single worker runs at **94.8% utilisation**, and bags wait **37.3 minutes** on average there (±3.4 min, 95% CI). Every other stage has negligible queues.
- **Adding a second Zone C worker fixes it.** Waiting time at Zone C falls by **84.6%**, from 37.3 to **5.8 minutes**, utilisation drops to 78.5%, and the average queue shrinks from 8.1 bags to 1.2. The difference from the baseline is statistically significant, and no new bottleneck appears downstream.
- **The next constraint is batch reconciliation** (about 13 minutes of waiting after the fix). Reducing the reconciliation batch size from 15 to 10 bags is proposed as the next change to test.

![After adding a second Zone C worker](figures/bottleneck_alternative1.jpeg)

![Zone C before and after](figures/zone_c_impact.png)

## The model

The simulation follows every bag from check-in to the aircraft:

1. **Security screening** (3 scanners)
2. **Manual inspection** for flagged bags (2 inspectors)
3. **Sorting** into Zones A, B and C (40/35/25 split). If a zone already has more than 8 bags waiting, the bag is **rerouted to the shortest queue**, using conditional logic on Arena's queue counts.
4. **Batch reconciliation** (batches of 15, with a timeout)
5. **Loading preparation** (3 handlers)
6. **Aircraft loading** (2 loading teams)

![Arena model](figures/arena_model_canvas.png)

**Fitting an input distribution.** The brief gave 280 observed loading-preparation times rather than a named distribution. I tested candidate distributions with a Kolmogorov–Smirnov test in Python; a **Normal(2.98, 0.97)** fit best (KS = 0.034, p = 0.88).

![Distribution fit](figures/distribution_fit.png)

**Experiment design.** Each configuration was run for **40 replications**, with 95% confidence intervals on every output. Each replication ends after 100 standard bags, because of the entity limit in Arena's student edition.

![Baseline queue waiting times](figures/queue_waits_baseline.png)

## Repository contents

```
airport-baggage-simulation/
├── model/airport_baggage_model.doe   # the Arena model (open in Arena 16.2 or later)
├── results/                          # Arena output for Alternative 1, summarised across 40 replications
│   ├── arena_alt1_tally_stats.csv            # waiting and total times per queue / entity
│   ├── arena_alt1_time_persistent_stats.csv  # utilisation and queue lengths
│   └── arena_alt1_output_stats.csv           # end-of-replication outputs
└── figures/                          # charts and diagrams from the report
```

## Limitations

- The 100-bag horizon is set by the student-edition entity limit, not by the system.
- Arrivals are exponential (memoryless), whereas real check-in arrivals bunch before cut-off times.
- The 40/35/25 zone split is fixed and does not follow a real flight schedule.

## Tools

Arena 16.2 (Rockwell Automation) · Python (pandas, SciPy, matplotlib) for distribution fitting and charts
