# Titanic EDA: Summary of Findings (MAGIZH P)

Dataset: 891 passengers (seaborn `titanic`). Overall survival rate: **38.4%** (342 of 891).

1. **Sex:** Women survived at about **74%** compared with about **19%** for men.
2. **Ticket class:** Survival fell with class: first **63%**, second **47%**, third **24%**.
3. **Age:** Weak relationship (correlation -0.06). Children (12 and under) survived at about **58%**, adults (19-40) **36%**, seniors (60+) **23%**.

## Cleaning decisions
- `age` (177 missing, ~20%): filled with the median age of the same class and sex, which keeps every row and resists outliers.
- `deck` (~77% missing): dropped, because filling it would mostly be invented data.
- `embarked` / `embark_town` (2 missing): filled with the most common port.
- Duplicates (118 rows): kept. There is no passenger ID, so identical rows are likely different people (e.g. families). Dropping them leaves the sex result essentially unchanged.

## Caveats
These are associations, not proof of cause. About 20% of ages are estimates, and some age bands (e.g. seniors) are small.
