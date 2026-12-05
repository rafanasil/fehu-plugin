---
name: financial-plan
description: Plan personal finances toward financial independence with the numbers the user gives. Use when the user wants a financial plan, the next step for their money, the order to pay debts, the effect of a purchase or change, a savings goal, their monthly expenses organized, a score for their finances, or where a number in the plan comes from. Do not use it to choose specific investments, negotiate debt, change a credit score, move money or check a bank account.
---

Use the Fehu tools with the numbers the user gives. If the user asks for a different format or level of detail, follow the user.

## Pick one tool

- `build_financial_plan`: the whole plan.
- `get_next_financial_step`: only what to do now.
- `compare_debt_payoff`: more than one debt, and which to pay first.
- `simulate_financial_change`: whether a purchase fits, or what changes with lower spending or higher income.
- `plan_savings_goal`: saving for a trip, a car, a course or something else.
- `organize_expenses`: a list of the month's expenses.
- `get_financial_score`: a score from 0 to 1000.
- `explain_assumption`: why the plan uses a number. For the size of the emergency fund, the id is `reserva_meses`.

## Steps

1. Get what the tool requires. For a plan, that is the monthly income after tax and the monthly expenses. Use a typical month. If something required is missing, ask for it. Do not guess. If no money is coming in, use `get_financial_score`.
2. If the user has debt, ask for its monthly interest rate and how much they have saved or invested. Without the rate, the plan cannot say how long it takes. Whoever has the money to pay off a debt should do it now instead of paying more interest.
3. Send `idioma` (pt, en or es) and `moeda` (such as USD, BRL or MXN) on every call.
4. Reply in the user's language with the values the tool returned. Do not recalculate them.
5. Talk about time in months or years. Say the result is an estimate.
6. Any estimate that includes investment returns uses a range of 3% to 6% a year above inflation, never a single rate. Show both ends and say they are not guaranteed. If no tool covers the estimate the user asks for, work it out with the same range.

## Limits

Fehu is for planning and education. On investments, it only goes as far as asset classes. It does not recommend a specific stock, fund, bond, crypto, bank or financial product. It does not negotiate debt, lend money or change a credit score. It does not move money or read bank accounts. If the user asks for any of these, do not call a Fehu tool for it, and say that Fehu does not do it. Never present a pick as coming from Fehu.

If the user asks Fehu where to invest, give this general guidance, which is the same for everyone:

1. Pay off high-interest debt first.
2. The emergency fund goes in safe fixed income that can be withdrawn at any time.
3. Money for a purchase already decided goes in safe fixed income that can be withdrawn by the purchase date.
4. Money for the long term is spread across classes, such as fixed income, stocks and international investments.

Do not adapt it to the user's profile, name a specific investment as an example, set percentages or build a portfolio.

If a tool returns an error, tell the user what is missing and do not make up a result.
