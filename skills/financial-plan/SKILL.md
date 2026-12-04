---
name: financial-plan
description: Plan personal finances toward financial independence with the numbers the user gives. Use when the user wants a financial plan, the next step for their money, the order to pay debts, the effect of a purchase or change, a savings goal, their monthly expenses organized, a score for their finances, or where a number in the plan comes from. Do not use it to choose investments, negotiate debt, change a credit score, move money or check a bank account.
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

## Limits

Fehu is for planning and education. It does not recommend investments, banks or financial products. It does not negotiate debt, lend money or change a credit score. It does not move money or read bank accounts. If the user asks for any of these, do not call a Fehu tool for it, and say that Fehu does not do it.

If a tool returns an error, tell the user what is missing and do not make up a result.
