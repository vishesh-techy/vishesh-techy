# Hi, I'm Vishesh 👋

I'm a data and business systems analyst who likes getting to the bottom of things. Give me a problem I haven't seen before and I'll read, test and ask questions till it makes sense, then build something a team can actually use.

Right now I'm an IT trainee at a home-textile e-commerce company, working on ad-spend analytics, database migrations and internal automation. I'm also finishing a B.Tech in Artificial Intelligence & Data Science at JECRC (graduating 2027).

**Open to:** data analyst, data science, business analyst and systems analyst roles.

## How I work

- **Research first.** Before I designed our ad-spend tool, I spent over a month running live Amazon campaigns myself, so the rules I wrote matched how the PPC team really makes decisions.
- **Quick to adapt.** In one role I've moved between ad analytics, a database migration, pipeline debugging and user testing, and learnt each one as I went.
- **Numbers before opinions.** "0 orders in 85 clicks has a 0.2% chance of being bad luck" convinces a team faster than "this keyword looks bad."

## What I've done in my current role

- **Ad-spend analysis:** I designed a search-term and n-gram triage engine inside the company ERP. It sorts 19,000+ search terms across 600+ campaigns into clear next steps. I flagged terms wasting about $100–200 a day, and after a review with the Senior PPC Manager we blocked them as negative keywords ([case study](https://github.com/vishesh-techy/amazon-ppc-ngram-triage)).
- **Business & systems analysis:** I map workflows across six departments (Amazon, Shopify, Meta, TikTok, Etsy and social media) and turn them into feature requirements.
- **User testing & rollout:** I ran user acceptance testing on our in-house PPC module with the Senior PPC Manager and kept adjusting the UI until the team adopted it.
- **Data & databases:** I moved a legacy Firebase backend to Supabase/PostgreSQL using versioned migrations, Row Level Security and real-time triggers.
- **Troubleshooting:** One of our two brands had quietly gone missing from the ad dashboards. I had no backend access, so I proved it from the browser, gave the backend team a probe and a fix plan, and kept following up until it was fixed ([case study](https://github.com/vishesh-techy/brand-data-blackout-case-study)).

Most of this work is in private company repos, so I can't link it here.

## What I'm learning right now

Code review. At work I now get pull requests assigned to me and review requests from the team, so I'm learning how to review someone else's code properly.

<img width="900" alt="Pull requests assigned to me and waiting for my review" src="https://github.com/user-attachments/assets/758e60c6-9076-4d36-8672-1e2e86e96b44" />
<sub>My GitHub inbox at work. Repo names and some titles are blurred.</sub>

## Projects

**[Amazon PPC n-gram triage](https://github.com/vishesh-techy/amazon-ppc-ngram-triage):** a case study of the search-term triage I designed at work, with redacted screenshots and a working demo on fake data. It splits search terms into word patterns and uses a probability test to tell wasted spend from bad luck. Python · pandas · Streamlit.

**[Amazon PPC account dashboard](https://github.com/vishesh-techy/amazon-ppc-dashboard):** an account-level dashboard on synthetic data, built from the PPC research I did before writing our build roadmap. It puts each ad type (SP, SB, SD) next to account numbers like TACoS, organic share and budget pacing, and adds plain-language flags such as "SB ACoS rose, but account TACoS held steady." Python · pandas · Streamlit.

**[The brand that wasn't there](https://github.com/vishesh-techy/brand-data-blackout-case-study):** a case study of a silent data failure I caught at work. One brand had dropped out of four nightly ad-data caches and nothing had flagged it. It has the redacted evidence, plus a small Python simulation of the failure and of the fix I asked for.

**[Stockroom: Amazon inventory sync](https://github.com/vishesh-techy/amazon-inventory-sync):** a small inventory system I made as part of my e-commerce research, to work out how a stock sync with Amazon's SP-API works. It runs against a mock API with simulated data, and handles rate limits, repeat orders and failed syncs without messing up the stock. Built with some AI assistance. [Live demo](https://vishesh-techy.github.io/amazon-inventory-sync/). JavaScript.

**[EconForecaster Pro](https://github.com/vishesh-techy/economic-forecasting-ml):** a Streamlit app from my machine learning internship at MNIT Jaipur. It turns 25 years of Federal Reserve data into economic forecasts and "what-if" shock tests. I built the data pipeline and dashboard and gave weekly demos, the model code was developed under a senior mentor's guidance.

## Where I'm headed

I like work that sits between the business and the data. Longer term, I'm working toward **machine learning engineering**. I understand how forecasting models work and use them in projects. Now I'm learning to build them from scratch.

## Toolkit

- **Data & analysis:** SQL · PostgreSQL (PL/pgSQL) · Python · pandas · Streamlit
- **Backend & automation:** Supabase · Firebase/Firestore · Google Apps Script · REST APIs · Amazon Ads API · Amazon SP-API · Anthropic (Claude) API
- **Workflow:** Git/GitHub (branching, PRs) · AI-assisted development

## Beyond work

🏆 Smart India Hackathon 2025: national top 50, team coordinator &nbsp;·&nbsp; ♟️ 1300 on Chess.com

## Get in touch

📫 vigyan86@gmail.com &nbsp;·&nbsp; 💼 [LinkedIn](https://www.linkedin.com/in/vishesh-gyanchandanii)
