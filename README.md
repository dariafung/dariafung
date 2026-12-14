# Hi, I'm Daria Feng

I'm a CS student at UW–Madison, graduating in May 2027.
I build AI-powered web apps, from the data model to the deployed product.

[dariafeng.com ↗](https://dariafeng.com)

## Selected work

### [fitcheck](https://github.com/dariafung/fitcheck)

An AI closet that helps you decide whether a piece suits you and works with what you already own, before you buy it.

<a href="https://fitcheck-chi-eight.vercel.app">
  <img src="./assets/fitcheck.gif" width="480" alt="fitcheck demo account: checking a piece before you buy it">
</a>

Built in 10 days with one teammate for the Meta Global AI Developer Hackathon. I worked on product design, architecture, the AI layer, purchase-check scoring, the backend, and the demo video.

[Live app](https://fitcheck-chi-eight.vercel.app) · [Demo video](https://youtu.be/xe8aQe6iH_k) · Next.js, Supabase, Meta Model API

### [CareerGPS](https://github.com/CS620-Microsoft-1/careergps)

Compares a student's résumé with real job postings, ranks skill gaps, and builds an action plan.

<a href="https://careergps-web.braveocean-bda6ef4f.northcentralus.azurecontainerapps.io">
  <img src="./assets/careergps.gif" width="480" alt="CareerGPS: match score, skill gaps, resources, a suggested action plan and destinations">
</a>

On this six-person course project with Microsoft, I worked on backend reliability, course and certification recommendations, and cost tracking for every AI agent call.

[Live app](https://careergps-web.braveocean-bda6ef4f.northcentralus.azurecontainerapps.io) · FastAPI, Next.js, PostgreSQL, Microsoft Foundry, Azure

### [Sheepift](https://github.com/BlizzardsFan/Sheepift)

A papercraft sheep game about not knowing when to stop. Made with one teammate for GitHub Game Off 2026.

<a href="https://blizzardfan.itch.io/sheepift">
  <img src="./assets/sheepift.gif" width="480" alt="Sheepift: paper-craft sheep on a grassy field">
</a>

I designed and built level 2, where a flock becomes a farm operation with wool carts, cloning machines, milk bars, and a conveyor belt to the factory.

[Play on itch.io](https://blizzardfan.itch.io/sheepift) · TypeScript, three.js, GLSL

### [Mol-MMaDA](https://github.com/dariafung/Mol-MMaDA)

Adapting MMaDA, a multimodal diffusion language model, to generate 3D molecules.

Working with an advisor, I built most of the model adaptation, training, and evaluation code.

<details>
<summary>Evaluation results</summary>

After a coordinate-scaling fix, the model reached approximately 97% atom stability and 100% validity. Molecular stability and uniqueness remained low, at approximately 8.9% and 18% respectively.

</details>

## Open source

**[tokscale](https://github.com/junhoyeo/tokscale)**: a Rust CLI that tracks token usage across AI coding agents. Merged a fix for double-counted single-call Grok Build turns by matching its per-session and unified logs on full token breakdown and call count rather than exact timestamps, while keeping Grok's reported cost; verified with regression tests, the 5,507-test suite, and a rerun on 58 real sessions.

