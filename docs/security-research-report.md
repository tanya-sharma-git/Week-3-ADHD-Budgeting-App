# Security Research Report: Securing the presentation layer

**Author:** Tanya Sharma
**Application:** Penny Pal (an ADHD-friendly budgeting web app)
**Software layer:** Presentation (client tier)
**Date:** November 2026

---

## Introduction

Every app has a front door: the screens and buttons people actually see and tap. For a web app, that front door is the **presentation layer**, the part that runs inside the user's browser. This report looks at how the presentation layer of **Penny Pal**, a budgeting app built for people with ADHD, can be attacked, and how to protect it. Because this layer is the first thing an attacker meets and it handles people's financial information, securing it is essential. The report explains what the presentation layer is, the main ways it can be attacked, why it is difficult to fully protect, and the concrete steps the team can take to harden it, following guidance from OWASP (a free, trusted security handbook for apps).

---

## Layer

**What the presentation layer is.** The presentation layer is the part of an app that people see and touch directly. In Penny Pal, it is everything that runs inside the user's web browser: the screens, the buttons, the "Left to spend this week" card, and the forms for adding income and expenses.

**From a software standpoint,** Penny Pal's presentation layer is built with the following technologies:

| Technology | What it is (plain words) |
|---|---|
| React 19 | A code library for building app screens out of reusable pieces ("components") |
| Next.js 16 | A framework (a bigger toolkit) built on React that organizes the app and handles page loading |
| Material UI (MUI) 9 | A ready-made set of polished screen parts (buttons, cards, menus) so you do not build each from scratch |
| TypeScript | A stricter version of JavaScript that catches mistakes early |
| Supabase (client side) | Handles sign-in and talks to the database, called straight from the browser |

All of this is delivered to the browser as **HTML** (page structure), **CSS** (appearance), and **JavaScript** (interactivity). The browser draws the screens, collects what the user types, and sends requests back out. The user, and any **browser extensions** they have installed, are part of this layer too, which is why tricking the person is a real risk.

**The network side.** In network terms, this is the **client tier**: the user's phone or laptop. It holds none of the app's data itself. It sends requests across the internet to **Vercel** (which hosts the app) and to **Supabase** (which handles sign-in and data), and displays whatever comes back. Every login and every budget entry begins as a request leaving this layer.

> Analogy: the presentation layer is like a car's dashboard, the screen, dials, and buttons the driver touches, while the engine (Vercel) and fuel tank (Supabase) stay out of sight.

---

## Vulnerabilities

The presentation layer can be attacked in six main ways. Each is described below: how the attacker gets in, the consequences, the risk in Penny Pal specifically, and the OWASP source for the fix.

### 1. Cross-site scripting (XSS)

- **What it is / how they get in:** An attacker sneaks their own JavaScript into a page by hiding it in content the app later displays without cleaning it, such as an expense name, a category, or a note. When another user's browser loads that content, it runs the attacker's code as if Penny Pal itself had sent it.
- **Consequences:** Because the code runs with the victim's trust, it can steal their session (act as them), read what is on screen (their financial data), or take actions in their name. Breaks Confidentiality and Integrity.
- **Risk in Penny Pal:** Penny Pal lets users type expense names, categories, and notes. If any of that text is shown back on a screen without being sanitized (cleaned of code), that is an XSS opening.
- **OWASP source:** [Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html).
- **Analogy:** slipping a note into the restaurant's order pile that the staff read aloud to every customer, and the note secretly tells customers to hand over their wallets.

### 2. Session / cookie theft

- **What it is / how they get in:** When a user logs in, Penny Pal (through Supabase) hands their browser a **session token** (a saved pass that keeps them logged in, often stored in a cookie). If an attacker steals that token, through XSS, unsafe public Wi-Fi, or a malicious link, they paste it into their own browser and the app treats them as that user, no password needed.
- **Consequences:** Full access to the victim's account and data without ever knowing the password. Breaks Confidentiality and Integrity.
- **Risk in Penny Pal:** Penny Pal keeps users signed in via Supabase. If the session token is readable by JavaScript or sent over an unencrypted connection, it can be lifted.
- **OWASP source:** [Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html).
- **Analogy:** stealing your coat-check ticket; whoever holds the ticket walks off with your coat, no ID checked.

