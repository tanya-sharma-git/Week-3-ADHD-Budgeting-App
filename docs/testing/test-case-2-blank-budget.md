# Test Case 2: Try to save a budget with no amount (break-it test)

Run by hand on the live app: https://week-3-adhd-budgeting-app-drab.vercel.app
Date run: November 27, 2026.

## Use Case Scenario Being Tested
As someone with ADHD, if I try to save a budget without typing an amount, I want
a calm, clear prompt, not a crash or a scolding.

## Test Case Scenario Being Tested
A signed-in user clicks Save with the "Monthly budget ($)" box left empty (and,
as a second attempt, with a negative amount).

## Pre-Conditions
1. I am signed in with Google.
2. I am on the budget screen (a budget is already set, so I click Edit first).

## Steps to Complete
1. On the home screen, click Edit next to "Monthly budget: $2,000".
2. Clear the box so it is completely empty.
3. Click Save.
4. (Bonus break attempt) Type -50 and click Save.

## Expected Results
1. The budget is not changed.
2. A calm message appears: "Enter a number to save." (the soft blue style, not a
   harsh red error).
3. No crash. I can then type a valid number and save normally.

## Actual Results

Overall result: **Pass, no bugs found.** Invalid input is blocked gracefully.

| Step | What did you do? | What should happen? | What actually did happen? | Notes |
|---|---|---|---|---|
| Empty amount | Clicked Edit, cleared the box, clicked Save | Block saving; show a calm message; no crash | Budget stayed $2,000; soft blue message "Enter a number to save." appeared; no crash | **Pass** |
| Negative amount | Typed -50, clicked Save | Block saving; show the same calm message | Same calm "Enter a number to save." message; budget unchanged | **Pass.** Negatives handled too |
