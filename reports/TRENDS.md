# Price trends

Built from every price the tracker has saved (`data/observations.csv`) plus Google's own daily history for each tracked trip (`data/source_history.csv`). Prices are round trip, in ILS. The charts grow every day the job runs.

## All cities

Each day, the lowest price among the trips being tracked for that city. Jumps can happen when the tracker switches to a new watch date.

![cheapest per city](trends/cities.svg)

## Each trip over time

One line per departure date. A line that climbs means that trip got more expensive the longer you waited.

### Amsterdam

![Amsterdam trips](trends/AMS.svg)

### Barcelona

![Barcelona trips](trends/BCN.svg)

### Rome

![Rome trips](trends/FCO.svg)

### Brussels

![Brussels trips](trends/BRU.svg)

## Price vs. time before departure

Every trip's price divided by its own lowest price (= 100), grouped by weeks before departure. Read left to right: further out on the left, departure on the right. Where the line turns up is when waiting starts to cost you. This is the curve the buy-timing algorithm learns from.

![lead time](trends/lead-time.svg)

## Latest checks

| City | Departure | Return | Price | Checked |
|---|---|---|---:|---|
| Amsterdam | 2026-12-31 | 2027-01-04 | 1,258 ILS | 2026-11-26 |
| Amsterdam | 2027-01-07 | 2027-01-11 | 1,176 ILS | 2026-12-03 |
| Amsterdam | 2027-01-14 | 2027-01-18 | 1,065 ILS | 2026-12-10 |
| Amsterdam | 2027-01-21 | 2027-01-25 | 1,205 ILS | 2026-12-17 |
| Amsterdam | 2027-01-28 | 2027-02-01 | 1,073 ILS | 2026-12-24 |
| Amsterdam | 2027-02-04 | 2027-02-08 | 1,159 ILS | 2026-12-26 |
| Amsterdam | 2027-02-11 | 2027-02-15 | 1,074 ILS | 2026-11-19 |
| Amsterdam | 2027-02-18 | 2027-02-22 | 1,017 ILS | 2026-11-26 |
| Amsterdam | 2027-02-25 | 2027-03-01 | 1,056 ILS | 2026-12-03 |
| Amsterdam | 2027-03-04 | 2027-03-08 | 1,065 ILS | 2026-12-10 |
| Amsterdam | 2027-03-11 | 2027-03-15 | 1,080 ILS | 2026-12-16 |
| Amsterdam | 2027-03-18 | 2027-03-22 | 1,059 ILS | 2026-12-24 |
| Amsterdam | 2027-03-25 | 2027-03-29 | 1,141 ILS | 2026-12-26 |
| Barcelona | 2026-12-31 | 2027-01-04 | 989 ILS | 2026-11-26 |
| Barcelona | 2027-01-07 | 2027-01-11 | 1,074 ILS | 2026-12-03 |
| Barcelona | 2027-01-14 | 2027-01-18 | 1,038 ILS | 2026-12-10 |
| Barcelona | 2027-01-21 | 2027-01-25 | 1,028 ILS | 2026-12-16 |
| Barcelona | 2027-01-28 | 2027-02-01 | 1,151 ILS | 2026-12-24 |
| Barcelona | 2027-02-04 | 2027-02-08 | 1,047 ILS | 2026-12-26 |
| Barcelona | 2027-02-11 | 2027-02-15 | 1,083 ILS | 2026-11-19 |
| Barcelona | 2027-02-18 | 2027-02-22 | 877 ILS | 2026-11-26 |
| Barcelona | 2027-02-25 | 2027-03-01 | 1,153 ILS | 2026-12-03 |
| Barcelona | 2027-03-04 | 2027-03-08 | 1,120 ILS | 2026-12-10 |
| Barcelona | 2027-03-11 | 2027-03-15 | 1,225 ILS | 2026-12-16 |
| Barcelona | 2027-03-18 | 2027-03-22 | 1,037 ILS | 2026-12-24 |
| Barcelona | 2027-03-25 | 2027-03-29 | 1,269 ILS | 2026-12-26 |
| Brussels | 2026-12-31 | 2027-01-04 | 1,259 ILS | 2026-11-26 |
| Brussels | 2027-01-07 | 2027-01-11 | 1,005 ILS | 2026-12-03 |
| Brussels | 2027-01-14 | 2027-01-18 | 915 ILS | 2026-12-10 |
| Brussels | 2027-01-21 | 2027-01-25 | 924 ILS | 2026-12-17 |
| Brussels | 2027-01-28 | 2027-02-01 | 949 ILS | 2026-12-24 |
| Brussels | 2027-02-04 | 2027-02-08 | 941 ILS | 2026-12-26 |
| Brussels | 2027-02-11 | 2027-02-15 | 883 ILS | 2026-11-19 |
| Brussels | 2027-02-18 | 2027-02-22 | 859 ILS | 2026-11-26 |
| Brussels | 2027-02-25 | 2027-03-01 | 943 ILS | 2026-12-03 |
| Brussels | 2027-03-04 | 2027-03-08 | 952 ILS | 2026-12-10 |
| Brussels | 2027-03-11 | 2027-03-15 | 882 ILS | 2026-12-16 |
| Brussels | 2027-03-18 | 2027-03-22 | 937 ILS | 2026-12-24 |
| Brussels | 2027-03-25 | 2027-03-29 | 981 ILS | 2026-12-26 |
| Rome | 2026-12-31 | 2027-01-04 | 461 ILS | 2026-11-26 |
| Rome | 2027-01-07 | 2027-01-11 | 425 ILS | 2026-12-03 |
| Rome | 2027-01-14 | 2027-01-18 | 361 ILS | 2026-12-10 |
| Rome | 2027-01-21 | 2027-01-25 | 409 ILS | 2026-12-16 |
| Rome | 2027-01-28 | 2027-02-01 | 363 ILS | 2026-12-24 |
| Rome | 2027-02-04 | 2027-02-08 | 396 ILS | 2026-12-26 |
| Rome | 2027-02-11 | 2027-02-15 | 405 ILS | 2026-11-19 |
| Rome | 2027-02-18 | 2027-02-22 | 424 ILS | 2026-11-26 |
| Rome | 2027-02-25 | 2027-03-01 | 432 ILS | 2026-12-03 |
| Rome | 2027-03-04 | 2027-03-08 | 361 ILS | 2026-12-10 |
| Rome | 2027-03-11 | 2027-03-15 | 406 ILS | 2026-12-16 |
| Rome | 2027-03-18 | 2027-03-22 | 502 ILS | 2026-12-24 |
| Rome | 2027-03-25 | 2027-03-29 | 467 ILS | 2026-12-26 |
