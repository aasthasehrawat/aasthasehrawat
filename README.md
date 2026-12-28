# Aastha Sehrawat

Full-stack engineer. I build software where two people doing the same thing at the same moment would be a disaster: a contract that gets signed twice, a tender that closes while someone is still typing, a seat that sells to two buyers at once. Strange thing to be good at, until you have watched a ticketing site fail at exactly that.

The rest of the time I read. It is how I found out that most of what we call a hard distributed systems problem was solved badly by someone in 1978, and that the original paper is usually shorter than the blog post about it.

## What I've built

| Repo | What it is | The part worth reading |
| --- | --- | --- |
| [seatlock](https://github.com/aasthasehrawat/seatlock) | Flash-sale ticketing. Four Fastify services, a Postgres each, Kafka with a transactional outbox, Redis for holds and rate limiting. | Stock moves in exactly one guarded SQL statement, so a ticket cannot be sold twice. A hold that expires puts its own stock back. There is a k6 stampede test running a thousand buyers at a hundred seats, and a chaos script that kills a service mid-purchase. |
| [interactive-data-storytelling](https://github.com/aasthasehrawat/interactive-data-storytelling) | Chaptered data stories in React and Flask, charts in D3, chapters pushed over WebSockets. | The chart and the paragraph beside it stay in step as you move through a story, and a story can be rewritten while someone is reading it. |
| [YogaFlow-Website](https://github.com/aasthasehrawat/YogaFlow-Website) | A React site for a yoga studio. | The only one of these you can click and use in ten seconds. Live at yoga-flow-website.vercel.app. |

## What I'm not claiming

SeatLock's integration, k6 and chaos suites want Docker Desktop with a working WSL2 distro, so a clean clone will not run them without setup. The data storytelling app still persists to JSON files instead of a database. Both are on the list, not hidden.

## The contribution graph, being eaten

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aasthasehrawat/aasthasehrawat/output/snake-dark.svg?v=2">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aasthasehrawat/aasthasehrawat/output/snake.svg?v=2">
  <img alt="A snake eating the contribution graph" src="https://raw.githubusercontent.com/aasthasehrawat/aasthasehrawat/output/snake.svg?v=2" width="880">
</picture>

There is no deeper meaning. It was the only animation I could find that eats something.

## Where to start

`docs/adr` in seatlock is the honest version of how I think: why the outbox, why the inventory model is one guarded statement, and why the saga is choreographed rather than orchestrated. If you read one thing, read that.
