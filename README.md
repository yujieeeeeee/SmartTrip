<img src="media/logo.png" alt="SmartTrip mascot" width="120">

# SmartTrip

A travel assistant that lives in LINE. It plans a multi-day trip through chat, then watches the itinerary. When rain or a closure affects a stop, it suggests replacements that fit the rest of the day, and the traveler decides whether to switch.

**[Watch the 30-second demo and read the full introduction (Traditional Chinese)](https://yujieeeeeee.github.io/SmartTrip/)**

![A rainy forecast for a park leads to an indoor museum replacement in the same time slot](media/replan.gif)

The recording shows the working LINE prototype with a simulated rain forecast.

| Plan in chat | See the timeline | Get an alert | Compare replacements |
| --- | --- | --- | --- |
| ![Finished two-day Taichung trip in LINE](media/1-plan.jpg) | ![Timeline with stops, meals and driving time](media/2-timeline.jpg) | ![Weather alert for an outdoor stop](media/3-alert.jpg) | ![Suggested museum with the checks it passed](media/4-alternatives.jpg) |

## Architecture

```mermaid
flowchart TB
  subgraph D[Data]
    G[Google Maps Platform]
    T[TDX tourism data]
    W[CWA weather forecast]
  end
  subgraph B[Python and Flask backend]
    P["Trip planner<br/>retrieval, GPT-4o mini, rule checks"]
    M["Monitor<br/>scheduled weather and closure checks"]
    R["Replacement engine<br/>retrieve, check, rank"]
    S[(SQLite)]
  end
  subgraph U[Traveler]
    L[LINE chat]
    I[LIFF itinerary page]
    A[LIFF adjustment page]
  end
  D --> P
  D --> M
  L --> P
  P --> S
  S --> I
  S --> M
  M --> R
  R -->|alert| L
  R --> A
  A -->|switch or keep| S
```

## How a replacement is chosen

1. **Retrieve.** Multilingual sentence embeddings find the 50 closest places in the same city from an index of 6,440.
2. **Check.** Each place is checked for city, opening status, indoor or outdoor context, detour time, distance and duplication. A known failure removes it. Missing information is marked as unknown.
3. **Rank.** A fixed score combines preference, context, distance, schedule, quality and opening time.
4. **Ask.** The traveler sees up to three options with reasons, and can keep the original stop. If nothing passes, SmartTrip suggests nothing.

Generative AI helps write the initial itinerary. It does not choose replacements, so the same situation always gives the same ranking.

## Results

Measured on 31 held-out offline driving scenarios:

| | Retrieval only | With checks and ranking |
| --- | --- | --- |
| Scenarios with a valid replacement | 22 of 31 | 29 of 31 |
| Scenarios where every condition is confirmed | 6 of 31 | 9 of 31 |

"Valid" means no known failure. Opening status was known for only 9 of the 30 places suggested, which explains the gap between the two rows.

In a blinded comparison with 20 participants and 600 judgments, places ordered by similarity were chosen as the better preference match 266 times, against 128 for the ranking score and 206 ties. Participants judged the score's choices to fit the situation more often. Overall suitability showed no clear difference. Adding similarity to the score is the next step.

The median offline selection took 33.5 ms on a laptop, excluding the first model load. An earlier prototype scored 82.5 on the System Usability Scale with 20 university students.

## Papers and recognition

- Y.-J. Huang, T.-H. Chang, E.-X. Jian, and S. J. H. Yang, "A Constraint-Aware Framework for Real-Time Travel Itinerary Replanning: Automated Gains and Human-Perceived Trade-offs," IEEE ICCE 2027, accepted.
- Y.-J. Huang and T.-H. Chang, "Design, Implementation, and User Evaluation of an Intelligent Travel Real-Time Itinerary Adjustment System Based on Generative Artificial Intelligence," IEEE ICCE-Taiwan 2026, pp. 887–888. [doi:10.1109/ICCE-Taiwan71481.2026.11652503](https://doi.org/10.1109/ICCE-Taiwan71481.2026.11652503)
- Supported by the NSTC College Student Research Project 114-2813-C-992-025-H.
- 創新優選獎 (Innovation Excellence Award), NTU entrepreneurship competition (臺大創業競賽), 2026.

## Status

SmartTrip is a research prototype and is not open to the public. This repository contains the introduction only; the source code is private. Walking and public transport, live service data, and use on real trips still need to be evaluated.
