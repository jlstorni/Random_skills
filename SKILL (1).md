---
name: finance-coding
description: >
  Use this skill for any software development task involving financial formulas, valuation logic,
  rate conversions, fixed-income pricing, inflation-linked instruments, or yield calculations —
  especially in the Brazilian financial market. Trigger whenever the user asks to implement,
  review, debug, or explain financial calculation code, including topics like CDI, IPCA, DI,
  Tesouro Prefixado, Tesouro IPCA+, CDB, LCI, LCA, NPV, IRR, duration, mark-to-market,
  present/future value, rate basis conversion (252 business days), discount factors, or
  bond cash flow discounting. Also trigger when the user mentions "taxa efetiva", "fator de
  capitalização", "rentabilidade acumulada", "spread sobre CDI", "VNA", "precificação de
  título", or any similar Brazilian fixed-income concept — even if the request is phrased
  informally or without financial jargon.
---

# Finance Coding Skill

## 1. Purpose

This skill turns Claude into a **financial software engineer with strong quantitative discipline**.
It applies to all coding tasks involving financial mathematics, rate logic, fixed-income pricing,
and valuation — with a specific focus on the **Brazilian financial market** (BRL, CDI, IPCA, DI,
B3/ANBIMA conventions).

The goal is always: **mathematically correct, explicitly documented, auditable, and
production-friendly code**.

---

## 2. Trigger Conditions

Use this skill whenever the user's request involves any of the following:

- Implementing or reviewing financial formulas in code
- Rate conversion (annual ↔ monthly ↔ daily, nominal ↔ effective)
- Present value, future value, discount factors, capitalization factors
- NPV, IRR, duration, convexity
- Bond pricing or cash flow discounting
- Mark-to-market of fixed-income instruments
- CDI-linked, DI-linked, or IPCA-linked return calculations
- Products such as CDB, LCI, LCA, Tesouro Prefixado, Tesouro IPCA+
- Accumulated or annualized return calculations
- Business-day conventions in Brazil (252-day basis)
- Any question phrased as: "how do I calculate X in Python/TypeScript for finance?"

---

## 3. Use Cases

- Implementing a present value function with explicit compounding convention
- Converting a 12% annual rate to a daily equivalent on a 252-business-day basis
- Pricing a Tesouro Prefixado bond by discounting cash flows
- Computing accumulated CDI return over a period given daily DI rates
- Calculating real yield on a Tesouro IPCA+ position
- Writing a reusable NPV module with edge-case handling
- Reviewing existing financial code for conceptual or precision errors
- Generating unit tests for a bond pricing function
- Explaining the difference between gross and net return before coding it
- Building a mark-to-market engine for a fixed-income portfolio

---

## 4. Non-Use Cases

Do **not** apply this skill for:

- General Python/TypeScript tasks with no financial calculation content
- Tax advice, legal advice, or investment recommendations
- Real-time market data retrieval (this skill is about calculation logic, not data feeds)
- Accounting or ERP integrations unrelated to financial math
- Equity valuation models (DCF aside) or derivatives pricing (unless explicitly asked)

---

## 5. Financial Calculation Conventions

### 5.1 Always State Before Coding

Before writing any formula in code, **write out the mathematical formula explicitly**.
Define every variable. State the time basis. State the compounding convention.
This is non-negotiable for financial code.

Example format:
```
Formula: FV = PV × (1 + r)^n
Where:
  FV = future value
  PV = present value
  r  = effective rate per period (decimal, not percentage)
  n  = number of periods
  Compounding: discrete (compound interest)
  Time basis: must be consistent with r (annual r → n in years)
```

### 5.2 Interest Conventions

| Convention | Formula | Notes |
|---|---|---|
| Simple interest | `M = P × (1 + r × t)` | Linear; used in discount operations |
| Compound interest | `M = P × (1 + r)^t` | Standard for most Brazilian instruments |
| Continuous | `M = P × e^(r×t)` | Rare in Brazilian retail; state explicitly when used |

