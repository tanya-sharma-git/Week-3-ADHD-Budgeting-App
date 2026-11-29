# Penny Pal — Week 5 Submission

## Links

1. My GitHub repository: https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App
2. My live app on Vercel: https://week-3-adhd-budgeting-app-drab.vercel.app
3. My CI/CD pipeline (the GitHub Actions workflow file): https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/blob/main/.github/workflows/ci.yml
4. My pipeline runs (GitHub Actions): https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/actions
   - A run that passed, all checks green: https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/actions/runs/44815632389
   - A run that correctly failed (the on-purpose "fire drill", to prove a failing check actually fails): https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/actions/runs/44816108075
5. My skills gate-check (the script, plus the 3 Week 1 skills it checks): https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/blob/main/scripts/check-skills.mjs and https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/tree/main/skills
6. My automatic test (built from my Week 2 acceptance criteria): https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/blob/main/src/lib/dates.test.ts
7. My two manual test case scenarios and their written-down results: https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/tree/main/docs/testing
8. My ADR for adding the pipeline (ADR-0005): https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/blob/main/docs/adr/0005-add-ci-pipeline.md

## Documents

1. My Week 2 MVP acceptance criteria (the source of the automatic checks): https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/blob/main/docs/requirements/mvp1-acceptance-criteria.md
2. My Notion, Week 2 Product Specs and Backlog: https://app.notion.com/p/40371f8c85e080d79a03f532a00676b4

## What I Did

I always start my homework by dogfooding Claude the lecture notes and Figjam, and this time I also asked for a slide deck to revise the class notes before we dived into the homework. It helped me revise all the concepts and I'm gonna start doing it every week from now on! After revision, we started with the automatic tests using Vitest: first to ensure the monthly budget the users set is divided into equal weekly shares, and second to make sure all weeks add up to the correct total budget. Both passed. Next we wrote a script to ensure that the skills I wrote in Week 1 aren't broken, and these passed too. Then we put these checks into one "pipeline" that runs by itself every time I save my code to GitHub. The tests passed, but we did hit two problems and fixed them: one was about apostrophes in text causing issues (we kept the apostrophes), and the other was that my live site failed to update, because the install tool (npm) behaved differently on Vercel than on GitHub. We fixed it by adding a file so both places install code the same way. We also broke the budget math on purpose on a throwaway copy, to prove the checks actually catch mistakes. The test failed, which is the result we wanted. Then we deleted the copy. Next we wrote the ADR, and conducted the manual tests: setting a new budget to see if the weekly breakdown logic works correctly, and trying to save an empty or negative amount for a weekly budget. Both passed again! I did also unintentionally catch a bug though! After logging in, the app said "Hi Tanya" but when I tried to set a budget it returned an error saying "you need to be logged in for that." This happened because Supabase paused my project, so I unpaused it and logged in again and we were all good!

## What I Learned

I learned what a CI pipeline is by building one. My project now runs 4 checks every time I save my code to GitHub: build, lint, test, and a skills check. I learned there are so many ways to test a product: scripts, manual tests, automatic tests, and they're all equally important for the security of your app. It was also surprising to learn that things can break and bugs can appear at any time: I always thought once you write the code and deploy to production and run your tests, you're good to go! I also didn't know that Supabase pauses projects due to inactivity, and I ran into a bug because of that!
