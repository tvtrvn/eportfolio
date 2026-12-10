title: Projects
nav: Projects
eyebrow: E — Projects
description: Selected software projects by Thinh Tran, tagged with the undergraduate competencies they demonstrate.
---
# Projects

<p class="lede">Selected work, each tagged with the undergraduate competencies it demonstrates.</p>

<div class="card" markdown="1">
### AI Workflow System, built on Claude Code

The project I'm proudest of. It makes me feel like I can take on anything, and it keeps me caught up with a field that changes every week.

A personal AI system I designed and direct. Its core is a job-application pipeline of 14 custom skills that analyzes a posting, tailors a resume, and fact-checks every claim against a verified record of my own experience. If the audit finds a claim it can't trace to evidence, the pipeline refuses to package the application. Hooks and a file-based memory carry rules and project state between sessions, and scheduled agents keep an application tracker up to date.

**Result:** since May 2026, it has packaged 132 tailored applications, each with a fact-checked resume (counted December 4, 2026).

**What I learned:** honesty has to be built into the system, not promised. The fact-check is the reason I can trust what it writes, because it refuses to package anything it cannot trace to my real experience. It connects to my goal of becoming a software engineer working in AI, and it is how I am applying for a Summer 2027 co-op.

<p class="stack">Claude Code · custom skills · hooks · scheduled agents · Python</p>
<p class="links">Private repository, walkthrough available on request.</p>

<ul class="tags"><li>Design</li><li>Individual and Teamwork</li><li>Life-Long Learning</li></ul>

**Why these tags:** the fact-check gate is a design decision about how the system should fail; I started it and built it on my own; and I keep extending it as the tools change.
</div>

<div class="card" markdown="1">
### [Pho Ginger Online Ordering Platform](https://github.com/tvtrvn/gingercuisine-app)

<figure class="photo">
<a href="https://gingercuisine.ca"><img src="media/gingercuisine-home.jpg" alt="The homepage of gingercuisine.ca, the ordering website I built for my family's restaurant" loading="lazy"></a>
</figure>

A production ordering platform for a Toronto restaurant: a customer storefront and a private staff dashboard, built and maintained by me as the sole developer. It includes a self-serve menu manager so the owner can make changes without a developer, and it serves real customers every day.

**What I learned:** I can turn what non-technical people need into working software, and when real customers depend on it every day, I test before I ship. It connects to my goal for January to April 2027: finishing four features I planned but have not built yet, one a month.

**Looking back:** what worked is that real customers order through it every day, and the owner changes the menu without a developer. What I would do differently is finish each feature before starting the next one: some features I planned are still sitting unfinished. It taught me that I am good at starting and shipping, but as an engineer I need a system for finishing.

<p class="stack">Next.js · React · TypeScript · MongoDB · Prisma · Redis · Vercel · Playwright</p>
<p class="links"><a href="https://gingercuisine.ca">Live site</a> · <a href="https://github.com/tvtrvn/gingercuisine-app">Code on GitHub</a></p>

<ul class="tags"><li>Communication Skills</li><li>Individual and Teamwork</li><li>Design</li></ul>

**Why these tags:** I turned a non-technical owner's needs into a written requirements document; it's real software that a business depends on, built and maintained by me as the sole developer; and I designed the whole system.
</div>

<div class="card" markdown="1">
### [Portfolio Analytics Dashboard](https://github.com/tvtrvn/portfolio-analytics-dashboard)

A full-stack analytics platform for four simulated investment portfolios. A NumPy engine computes 11 financial metrics from first principles (including Sharpe ratio, maximum drawdown, beta and value at risk), served through 18 REST endpoints over an 8-table PostgreSQL schema.

**My role:** sole developer (personal project).

**What I learned:** implementing every metric from its formula taught me what the numbers mean instead of trusting a library. It also taught me that a project needs a plan for staying online, not only for being built: the database behind the live demo went down in August 2026, and I chose to keep the code on GitHub rather than rebuild it. It connects to my goal of a Summer 2027 software co-op, where the systems I build have to keep running.

<p class="stack">React · TypeScript · Redux Toolkit · Python · FastAPI · PostgreSQL · NumPy</p>
<p class="links"><a href="https://github.com/tvtrvn/portfolio-analytics-dashboard">Code on GitHub</a></p>

<ul class="tags"><li>Knowledge Base for Engineering</li><li>Problem Analysis</li></ul>

**Why these tags:** every metric is implemented from its mathematical definition rather than a library call, and the data model came from working out which questions the dashboard has to answer.
</div>

<div class="card" markdown="1">
### [Historical Trade Scenario Simulator](https://github.com/tvtrvn/historical-trade-sim)

<figure class="photo">
<a href="https://historical-trade-sim.vercel.app"><img src="media/historical-trade-sim-home.jpg" alt="The homepage of the Historical Trade Simulator, showing a sample scenario chart" loading="lazy"></a>
</figure>

A simulator for "what if I had invested" questions: lump-sum and dollar-cost-averaging scenarios with benchmark comparisons, drawdown charts and a trade ledger. Market data falls back through three sources so it keeps working when a provider fails, and 76 automated tests cover the finance logic, security and data providers.

**My role:** sole developer (personal project).

**What I learned:** a success message does not mean the data is there. Yahoo sometimes answers "OK" with no prices for a ticker, which stopped my fallback from moving on to the next source. I changed the rule to "the first source with real data wins" and wrote a test for that case. Next time I would test each provider's bad answers before the happy path. It connects to my goal of a Summer 2027 software co-op, where I want to work across the whole stack.

<p class="stack">React · TypeScript · Python · FastAPI · PostgreSQL · Docker · GitHub Actions</p>
<p class="links"><a href="https://historical-trade-sim.vercel.app">Live site</a> · <a href="https://github.com/tvtrvn/historical-trade-sim">Code on GitHub</a></p>

<ul class="tags"><li>Design</li><li>Investigation</li></ul>

**Why these tags:** the fallback chain was designed around how real data providers fail, and the test suite is how I prove the numbers are right.
</div>

