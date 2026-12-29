# Maksym Shmalii

Senior Backend Engineer. I work on architecture and backend: Node.js, TypeScript, PostgreSQL, AWS. In my own projects I also use Go.

In commercial development since 2010. Ukrainian, living in Poland.

## Code to look at

| Repository | What it is | Where to start |
| --- | --- | --- |
| [mcp-knowledge-server](https://github.com/shmaliy/mcp-knowledge-server) | A shared knowledge base for AI agents: MCP server in Go on PostgreSQL, with its own OAuth 2.1 and passkey sign-in | One-time codes and refresh token rotation in [`internal/store/oauth.go`](https://github.com/shmaliy/mcp-knowledge-server/blob/main/internal/store/oauth.go) |
| [algo-games](https://github.com/shmaliy/algo-games) | Browser games where you carry out the algorithm yourself and the opponent answers in the worst possible way. [Play](https://shmaliy.github.io/algo-games/) | Exact minimax in [`scales/model.ts`](https://github.com/shmaliy/algo-games/blob/main/packages/core/src/games/scales/model.ts) |
| [pg-mcp-events](https://github.com/shmaliy/pg-mcp-events) | An [npm package](https://www.npmjs.com/package/pg-mcp-events): a row in PostgreSQL wakes an AI agent through MCP Events, and late commits are not lost | The cursor made of a database snapshot, in [`src/cursor.ts`](https://github.com/shmaliy/pg-mcp-events/blob/main/src/cursor.ts) |
| [polish-place-names](https://github.com/shmaliy/polish-place-names) | An [npm package](https://www.npmjs.com/package/polish-place-names) with the names of all 1,026 Polish cities in the right grammatical case. A name it does not know gets no answer instead of a guess | How the accuracy was measured, in [`eval/measure.mjs`](https://github.com/shmaliy/polish-place-names/blob/main/eval/measure.mjs) |

## What I am building

[Shmalii AI Studio](https://shmalii.com/company/), an IT company where AI agents do the work. I set the architecture, the limits and the checks; the agents write most of the code. With them I develop:

- [Otwiero](https://otwiero.pl/en/), ready-made websites for small businesses in Poland;
- [Immigrant Hub](https://immigrant-hub.pl/en/), a network of free guides for foreigners in Poland.

## What I write

About what works in that studio and what breaks, and about small experiments, at [shmalii.com](https://shmalii.com/):

- [The event is in the table. The agent will never hear about it](https://shmalii.com/articles/late-commit/)
- [65 tests passed. The article was wrong](https://shmalii.com/articles/tests-that-compliment/)
- [One form was sent back for rework 31 times](https://shmalii.com/articles/reviewers-without-end/)
- [The studio wrote me a site. That evening it wrote it again, from scratch](https://shmalii.com/articles/one-site-twice/)

[All articles](https://shmalii.com/articles/) · [RSS](https://shmalii.com/rss.xml) · [About me](https://shmalii.com/about/) · [LinkedIn](https://www.linkedin.com/in/maksym-s-8321957a)
