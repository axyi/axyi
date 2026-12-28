## Aleksandr Khomutov

Platform engineer in Berlin. At work I build and run Kubernetes platforms on AWS (EKS, Argo CD, Terraform) and coordinate incident response. Here I keep what I build with LLMs, mostly agents, and I try to test them as strictly as infrastructure.

### What is here

- [tg-agent-bot](https://github.com/axyi/tg-agent-bot) is a Telegram LLM agent with a bounded tool loop, a Docker sandbox and RAG. It has 2,400+ tests and mutation testing, and a release goes out only after red-team, hallucination and LLM-judge evals pass.
- [dmc-268-api-t6](https://github.com/larchanka-training/dmc-268-api-t6) and [dmc-268-ui-t6](https://github.com/larchanka-training/dmc-268-ui-t6) are an AI code reviewer for GitHub pull requests that seven of us built during a course. My part was the repository-aware context (graph RAG), the production deployment and one sprint as tech lead.
- [local-rag-hybrid](https://github.com/axyi/local-rag-hybrid) is a fork of a local RAG assistant. I added LLM query expansion, BM25 and reciprocal rank fusion, and recall@5 went from 0.4 to 0.9 on a 10-question benchmark.
- [mcp-shop-db](https://github.com/axyi/mcp-shop-db) is a read-only MCP server over SQLite.
- [traefik-query-append-url](https://github.com/axyi/traefik-query-append-url) is a small Traefik middleware plugin in Go.

### How this code is written

Most of these repositories were written with AI coding agents from a specification I wrote first. For those, the spec, the prompts, token counts and cost of each release are kept in the repository, next to the tests and gates the code has to pass.

I write about platform engineering at [axyi.ru](https://axyi.ru). You can also find me on [LinkedIn](https://www.linkedin.com/in/alex-khomutov-devops/).