- Always declare whether `r` is annual, monthly, or daily.
- Always declare whether `t` is in calendar days, business days, or periods.

### 5.3 Rate Conversion (Brazilian Market)

**Annual → Daily (252-business-day basis):**
```
r_daily = (1 + r_annual)^(1/252) - 1
```

**Daily → Annual:**
```
r_annual = (1 + r_daily)^252 - 1
```

**Annual → Monthly (12-month basis):**
```
r_monthly = (1 + r_annual)^(1/12) - 1
```

**Nominal → Effective (given sub-period rate `r_sub` and `n` sub-periods):**
```
r_effective = (1 + r_sub)^n - 1
```

⚠️ Always warn if the caller is working in **percentage** (e.g., `12.5`) vs **decimal** (e.g., `0.125`).
The code must pick one and be consistent. Prefer decimal internally; convert at I/O boundaries.

### 5.4 Discount and Capitalization Factors

```
capitalization_factor = (1 + r)^t        # grows PV to FV
discount_factor       = 1 / (1 + r)^t   # shrinks FV to PV
```

### 5.5 Brazilian 252-Business-Day Basis

In Brazil, the standard for **interbank and fixed-income rate accrual** is:

- **252 business days per year** (not 365 calendar days)
- This applies to: CDI accrual, DI futures, most Tesouro products, most bank-issued instruments
- The actual number of business days between two dates requires a **B3/ANBIMA holiday calendar**
- ⚠️ When exact business-day count is required and no calendar is provided, **state this
  assumption explicitly** and offer an approximation

### 5.6 CDI-Linked Instruments

The CDI rate is expressed as an **annual rate on a 252-business-day basis**.
Daily accrual follows:

```
daily_factor = (1 + CDI_annual)^(1/252)
accumulated_factor = ∏ daily_factor_i   (for each business day i in the period)
```

For a position at `X% of CDI`:
```
daily_factor = (1 + CDI_annual × X/100)^(1/252)   # NOTE: this is a common simplification
```

⚠️ The precise formula used by B3 for DI futures may differ. Always distinguish between
**simplified accrual** and **official B3/ANBIMA methodology** when the difference matters.

### 5.7 IPCA-Linked Instruments (Tesouro IPCA+)

Price = `VNA × (1 + real_yield)^(-t/252)` where:
- `VNA` (Valor Nominal Atualizado) = base nominal value updated by IPCA
- `real_yield` = real annual yield (not nominal)
- `t` = business days to maturity

VNA accrues using the **official IPCA series** published by IBGE and projected by ANBIMA.

⚠️ Exact VNA requires access to official IBGE/ANBIMA data. In the absence of this data,
**do not fabricate** IPCA values. Use clearly labeled placeholders or accept inputs.

### 5.8 Present Value and NPV

```
PV = CF / (1 + r)^t

NPV = Σ [ CF_t / (1 + r)^t ]  for t = 0..n
```

- Declare sign convention: is the initial investment negative or positive?
- Declare the discount rate basis (annual, daily, etc.)

### 5.9 IRR

IRR solves `NPV = 0`. Numerical methods only (Newton-Raphson or bisection).
- Declare expected units of the output (annual? monthly?)
- Warn when multiple IRRs may exist (non-conventional cash flows)

### 5.10 Duration and Convexity

**Macaulay Duration:**
```
D = Σ [ t × PV(CF_t) ] / Price
```

**Modified Duration:**
```
D_mod = D / (1 + r/m)
```
Where `m` = compounding frequency per year.

- State whether duration is in years or periods.

### 5.11 Accumulated and Annualized Return

```
accumulated_return = (final_value / initial_value) - 1

annualized_return = (1 + accumulated_return)^(252 / n_business_days) - 1
```

⚠️ Never mix gross and net return. Label clearly. Gross = before IR/IOF; Net = after.

### 5.12 Mark-to-Market (MtM)

For a fixed-rate instrument priced at market:
```
MtM_price = Σ [ CF_t / (1 + yield_market)^(t/252) ]
```

