<p align="center">
  <img src="./assets/cyberpunk-hero.svg" alt="Henry (Sheng-Wei) Tsai | Full-Stack Software Engineer in Brisbane" width="100%" />
</p>

<p align="center">
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Sheng-wei-Tsai/Sheng-wei-Tsai/5136861b47ac0eb2f8a00a8492b85f8ac1f309dd/assets/taipei.svg" /><img src="./assets/taipei.svg" alt="Taipei 101, Taiwan" width="36%" /></picture> <img src="./assets/henry-flip.gif" alt="Henry Tsai’s portrait flips to an illustration of him holding a laptop" width="24%" /> <picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Sheng-wei-Tsai/Sheng-wei-Tsai/5136861b47ac0eb2f8a00a8492b85f8ac1f309dd/assets/brisbane.svg" /><img src="./assets/brisbane.svg" alt="Story Bridge, Brisbane, Australia" width="36%" /></picture>
</p>

# Henry Tsai

I'm a full-stack software engineer in Brisbane. I built [Gradland](https://gradland.au) with TypeScript and React to help graduates prepare for job applications. I use Python and AWS to compare Australian home loans in [Bank Rate Radar](https://github.com/Sheng-wei-Tsai/bank-rate-radar).

I have a Master of Information Technology from QUT and full Australian work rights. I'm looking for a **graduate or junior software engineering role** in Brisbane or remote within Australia.

[Portfolio](https://byhenrytsai.com/) · [LinkedIn](https://www.linkedin.com/in/henry-tsai-dev) · [Email](mailto:henrytsaiqut@gmail.com) · [Digital card](https://business-card-generator-lemon.vercel.app/card)

## Engineering case studies

### [Gradland](https://gradland.au) · TypeScript, React, Next.js, Supabase

Graduates use Gradland to compare a resume with a job ad and practise for interviews. The analyser sometimes wrote more than the output limit allowed, leaving the app with half a JSON response.

I ran 12 synthetic resumes three times each. After raising the token limit and switching models, **30 of 36 runs passed every check**, up from 2. Cost per analysis fell from US$0.040 to US$0.002.

The six remaining failures were output formatting errors. I'd test schema enforcement next, keeping the model and cases fixed so I can isolate its effect.

[Compare both configurations](https://github.com/Sheng-wei-Tsai/gradland-showcase/blob/main/docs/adr/005-resume-analyser-evals.md) · [Read the evaluation report](https://github.com/Sheng-wei-Tsai/gradland/blob/main/evals/resume-analyser/results/baseline.md) · [See how I test for invented numbers in resume rewrites](https://github.com/Sheng-wei-Tsai/gradland/blob/main/__tests__/lib/resume-analyser-evals.test.ts)

### [Haofada Motor Studio](https://motor-studio-ecommerce.vercel.app/en) · Next.js, TypeScript, Three.js

I used to work as a motorcycle mechanic. For a workshop in Taipei, I built a way for English-speaking riders to describe a fault in Traditional Chinese. They pick a symptom, add their scooter model and show the mechanic a note asking for a quote. The note stays in the browser.

I also built an interactive model of the workshop. Riders can rotate it, look inside the service bay or pause the animation. I tested the site with WebGL disabled to make sure riders could still find the shop and call for a visit.

[Try the repair note](https://motor-studio-ecommerce.vercel.app/en/check) · [Explore the workshop](https://motor-studio-ecommerce.vercel.app/island) · [Source and tests](https://github.com/Sheng-wei-Tsai/rebuild_motor_studio_ecommerce)

### [Bank Rate Radar](https://github.com/Sheng-wei-Tsai/bank-rate-radar) · Python, FastAPI, AWS Lambda

I wanted to know which card I'd use for groceries. I could check the fees on two Coles cards through the bank's API, but I couldn't verify how many Flybuys points the same shop would earn.

That changed what I show on screen. Each card has two dates, the last time my AWS job tried to check it and the last time it could verify the terms. If those checks fail for 30 days, I take that card out of the ranking. The others stay in.

[See the card checks](https://github.com/Sheng-wei-Tsai/bank-rate-radar/tree/main/docs/proof/card-refresh) · [Try the app](https://pcvaw5j25zdp2wkfwloe6i66tq0xdivl.lambda-url.ap-southeast-2.on.aws/) · [Run my home loan example where 6% beats 5%](https://github.com/Sheng-wei-Tsai/bank-rate-radar/blob/main/docs/product-story.md)

### [NeoQuest](https://github.com/Sheng-wei-Tsai/neoquest.nvim) · Lua, Go, Neovim, WebSocket

NeoQuest is a terminal game that teaches Vim. Each lesson is a short fight, and you attack by making real edits in Neovim.

I wanted two friends on the same Wi-Fi to play each other without anyone on the network changing the match. The host's certificate fingerprint travels inside the invite, so the other player's game can tell a real host from a fake one. My test puts a fake host in the middle and checks that the connection is refused.

[Watch the demo and play](https://github.com/Sheng-wei-Tsai/neoquest.nvim) · [Run the attack test](https://github.com/Sheng-wei-Tsai/neoquest.nvim/blob/master/scripts/duel-mitm.sh) · [Read the security review](https://github.com/Sheng-wei-Tsai/neoquest.nvim/blob/master/docs/reviews/2026-12-26-duel-release-security-review.md)

## More projects

| Project | What to look at |
| --- | --- |
| [UNIT 2 Hostel](https://github.com/Sheng-wei-Tsai/ann-hostel-ayutthaya) | A live website in three languages for an 8-bed hostel in Thailand, built with Next.js and PostgreSQL. A database rule stops two guests getting the same bed. [Visit the site](https://annhostelinayutthaya.vercel.app) |
| [OzExplore](https://github.com/Sheng-wei-Tsai/ozexplore) | A Go API that filters Australian mining data in PostGIS and returns vector tiles. [API tests](https://github.com/Sheng-wei-Tsai/ozexplore/blob/main/internal/api/api_test.go) |
| [HengentOS](https://github.com/Sheng-wei-Tsai/HengentOS) | A local-first macOS command center built with Rust, Tauri and React. Explore project activity, system health and AI subscriptions with sample data. **[Try the live demo](https://hengentos.vercel.app/)** |
| [Two Shores](https://github.com/Sheng-wei-Tsai/two-shores-portfolio) | A rideable motorcycle connects Taiwan and Brisbane in my Three.js portfolio. I worked as a motorcycle mechanic before moving into software. |
