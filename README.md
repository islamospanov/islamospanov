# Islam Ospanov

Go backend developer from Almaty, Kazakhstan. At work I build fintech services: credit scoring, monitoring and fraud detection. In my own time I build products and run them on my own server.

Open to remote work.

## Projects

**[aikz](https://github.com/islamospanov/aikz)** · [live](https://aikz.1sky.dev/en) · a directory of AI companies in Kazakhstan
- Go standard library HTTP server, PostgreSQL with plain SQL, React and TypeScript frontend
- Five languages; company profiles are translated by a background worker on the Claude API
- Moderation with optimistic concurrency, cookie-free analytics, and an MCP server for managing profiles
- The README covers the architecture and the reasons behind the main decisions

**[tally](https://github.com/islamospanov/tally)** · real-time payment reconciliation
- Matches payments from two sources and reports missing ones, duplicates and different amounts
- Go, gRPC, Kafka, PostgreSQL, Redis and ClickHouse, with metrics and tracing
- Parallel processing that keeps the order of each payment; inbox and outbox tables make redelivery harmless
- A CI test kills the services while they work and checks that the result is still exact

**zakaz** · [live demo](https://zakaz.1sky.dev/demo) (in Russian, private code) · made-to-order products for Instagram and WhatsApp sellers
- A buyer answers the seller's questions, sees the price and sends a ready order to WhatsApp
- Go, PostgreSQL, and an AI assistant that helps sellers set up products

**Homelab** · the server behind aikz and zakaz
- Single-node Kubernetes (k3s) on a mini PC, managed with GitOps through Flux
- A push to `main` runs the tests, builds an image and rolls it out; public traffic comes through Cloudflare Tunnel with no open web ports

## Stack

Go, Java, Python, SQL · PostgreSQL, MS SQL, Oracle · Kafka · Docker, Kubernetes, Flux, GitHub Actions, Linux

## Contact

[Telegram](https://t.me/islamospanov) · [1sky.dev](https://1sky.dev/en/)
