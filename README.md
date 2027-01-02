![Aastha Sehrawat](https://raw.githubusercontent.com/aasthasehrawat/aasthasehrawat/main/banner.svg)

Full-stack engineer. I build software where two people doing the same thing at the same moment would be a disaster: a contract that gets signed twice, a tender that closes while someone is still typing, a seat that sells to two buyers at once. Strange thing to be good at, until you have watched a ticketing site fail at exactly that.

The rest of the time I read. It is how I found out that most of what we call a hard distributed systems problem was solved badly by someone in 1978, and that the original paper is usually shorter than the blog post about it.

## 🛠 What I've built

| Repo | What it is | The part worth reading |
| --- | --- | --- |
| [seatlock](https://github.com/aasthasehrawat/seatlock) | Flash-sale ticketing. Four Fastify services, a Postgres each, Kafka outbox, Redis holds. | Stock moves in one guarded SQL statement, so no ticket sells twice. k6 stampede test and a chaos script. |
| [algorithms-practice](https://github.com/aasthasehrawat/algorithms-practice) | Solved problems, one commit each, with the tests that check them. TypeScript and Python, no build step. | The tests: a token bucket on a fake clock, a hash ring where removing a node moves only its keys, a circuit breaker that lets one probe through. |
| [shortlink](https://github.com/aasthasehrawat/shortlink) | A URL shortener as one Fastify service. No database: base62 codes and the store behind an interface. | Links that expire and answer 410 after their time, a token bucket per address, and tests driven through inject. |
| [interactive-data-storytelling](https://github.com/aasthasehrawat/interactive-data-storytelling) | Chaptered data stories in React and Flask, D3 charts, WebSocket updates. | Chart and paragraph stay in step, even mid-rewrite. |
| [YogaFlow-Website](https://github.com/aasthasehrawat/YogaFlow-Website) | A React site for a yoga studio. | The only one you can click and use in ten seconds. Live at yoga-flow-website.vercel.app. |

## 🐍 The snake eats my commits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aasthasehrawat/aasthasehrawat/output/snake-dark.svg?v=2">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aasthasehrawat/aasthasehrawat/output/snake.svg?v=2">
  <img alt="A snake eating the contribution graph" src="https://raw.githubusercontent.com/aasthasehrawat/aasthasehrawat/output/snake.svg?v=2" width="880">
</picture>

Real commits, real graph, one snake. Regenerated every night.

If you read one thing, read `docs/adr` in seatlock: why the outbox, why the inventory model is one guarded statement, and why the saga is choreographed rather than orchestrated.

## 📚 Currently

**Reading** · fiction. It is the only thing I read that does not have a changelog.

**Learning** · the original papers behind the problems I keep hitting

**Shipping** · one solved problem a day, with its test
