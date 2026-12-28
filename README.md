# Aastha Sehrawat

I build backends where the hard part is one promise holding under load: no ticket sold twice, no order left half-finished. Day to day that is TypeScript and Node, with Postgres, Redis and Kafka doing the parts that are easy to get wrong. At Twenty4X I build contract-management software, and the rest of my time goes into systems I can load-test until they fall over.

I write the design decision down before the code, which is why the repos below carry ADRs and tradeoff docs rather than a feature list.

## What I've built

| Repo | What it is | The part worth reading |
| --- | --- | --- |
| [seatlock](https://github.com/aasthasehrawat/seatlock) | Flash-sale ticketing. Four Fastify services, a Postgres per service, Kafka with a transactional outbox, Redis for holds and rate limiting. | Stock changes in exactly one guarded SQL statement, so a ticket cannot be sold twice. A hold expires and returns its own stock. There is a k6 stampede test and a chaos script that kills a service mid-purchase. |
| [interactive-data-storytelling](https://github.com/aasthasehrawat/interactive-data-storytelling) | React and Flask app for chaptered data stories, charts in D3, chapters pushed over WebSockets. | The chart and the prose stay in step as you move through a story, and a story can be edited live. |
| [YogaFlow-Website](https://github.com/aasthasehrawat/YogaFlow-Website) | A React site for a yoga studio. | [Live here](https://yoga-flow-website.vercel.app). Responsive layout and reusable components, React Router for page structure. |

## What is not done

SeatLock's integration, k6 and chaos suites need Docker Desktop with a working WSL2 distro, so a clean clone cannot run them without setup. The data storytelling app persists to JSON files rather than a database.

## Where to start

`docs/adr` in seatlock is the honest version of how I think: the outbox, the inventory concurrency model, and why the saga is choreographed rather than orchestrated.