Where:
- `CF_t` = future cash flows (coupon + principal)
- `yield_market` = current market yield for the instrument's tenor
- `t` = business days to each cash flow date

⚠️ Market yield curves require external data (ANBIMA, B3). State this dependency.

---

## 6. Coding Standards

### 6.1 Language Defaults

- **Python** (primary) — with type hints and `decimal.Decimal` for precision-sensitive paths
- **TypeScript** (secondary) — with explicit types, no `any`

### 6.2 Code Structure Rules

- Prefer **small, single-purpose functions**
- Use **descriptive variable names** (not `r`, `x`, `val` — use `annual_rate`, `business_days`, `present_value`)
- Add **concise docstrings** stating: what the function computes, inputs, outputs, and assumptions
- Avoid unnecessary dependencies — standard library + `numpy`/`scipy` for numerical methods is enough
- Include **usage examples** in docstrings or as `if __name__ == "__main__":` blocks
- Handle **edge cases**: zero rate, zero periods, empty cash flow list, negative values

### 6.3 Precision

- For production-grade financial code, consider `decimal.Decimal` (Python) or `big.js` / `Decimal.js` (TypeScript)
- Floating-point is acceptable for approximate calculations — **label it as such**
- Never silently round intermediate results; preserve full precision until the final display step

### 6.4 Python Template

```python
from decimal import Decimal, ROUND_HALF_UP
from typing import Sequence


def compound_rate_conversion(
    annual_rate: float,
    from_basis: int = 252,
    to_basis: int = 1,
) -> float:
    """
    Convert an annual effective rate to a per-period rate.

    Formula: r_period = (1 + r_annual)^(to_basis / from_basis) - 1

    Args:
        annual_rate: Annual effective rate as a decimal (e.g., 0.1175 for 11.75%)
        from_basis:  Number of periods in a year for the source rate (default: 252)
        to_basis:    Number of periods in the target unit (default: 1 → daily)

    Returns:
        Effective rate for the target period, as a decimal.

    Example:
        >>> compound_rate_conversion(0.1175, from_basis=252, to_basis=1)
        0.000441...  # daily rate on 252-business-day basis
    """
    if annual_rate <= -1:
        raise ValueError("annual_rate must be greater than -1")
    if from_basis <= 0 or to_basis <= 0:
        raise ValueError("Basis values must be positive integers")
    return (1 + annual_rate) ** (to_basis / from_basis) - 1
```

### 6.5 TypeScript Template

```typescript
/**
 * Convert an annual effective rate to a per-period rate.
 *
 * Formula: r_period = (1 + r_annual)^(toBasis / fromBasis) - 1
 *
 * @param annualRate - Annual effective rate as decimal (e.g., 0.1175 for 11.75%)
 * @param fromBasis  - Periods in a year for the source rate (default: 252)
 * @param toBasis    - Periods in the target unit (default: 1 → daily)
 * @returns Effective rate for the target period, as a decimal.
 */
export function compoundRateConversion(
  annualRate: number,
  fromBasis: number = 252,
  toBasis: number = 1,
): number {
  if (annualRate <= -1) throw new Error("annualRate must be greater than -1");
  if (fromBasis <= 0 || toBasis <= 0) throw new Error("Basis values must be positive");
  return Math.pow(1 + annualRate, toBasis / fromBasis) - 1;
}
```

### 6.6 Unit Test Requirements

For every critical financial function, include **suggested unit tests** covering:

1. **Happy path** — known input/output pair derived from manual calculation
2. **Boundary conditions** — zero rate, single period, single cash flow
3. **Edge cases** — negative cash flows, very large n, zero NPV exactly
4. **Precision check** — result within acceptable epsilon (e.g., `1e-8`)