### 3. Authentication hacks (breaking the login)

- **What it is / how they get in:** Authentication is the app checking **who you are**. Attackers get past it by guessing weak passwords, trying passwords leaked from other sites (credential stuffing), or rapid automated guessing (brute force). Chatty error messages that reveal whether an account exists make it easier.
- **Consequences:** The attacker logs in as a real user and sees or changes their data. Breaks Confidentiality and Integrity.
- **Risk in Penny Pal:** Penny Pal uses Supabase sign-in (email and Google). Weak passwords, no second-step login, or messages like "wrong password" (which confirm the account exists) would be openings.
- **OWASP source:** [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).
- **Analogy:** a burglar trying thousands of keys at your door until one works, especially if the lock whispers "close, wrong key."

### 4. Authorization hacks (doing what you are not allowed to)

- **What it is / how they get in:** Authorization is what you are allowed to do **once logged in**. Attackers exploit weak checks to reach data meant for someone else, for example changing an ID number in a request to pull up another user's budget (IDOR, Insecure Direct Object Reference). This is worst when the check happens only in the browser, which is easy to bypass.
- **Consequences:** One user reads or edits another user's financial data. Breaks Confidentiality and Integrity.
- **Risk in Penny Pal:** Each user must see only their own budgets. This is exactly what Penny Pal's Supabase Row Level Security (RLS) is for, a database rule that filters every query to the logged-in user. If RLS or a server check were missing, a user could request another's records.
- **OWASP source:** [Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).
- **Analogy:** a hotel keycard that should open only your room, but if the lock does not truly check, it opens every room on the floor.

### 5. Clickjacking

- **What it is / how they get in:** The attacker loads Penny Pal inside an invisible **frame** (an embedded window) on their own trick page, then lures the user to click something that looks harmless. The click actually lands on a real Penny Pal button underneath.
- **Consequences:** The user performs an action they never intended (for example, confirming a change or deletion). Breaks Integrity, and Availability if it is destructive.
- **Risk in Penny Pal:** Any sensitive one-click action (delete a budget, change settings) could be hijacked if Penny Pal lets itself be embedded in other sites' frames.
- **OWASP source:** [Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html).
- **Analogy:** a fake "WIN A PRIZE" button taped over the real "give away my savings" button.

### 6. Social engineering

- **What it is / how they get in:** Instead of breaking the tech, the attacker tricks the **person**. A fake "Penny Pal" email asks them to log in on a lookalike page (phishing), or someone impersonates support to coax out their password or code.
- **Consequences:** The user hands over their credentials, and the attacker strolls in the front door. Can break all three goals, depending on what they do.
- **Risk in Penny Pal:** A user could get a fake "your budget sync failed, log in here" email pointing to a copycat site. No code change fully stops this, but clear in-app messaging and a second-step login limit the damage.
- **OWASP source:** No single code cheat sheet (this is a human-layer attack); it connects to the [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) via multi-factor login.
- **Analogy:** a con artist in a waiter's uniform talking you out of your credit card. The restaurant's locks never failed, the person did.

---

## Challenges of Securing This Layer

Even for skilled developers, the presentation layer is hard to protect completely. Here are the main barriers.

**1. The code runs on someone else's device.** Everything in the presentation layer is downloaded to the user's browser, where anyone can open developer tools, read the code, and change it. So you can never trust a check that happens only in the browser; a determined attacker can edit or skip it. Every important rule has to be re-enforced on the server, which is extra work and easy to forget.

**2. The user is part of the layer.** Social engineering targets the person, not the code. No amount of secure coding fully stops someone from being tricked into typing their password on a fake page. You can reduce the risk with clear design and user awareness, but you cannot eliminate human error.

**3. A large, borrowed, constantly shifting attack surface.** Penny Pal is built from many pre-written pieces (React, Material UI, and other packages). A weakness in any one of them becomes Penny Pal's weakness, and these libraries update constantly. Keeping every piece current and safe is an ongoing job, not a one-time fix. This is called supply-chain risk.

**4. You do not control the environment.** Users arrive on all kinds of devices, browsers, and networks, some with risky extensions installed or on unsafe public Wi-Fi. You cannot guarantee a user's surroundings are safe, so you have to assume some of them are not.

