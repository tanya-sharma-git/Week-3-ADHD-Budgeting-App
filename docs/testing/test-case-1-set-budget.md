# Test Case 1: Set a monthly budget

Run by hand on the live app: https://week-3-adhd-budgeting-app-drab.vercel.app
Date run: November 27, 2026.

## Use Case Scenario Being Tested
As someone with ADHD, I want to set a monthly budget and see it split into a
weekly amount, so I can focus on one week at a time.

## Test Case Scenario Being Tested
A signed-in user sets a monthly budget and sees this week's amount appear on the
home screen.

## Pre-Conditions
1. I have a Penny Pal account and I am signed in with Google.
2. I am on the home screen of the live app.

## Steps to Complete
1. Open the live app and sign in with Google.
2. In the "Monthly budget ($)" box, type a round amount, for example 2000.
3. Click Save.
4. Look at the home screen.

## Expected Results
1. The card reads "Monthly budget: $2,000" with an Edit button.
2. The home screen shows this week's amount ("left to spend this week"), a
   sensible weekly slice of the $2,000.
3. No error message appears.

## Actual Results

Overall result: **Pass** (the set-budget flow works), **with one bug found**
(a stale-session greeting).

| Step | What did you do? | What should happen? | What actually did happen? | Notes |
|---|---|---|---|---|
| Sign-in after database resume | Opened the app after Supabase resumed; it greeted "Hi, Tanya" | Show me clearly signed in (and let me save), or clearly signed out | Header said "Hi, Tanya" but a message said "You're not signed in," and Save was blocked | **Bug found.** Fixed by reloading and signing in again. Looks like an expired session that was not refreshed, while the greeting still showed my name. |
| Set budget (clean session) | Typed 2000, clicked Save | Budget saves; home shows the weekly amount; no error | Saved. Shows "Monthly budget: $2,000" and "$467 left to spend this week." No error. | **Pass.** $467 = $2,000 / 30 days x 7 days, which matches the automatic test. |
