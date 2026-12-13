# BonesNasty

Founder of [ThetaPollinator Research](https://github.com/ThetaPollinator). I build infrastructure where decentralized compute, real assets and AI agents meet, and I publish the work with its numbers attached.

Background: U.S. Navy Special Operations, then commercial real estate underwriting and development. MBA, MSRE candidate at the University of San Diego. I spent years pricing contracts where a wrong number costs real money. Software gets the same treatment: find the source, label the estimate, keep the evidence.

## What I work on

### Theta EdgeCloud

Theta EdgeCloud sells GPU time from a mix of datacenter cards and community machines. Renting a card is easy. Knowing which open model fits which card, at what price, and whether the job should run at all is the actual problem.

- [tec-launchpad](https://github.com/ThetaPollinator/tec-launchpad): a Hermes plugin and skill that keeps a live-sized catalog of open models, matches each one to available community GPUs, composes pipelines, and deploys with a price ceiling and a TTL.
- [hermes-theta-edge-node](https://github.com/bonesnasty/hermes-theta-edge-node): Hermes tooling for reading Theta EdgeCloud GPU nodes and billing inside an agent session.
- [tec-dashboards](https://github.com/ThetaPollinator/tec-dashboards): self-contained dashboards and the datasets behind them for TEC capacity, pricing and network state. Every figure is labelled measured, derived or modelled.

I have tracked the TEC community GPU board daily since October 2025. The board moves, cards appear and vanish, and a model catalog that ignores supply is a wish list.

### Agents and tooling

I run Hermes Agent as an operating layer, not a chat window. The useful pattern is a plugin that holds a narrow capability, a skill that states the procedure, and a backend that keeps secrets out of the model's context.

- tec-launchpad ships both halves: plugin tools for the agent, a desktop page for the operator, and a skill that tells the next session how to use them without guessing.
- Pipelines are role-based, so the daily catalog refresh upgrades the model behind a role instead of freezing a model name into a workflow.

### Real assets

Commercial real estate underwriting, feasibility and proptech. Tokenized real assets are an infrastructure problem before they are a token problem: settlement, verification, and a rent roll that survives diligence. I build models that show their assumptions, including the ones that break.

## How I work

- Measured, derived, modelled and estimated are different words. The label goes next to the number inside the artifact.
- If a figure cannot be regenerated from a saved file, it is a claim.
- Dated outputs are append-only. Corrections are new files plus a note.
- No credentials, client names or personal data in public repositories.
- A plan is not a deliverable. A working artifact with a verification log is.

## Links

- [ThetaPollinator Research](https://github.com/ThetaPollinator)
- [thetapollinator.org](https://www.thetapollinator.org)
- [@thetapollinator](https://x.com/thetapollinator)

ThetaPollinator Research is independent. Theta, Theta Network, Theta EdgeCloud and Theta Labs are trademarks of their respective owners.
