<p align="center">
  <img src="./assets/cyberpunk-hero.svg" alt="Henry (Sheng-Wei) Tsai | Full-Stack Software Engineer in Brisbane" width="100%" />
</p>

# Henry Tsai

I'm a full-stack software engineer in Brisbane. I build tools for people applying for their first IT job in Australia and for home buyers comparing loans.

I have a Master of Information Technology from QUT and full Australian work rights. I'm looking for a **graduate or junior software engineering role** in Brisbane or remote within Australia.

[Portfolio](https://byhenrytsai.com/) · [LinkedIn](https://www.linkedin.com/in/henry-tsai-dev) · [Email](mailto:henrytsaiqut@gmail.com) · [Digital card](https://business-card-generator-lemon.vercel.app/card)

## Two bugs worth a look

### [Gradland](https://gradland.au) · TypeScript, React, Next.js, Supabase

Graduates use Gradland to compare a resume with a job ad and practise for interviews. The analyser sometimes wrote more than the output limit allowed, leaving the app with half a JSON response.

I ran 12 synthetic resumes three times each. After raising the token limit and switching models, **30 of 36 runs passed every check**, up from 2. Cost per analysis fell from US$0.040 to US$0.002.

[Read the experiment and its limits](https://github.com/Sheng-wei-Tsai/gradland-showcase/blob/main/docs/adr/005-resume-analyser-evals.md) · [Explore the architecture](https://github.com/Sheng-wei-Tsai/gradland-showcase)

### [Bank Rate Radar](https://github.com/Sheng-wei-Tsai/bank-rate-radar) · Python, FastAPI, AWS Lambda

Why would a 6% home loan rank ahead of a 5% loan? In my example, the buyer needs to borrow 80% of the property value. The cheaper loan caps borrowing at 60%, and the bank puts that limit in the product name.

I changed the ranking logic to check eligibility before sorting by rate. You can run the same FastAPI endpoint locally with two fictional offers and an in-memory database.

[Reproduce the case](https://github.com/Sheng-wei-Tsai/bank-rate-radar/blob/main/docs/product-story.md) · [Browse the tests](https://github.com/Sheng-wei-Tsai/bank-rate-radar/tree/main/tests)

## More projects

| Project | What to look at |
| --- | --- |
| [OzExplore](https://github.com/Sheng-wei-Tsai/ozexplore) | A Go API that filters Australian mining data in PostGIS and returns vector tiles. [API tests](https://github.com/Sheng-wei-Tsai/ozexplore/blob/main/internal/api/api_test.go) |
| [HengentOS](https://github.com/Sheng-wei-Tsai/learnforge) | A Rust and Tauri desktop project for local learning and review. The public repository still uses the LearnForge name. |
| [Two Shores](https://github.com/Sheng-wei-Tsai/two-shores-portfolio) | A rideable motorcycle connects Taiwan and Brisbane in my Three.js portfolio. I worked as a motorcycle mechanic before moving into software. |