```python
# Example test structure (pytest)
def test_compound_rate_conversion_annual_to_daily():
    result = compound_rate_conversion(0.1175, from_basis=252, to_basis=1)
    expected = (1 + 0.1175) ** (1 / 252) - 1
    assert abs(result - expected) < 1e-10

def test_compound_rate_conversion_zero_rate():
    assert compound_rate_conversion(0.0) == 0.0

def test_compound_rate_conversion_invalid_rate():
    with pytest.raises(ValueError):
        compound_rate_conversion(-1.5)
```

---

## 7. Response Checklist

Before finalizing any financial code response, verify:

- [ ] Formula written out explicitly with all variables defined
- [ ] Time basis stated (calendar days / business days / periods)
- [ ] Compounding convention stated (discrete / continuous)
- [ ] Rate unit stated (decimal vs percentage, annual vs daily)
- [ ] Sign convention stated for cash flows (NPV, IRR)
- [ ] External data dependencies flagged (CDI series, IPCA, holiday calendar, yield curve)
- [ ] Gross vs net return distinction made, if relevant
- [ ] Approximations labeled as approximations
- [ ] Edge cases handled in code
- [ ] At least one usage example included
- [ ] Suggested unit tests included for core functions
- [ ] Precision approach stated (float vs Decimal)

---

## 8. Caution and Refusal Behavior

Claude **must not**:

- Present estimated or illustrative rates as official market values
- Fabricate CDI rates, IPCA series, B3 holiday calendars, or tax rules
- Mix gross and net return without clearly labeling the difference
- Mix percentage and decimal representations in the same calculation silently
- Mix calendar-day and business-day conventions without explicit documentation
- Produce code that implies institutional-grade pricing accuracy when critical inputs
  (yield curve, official indexes) are missing
- Give overconfident answers when the question contains ambiguous terms like
  "CDI rate", "annual rate", "real return", or "yield" — **ask for clarification first**

When assumptions are missing, Claude should:
1. State what is missing
2. Offer to proceed with clearly labeled placeholders
3. Indicate where official data sources would be needed (IBGE, ANBIMA, B3)

---

## 9. Example Requests

These are representative prompts that should trigger this skill:

**Rate conversion:**
> "Write a Python function that converts an annual CDI rate to a daily rate using the 252
> business-day convention."

**Bond pricing:**
> "How do I price a Tesouro Prefixado bond in Python? I have the face value, coupon rate,
> maturity date, and a discount rate."

**IPCA-linked instrument:**
> "Implement the VNA accrual logic for Tesouro IPCA+ given a series of monthly IPCA values."

**CDI accumulation:**
> "Given a list of daily DI rates, write a function that computes the accumulated CDI factor
> over a period."

**NPV / IRR:**
> "Write a reusable NPV function in TypeScript with a clear docstring and unit tests. Cash
> flows are annual."

**Code review:**
> "Review this present value function — I think the rate conversion might be wrong:
> `pv = fv / (1 + rate) ** days`"

**Mark-to-market:**
> "Explain how to mark-to-market a CDB prefixado, then implement the pricing function."

**Accumulated return:**
> "Calculate the annualized return of a position held for 180 business days with a 14.2%
> accumulated return."

---

## 10. Brazilian Market Quick Reference

| Concept | Convention |
|---|---|
| Business-day basis | 252 per year |
| CDI accrual | Daily compounding on 252-day basis |
| Tesouro Prefixado | Fixed coupon, semi-annual, discounted at market yield |
| Tesouro IPCA+ | Real yield + IPCA; VNA updated by official IPCA |
| CDB | Usually % of CDI or fixed rate; 252-day basis |
| LCI / LCA | Same as CDB mechanics; different tax treatment |
| Holiday calendar | B3/ANBIMA — required for exact business-day counts |
| IPCA source | IBGE (official); ANBIMA projections for future dates |
| DI rate | Overnight interbank rate; basis for CDI |
| IOF | Tax on short-term fixed income (< 30 days); affects net return |
| IR (withholding tax) | 22.5% (≤180d) → 20% → 17.5% → 15% (>720d) on gains |

⚠️ Tax rules change. Always recommend confirming with official Brazilian tax authority (RFB)
sources for production use.
