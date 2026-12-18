# Ghosthermes

Ven Void. I direct AI models to build small tools that keep running on free tiers.

Independent builder, working alone with AI models since 2018. I write the constraints, the architecture and the checks, and the models write most of the code. I read the shell, logs and traces, and I verify what comes back.

## Shipped and public

- **[Strata](https://github.com/ghosthermes/Strata)**: a deterministic Marxist grand strategy game in Rust, compiled to WebAssembly and packed into one offline HTML file. [Play it on itch](https://ghosthermes.itch.io/strata).
- **[Black Lotus Reforged](https://black-lotus-reforged.blr-guardbot.workers.dev/)**: small tools on a static site and free-tier Workers, including One Door, Boost Pact, Sigil Forge, GuardBot and the Reading Room.

## In progress

- **Sovnarkom**: a private agent layer that runs on cheap open inference. Still a prototype.

## Method

I started around 2018 with AI cover art for my music and GPT-2 text tools for lyrics, tried agent frameworks like SuperAGI as a hobbyist, and moved into AI-directed software work in 2025. The rules I build by come from that history. Models search and draft. Code decides what counts, through tests, logs, gates and written failure modes. Builds stay static where they can, bind to localhost, and ship as one offline file when that fits. Crates stay few and every provider can be swapped for another. Each system has to keep running with no paid API, fall back to its last good state, report a failure once and come back from an encrypted store. I use AI to build harnesses, routers and inspectors, the means of production, and I keep generated filler out of what people actually use. I don't claim to hand-write every line. I direct the architecture, read what the machine reports and check the output before it ships.
