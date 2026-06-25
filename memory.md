# memory.md — Sourced Reference Ledger

This file is the repository's **single source of truth** for recurring
constants, conversion factors, prices, and material properties used across Green
Hydrogen and Green Ammonia studies. See [`CLAUDE.md`](./CLAUDE.md) for the
operating rules.

---

## How to use this file

- **Read before calculating.** Pull reusable values from here rather than
  re-deriving or recalling them.
- **Every entry must carry a source and a basis.** No value is added to this
  file without a citation. A value with no source is not yet a fact.
- **When you source a new reusable value, record it here** with its value, unit,
  basis, source, and retrieval date.
- **Mark anything not yet sourced as `[TO BE SOURCED]`.** Do not fill a cell with
  a guessed or remembered number — leave the placeholder until a citation exists.
- **State the basis precisely.** For energy values, specify **LHV or HHV**. For
  gas volumes, specify reference conditions (Nm³ vs Sm³). For prices, specify
  currency, year, and (real vs nominal). For properties, specify temperature/
  pressure.
- **Keep the chain auditable.** If a value is derived from others, note the
  derivation and the source values it depends on.

### Entry format

Each table row uses these columns:

| Quantity | Value | Unit | Basis / conditions | Source | Retrieved |
|----------|-------|------|--------------------|--------|-----------|
| _Example: HHV of hydrogen_ | `[TO BE SOURCED]` | MJ/kg | HHV, 25 °C, 1 atm | — | — |

> The example row above is a **format illustration only** — it intentionally
> carries no number. Replace placeholders with sourced values before use.

---

## 1. Physical constants & material properties

Hydrogen (H₂), ammonia (NH₃), and reference hydrocarbons (e.g. Brent crude).
Density, molar mass, boiling point, etc. — each with conditions.

| Quantity | Value | Unit | Basis / conditions | Source | Retrieved |
|----------|-------|------|--------------------|--------|-----------|
| _Add sourced entries below_ | `[TO BE SOURCED]` | | | | |

---

## 2. Energy / calorific values (LHV & HHV)

Calorific values for H₂, NH₃, natural gas/LNG, and reference crudes. **Always
record whether LHV or HHV.**

| Quantity | Value | Unit | Basis (LHV/HHV, conditions) | Source | Retrieved |
|----------|-------|------|------------------------------|--------|-----------|
| _Add sourced entries below_ | `[TO BE SOURCED]` | | | | |

---

## 3. Unit conversion factors

Volume↔mass↔energy conversions (e.g. bbl↔MT, MMBtu↔GJ, Nm³↔kg). Record the
basis and source for each; many vary by grade/conditions.

| Quantity | Value | Unit | Basis / conditions | Source | Retrieved |
|----------|-------|------|--------------------|--------|-----------|
| _Add sourced entries below_ | `[TO BE SOURCED]` | | | | |

---

## 4. Economic / price references

Reference prices and indices (electricity, natural gas, ammonia, crude, carbon).
Record currency, year, real/nominal, geography, and assessment date.

| Quantity | Value | Unit | Basis (currency-year, geography) | Source | Retrieved |
|----------|-------|------|-----------------------------------|--------|-----------|
| _Add sourced entries below_ | `[TO BE SOURCED]` | | | | |

---

## 5. Process efficiencies & technical benchmarks

Electrolyser efficiencies/specific energy, Haber–Bosch energy intensity,
cracking/regas losses, capacity factors, etc. Note technology vintage and
conditions.

| Quantity | Value | Unit | Basis / conditions | Source | Retrieved |
|----------|-------|------|--------------------|--------|-----------|
| _Add sourced entries below_ | `[TO BE SOURCED]` | | | | |

---

## 6. Emissions factors

CO₂ intensities and emissions factors (grid, fuels, processes). Note scope and
methodology.

| Quantity | Value | Unit | Basis / scope | Source | Retrieved |
|----------|-------|------|---------------|--------|-----------|
| _Add sourced entries below_ | `[TO BE SOURCED]` | | | | |

---

_No value belongs in this file without a citation. When in doubt, leave the
`[TO BE SOURCED]` placeholder._
