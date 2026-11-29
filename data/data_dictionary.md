# Data dictionary: `fraud_oracle.csv`

**Source:** [Vehicle Insurance Claim Fraud Detection (Kaggle)](https://www.kaggle.com/datasets/shivamb/vehicle-claim-fraud-detection),
originally distributed with the Oracle/Angoss KnowledgeSeeker software ([background](https://figshare.com/articles/dataset/fraud_oracle_csv/24994233?file=44033394)).
**Rows:** 15,420 claims (15,419 after removing one corrupt row) · **Columns:** 33 · **Years:** 1994-1996 · **Missing values:** none recorded as blank, but `Age == 0` is a hidden "unknown" code.
**Label:** `FraudFound_P` (1 = fraud found, 0 = not), 923 fraud cases = 5.99%.

Kaggle does not publish official definitions. The definitions below are our best interpretation from
the column names, value ranges, and insurance domain knowledge, and should be confirmed with the
challenge advisor when the official dictionary is added.

**"When known"** is the column that matters most for leakage (see [step 4](../docs/learning-journal/04-leakage-audit.md)):

- **Filing:** known when the claim is first reported (first notice of loss). Safe.
- **History:** describes the customer/policy before the accident. Safe.
- **Later:** likely recorded while the claim is investigated or processed. Leakage risk.
- **Unclear:** could be either; flagged.
- **n/a:** identifiers, label, or time index.

| # | Column | Type | Values (examples) | Definition (our interpretation) | When known | Decision |
|---|---|---|---|---|---|---|
| 1 | `Month` | categorical | Jan-Dec | Month the accident happened | Filing | keep |
| 2 | `WeekOfMonth` | integer 1-5 | 1, 3 | Week of the month the accident happened | Filing | keep |
| 3 | `DayOfWeek` | categorical | Monday-Sunday | Day of week of the accident | Filing | keep |
| 4 | `Make` | categorical (19) | Pontiac, Toyota, Honda, Accura | Vehicle manufacturer (spellings as in file, e.g. "Accura", "Porche") | Filing | keep (rare makes grouped) |
| 5 | `AccidentArea` | categorical | Urban, Rural | Where the accident happened | Filing | keep |
| 6 | `DayOfWeekClaimed` | categorical | Monday-Sunday, one "0" | Day of week the claim was filed | Filing | keep ("0" row removed) |
| 7 | `MonthClaimed` | categorical | Jan-Dec, one "0" | Month the claim was filed | Filing | keep ("0" row removed) |
| 8 | `WeekOfMonthClaimed` | integer 1-5 | 1, 4 | Week of the month the claim was filed | Filing | keep |
| 9 | `Sex` | categorical | Male, Female | Sex of the policy holder | History | keep, fairness check in model card |
| 10 | `MaritalStatus` | categorical | Married, Single, Divorced, Widow | Marital status of the policy holder | History | keep |
| 11 | `Age` | integer 0-80 | 21, 34 | Age of the driver/claimant. **0 = unknown** (320 rows) | Filing | keep, 0 recoded as missing + flag |
| 12 | `Fault` | categorical | Policy Holder, Third Party | Who was judged at fault for the accident | Unclear | keep, **flagged** (see D-005) |
| 13 | `PolicyType` | categorical (9) | Sedan - Collision | Vehicle category + coverage type combined | History | drop (redundant, D-006) |
| 14 | `VehicleCategory` | categorical | Sedan, Sport, Utility | Vehicle body type | History | keep |
| 15 | `VehiclePrice` | ordinal range | "20000 to 29000", "more than 69000" | Vehicle value bracket (USD) | History | keep, converted to number |
| 16 | `FraudFound_P` | binary | 0, 1 | **Label.** Fraud was found after investigation | Later | target |
| 17 | `PolicyNumber` | integer ID | 1-15420 | Policy/claim identifier; equals row order, which is sorted by year | n/a | drop (ID + hidden time index, D-004) |
| 18 | `RepNumber` | integer 1-16 | 12, 15 | ID of the insurance rep handling the claim | Filing | drop (employee ID, D-005) |
| 19 | `Deductible` | integer | 300, 400, 500, 700 | Policy deductible (USD) | History | keep |
| 20 | `DriverRating` | integer 1-4 | 1, 4 | Driver risk rating (meaning of scale unknown) | History | keep |
| 21 | `Days_Policy_Accident` | ordinal range | none, "1 to 7", "more than 30" | Days between policy start and accident | Filing | keep, converted to number |
| 22 | `Days_Policy_Claim` | ordinal range | "15 to 30", "more than 30" | Days between policy start and claim | Filing | keep, converted to number |
| 23 | `PastNumberOfClaims` | ordinal range | none, 1, "2 to 4", "more than 4" | Number of previous claims by the policy holder | History | keep, converted to number |
| 24 | `AgeOfVehicle` | ordinal range | new, "2 years", "more than 7" | Vehicle age | History | keep, converted to number |
| 25 | `AgeOfPolicyHolder` | ordinal range | "16 to 17", "31 to 35", "over 65" | Policy holder age bracket | History | keep, converted to number |
| 26 | `PoliceReportFiled` | binary | Yes, No | Whether a police report was filed | Later | drop (leakage, D-005) |
| 27 | `WitnessPresent` | binary | Yes, No | Whether a witness was present / identified | Later | drop (leakage, D-005) |
| 28 | `AgentType` | categorical | External, Internal | Whether the policy was sold by an external or internal agent | History | keep |
| 29 | `NumberOfSuppliments` | ordinal range | none, "1 to 2", "more than 5" | Number of supplements (additional amounts/amendments) added to the claim | Later | drop (leakage, D-005) |
| 30 | `AddressChange_Claim` | ordinal range | "no change", "under 6 months", "4 to 8 years" | Time between the policy holder's last address change and the claim | Unclear | drop (leakage risk, D-005) |
| 31 | `NumberOfCars` | ordinal range | "1 vehicle", "3 to 4" | Number of cars on the policy | History | keep, converted to number |
| 32 | `Year` | integer | 1994, 1995, 1996 | Year of the accident/claim | n/a | used only for the temporal split |
| 33 | `BasePolicy` | categorical | Collision, Liability, All Perils | Coverage type | History | keep |

## Data-quality notes

- The file begins with a UTF-8 byte-order mark; read it with `encoding="utf-8-sig"`.
- Row 1516 (`PolicyNumber` 1517) has `DayOfWeekClaimed = "0"`, `MonthClaimed = "0"`, and `Age = 0`, so it is removed.
- `Age == 0` in 320 rows, all with `AgeOfPolicyHolder = "16 to 17"`: treated as unknown, not as newborn drivers.
- `PolicyType` and `VehicleCategory` disagree for 4,987 rows: every "Sedan - Liability" policy has `VehicleCategory = "Sport"`. `BasePolicy` always matches the second half of `PolicyType`.
- Several numeric-looking columns are stored as text ranges ("more than 30"); step 7 converts them to ordered numbers.
