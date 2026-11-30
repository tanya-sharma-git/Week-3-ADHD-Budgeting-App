# Penny Pal - Week 6 Submission

## Links

1. My GitHub repository: https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App
2. My security research report (presentation layer): https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/blob/main/security/security-research-report.md
3. My research report slide deck (PDF): https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/blob/main/security/security-research-slide-deck.pdf
4. My PenTest report: https://github.com/tanya-sharma-git/Week-3-ADHD-Budgeting-App/blob/main/security/pentest-report.md
5. My live app on Vercel: https://week-3-adhd-budgeting-app-drab.vercel.app

## What I Did

Like last week, I started this week's homework by dogfooding Claude and asking it to create a slide deck for me to revise the lecture materials. Since the assignment gave us an option to pick a software "layer" to research, I chose the presentation layer since I already had some knowledge about it, and I thought it would be fun to delve deeper! When I started researching with Claude, it would generate text for me and ask me if it "sounded right". Well, I had no idea whether Claude was right about anything, so I asked Claude for sources, and asked it to always attach sources for this assignment since it was research heavy. We learned about the OWASP material and also how it connected to Penny Pal and the app's safety. We chose 6 main attacks for the presentation layer: cross-site scripting (XSS), session/cookie theft, authentication hacks, authorization hacks (IDOR), clickjacking, social engineering. Next, we wrote the Challenges/barriers: code runs on the user's device, the human factor, borrowed/updating dependencies, uncontrolled environments, and the security-vs-ease-of-use tension. We then wrote the 'how to fix it' section and created the slide deck.

Next came the Pen Test. I was mostly excited about this one because of the number of times Morgan had to reiterate to the class how we should NOT be doing this on other apps 😂 (don't worry, I only did it on Penny Pal!). We started by running a whitebox test and looking at Penny Pal's code. Then we filled in the first parts of the pentest report: the background, the code being tested, and the scope. We then built the audit plan and ran it with 3 Claude agents, who reported back with these results: of the 16 checks, 9 passed, 5 failed, 1 needed attention, and 1 didn't apply. Gotta admit, these did make me a little concerned, but I guess it's part of the process of building an app. We wrote the findings: the most serious was the edit/delete ownership gap; the rest were smaller. Finally, we wrote the recommendations and BDD scenarios, and committed and pushed everything to GitHub.

## What I Learned

Well, the first thing was that I had no idea that all apps were insecure by default. In fact, I always thought apps were probably secure by default, save for some bugs, unless someone actively tries to 'break in'. I learned that safety has to be built into the app, almost like you build a feature—it's not complete until it's secure.

I also learned about defence in depth and that one lock isn't enough; we got to figure out multiple ways to secure it from every kind of possible threat. When it came to Penny Pal, I was happy that it mostly held up: each user can only see their own money, no secret keys leaked, no injection holes. However, we also found some issues, some of which surprised my content designer brain, like the error message giving too much away.