**5. Security can fight the user experience.** Tight security (frequent re-logins, strict limits) adds friction. For Penny Pal, which is designed to stay easy and low-stress for people with ADHD, every security measure has to be weighed against keeping the app simple to use. Getting both right at once is genuinely hard.

> Analogy: securing this layer is like running a dining room where the customers hold the menus, the order pads, and the keys, and a few might be impersonators. You can set rules, but you do not control what happens at their tables, so the kitchen has to double-check every order that comes back.

---

## How to Fix The Vulnerabilities

Securing the presentation layer means layering several defenses so that if one fails, another still holds (the principle of defense in depth). The fixes below are grouped by the weakness they address, following OWASP guidance.

**1. Clean input and output (stops XSS).** Treat everything a user types as untrusted. "Output encoding" (also called escaping) converts characters like `<` and `"` into harmless forms so the browser shows them as text instead of running them as code. In Penny Pal, React already escapes content by default, which is a strong starting point, so the main rule is to avoid rendering raw HTML (React's `dangerouslySetInnerHTML`), and if user-written HTML is ever needed, clean it with a maintained sanitizer such as DOMPurify. Source: [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html).

**2. Protect the session.** Store the login token in a cookie with three flags: **Secure** (sent only over encrypted HTTPS connections), **HttpOnly** (JavaScript cannot read it, which blocks theft via XSS), and **SameSite** (the browser will not send it to other sites, which blocks forged requests). Never keep tokens in `localStorage`, and expire sessions after inactivity. In Penny Pal, use Supabase's secure cookie-based sessions (the `@supabase/ssr` package already in the project) rather than storing tokens in the browser's storage. Source: [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html).

**3. Strengthen the login (authentication).** Offer **multi-factor login** (a second proof, like a code, on top of the password), store passwords with proper **hashing** (one-way scrambling so they cannot be read back), **rate-limit** repeated attempts (slow down rapid guessing), and use **generic error messages** ("Login failed; invalid email or password") so the app never reveals whether an account exists. In Penny Pal, Supabase hashes passwords for you; the work is enabling multi-factor, keeping error messages generic, and limiting attempts. Source: [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).

**4. Enforce permissions on the server (authorization).** Follow **deny by default** (block everything unless explicitly allowed) and **least privilege** (each user gets only what they need), and check permissions on **every** request on the server, never trusting the browser. In Penny Pal, this is what Supabase **Row Level Security** already does, so keep it on for every table so each user can only ever reach their own data. Source: [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).

**5. Block framing (stops clickjacking).** Tell browsers that other sites may not embed your pages, by sending two real HTTP response headers: `Content-Security-Policy: frame-ancestors 'none'` and `X-Frame-Options: DENY`. These must be true headers, not HTML tags. In Penny Pal, set these headers in the Next.js configuration. Source: [OWASP Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html).

**6. Reduce human risk (social engineering).** Code alone cannot fix this, so pair it with design: consistent branding and domain so a fake is easier to spot, clear in-app messaging, and multi-factor login so a stolen password is not enough on its own. In Penny Pal, keep messaging plain and predictable, and lean on multi-factor as the safety net.

**Cross-cutting basics (apply everywhere).** Serve the whole app over **HTTPS** (encrypted connections, which Vercel provides by default), keep every library and dependency **up to date** to close supply-chain holes, and add a **Content Security Policy** (a browser allowlist of where code may load from) as a safety net behind the other fixes.

> Analogy: these fixes are the bank's layered security, a locked door, a guard, cameras, and a vault, not one lock you hope holds.

### What Penny Pal already does well

- React escapes page content by default, which blocks the most common form of XSS.
- Supabase hashes passwords, so plain passwords are never stored.
- Row Level Security is already enabled, enforcing authorization at the database for every query.
- Vercel serves the app over HTTPS by default.

The remaining work is mostly about adding layers on top: multi-factor login, framing headers, generic error messages, a Content Security Policy, and keeping dependencies updated.

---

*Sources: OWASP Cheat Sheet Series (owasp.org), and the AI Development Residency Week 6 security lecture and class materials.*
