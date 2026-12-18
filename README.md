# English Premier League (2023–24) Season Analysis

Statistical analysis and simulation of the **2023–24 English Premier League** season (20 clubs, 380 matches, August 11, 2023 – May 19, 2024). Final project for STAT 1341 – Sports Analytics.

> **Note on Standings & Deductions:** All point totals and performance evaluations reflect **pre-deduction on-pitch results** so team performance is evaluated on match play rather than financial point deductions (such as Everton and Nottingham Forest).

## Key Findings

* **Team Metrics & Points per Match:** Shots per 90 has the strongest positive relationship with points per match ($r = 0.87$, Adj. $R^2 = 0.75$), ahead of possession ($r = 0.80$, Adj. $R^2 = 0.61$). Tackles won per 90 shows a weak, non-significant negative correlation ($r = -0.27$, $p = 0.2565$).
* **Goal & Margin Distributions:** Home goals ($\lambda = 1.80$, $\chi^2$ $p = 0.6189$) and away goals ($\lambda = 1.48$, $\chi^2$ $p = 0.8657$) align with Poisson distributions and show weak correlation ($r = -0.22$). Signed Margin of Victory ($\text{Home} - \text{Away}$) averages $+0.32$ goals with a peak at $0$ (draws).
* **Pythagorean Expectation:** Using a fitted exponent of $k = 1.4774$, Pythagorean point percentages strongly correlate with actual point percentages ($r = 0.97$), highlighting clubs such as West Ham ($+0.0330$) and Brentford ($-0.1031$).
* **Poisson Ratings:** With Wolverhampton as the `0.0000` baseline, the home-field effect is $+0.1965$ ($p = 0.0006$), with Arsenal ($+1.3442$), Manchester City ($+1.2384$), and Liverpool ($+0.9549$) posting the highest combined ratings.
* **Elo Ratings:** Using $k = 18.30$ and home-field advantage $= 81.20$, preseason and postseason ratings correlate at $r = 0.88$, led by Manchester City ($1791.18$ final rating) and Arsenal ($+124.48$ rating change).
* **Monte Carlo Simulation (1,000 Runs):** Simulated mean points track actual points closely ($r = 0.96$) and project Manchester City as the top title contender ($82.11$ mean points, $59.7\%$ title probability), while contrasting over- and underperformers like Arsenal ($+13.73$) and Brentford ($-11.70$).
