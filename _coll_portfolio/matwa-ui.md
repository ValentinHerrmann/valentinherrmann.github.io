---
title: "MATWA UI"
order: 7
excerpt: "Students rank projects in a survey, the matching algorithms of MATWA allocate them fairly"
header:
  image: matwa-ui/banner.jpg
  teaser: matwa-ui/overview.jpg
---

# Allocate topics, courses and projects fairly

Project days, seminar topics, software projects: every term students have to be spread across options with a limited number of places. [MATWA](https://matwa.optimalmatching.com) computes good allocations, but wants the preferences as a list of numbers. This web app (called *Project Choice* in the UI) handles the rest. Students rank the options in a simple survey. The teacher runs MATWA's algorithms from the browser, compares the results and publishes one with a click. Nobody converts priorities into MATWA's number format by hand.

**Try it:** [matching.valentin-herrmann.com](https://matching.valentin-herrmann.com) ([demo survey](https://matching.valentin-herrmann.com/demo), no sign-up)<br>
**Code at Github:** [ValentinHerrmann/MATWA_UI](https://github.com/ValentinHerrmann/MATWA_UI)

<figure class="half">
  <a href="/matwa-ui/student-ranking.png"><img src="/matwa-ui/student-ranking.png" alt="Student view: ranking the options" style="border-radius:10px;"></a>
  <a href="/matwa-ui/allocate.png"><img src="/matwa-ui/allocate.png" alt="Teacher view: comparing allocations" style="border-radius:10px;"></a>
  <figcaption>Left: students pick 2 to 4 options and drag them into order. Right: the teacher compares the allocations MATWA calculated, each named by what it optimises.</figcaption>
</figure>

## How it works

<a href="/matwa-ui/dashboard.png"><img src="/matwa-ui/dashboard.png" alt="Teacher dashboard with four steps" style="border-radius:10px;"></a>

The teacher dashboard leads through four steps: **1 Options**, **2 Collect answers**, **3 Allocate**, **4 Publish**.

- **Options:** projects with places, Markdown descriptions and files (PDF and Markdown are shown inline). Bulk import from a **Moodle** folder download, an **Artemis** export, a CSV or a JSON file, with a preview before anything is created.
- **Collect answers:** students open the survey link, enter the access code, and rank the options by drag-and-drop. Each name can answer once. Answers from paper forms or Excel can be pasted in.
- **Allocate:** one click builds the MATWA instance, runs every algorithm that fits and marks the best result as *Recommended*. The alternatives are named by what they optimise (*Most first choices*, *Nobody far down their list*, *Best on average*, *Lottery order*), with the MATWA algorithm as a detail. Any result can be adjusted by hand. If new answers come in, earlier results stay but are marked outdated.
- **Publish:** results are private, public or protected by a separate code. Exports go to CSV for Excel, or as text per project for an e-mail.

### Privacy built in
- **No accounts:** each survey gets a secret admin link and PIN.
- **Encrypted at rest:** survey texts, names, rankings, results and files are encrypted with keys from the links, codes and PIN. The server never stores them, so even someone with shell access cannot read a survey.
- **Only numbers go to MATWA:** names and titles never leave the server. Students get a random number, which is also a fair lottery wherever an algorithm has to break ties.
- **Expiry:** each survey and its files are deleted automatically after the expiry date (at most one year).

### Try the demo
The [home page](https://matching.valentin-herrmann.com) has a **[Try the demo](https://matching.valentin-herrmann.com/demo)** button: a read-only example survey with 28 answers and six allocations, in German and English. The rankings are built so that MATWA's algorithms disagree: *Greedy* gives 14 of 28 first choices but sends three students to their 4th choice, *Generous* sends nobody below a 3rd choice. You can also try the student view.

## Self-hosting

One Docker container with Node and SQLite; the matching runs between the teacher's browser and MATWA, so the server does no heavy work. Every push to `main` is tested, built and deployed to a VPS behind Caddy and Cloudflare.

```sh
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

<small style="opacity:0.75;">Built with SvelteKit, Hono and SQLite. Create <code>.env</code> from <code>.env.example</code> first; the full guide is in <a href="https://github.com/ValentinHerrmann/MATWA_UI/blob/main/docs/DEPLOYMENT.md">docs/DEPLOYMENT.md</a>.</small>
