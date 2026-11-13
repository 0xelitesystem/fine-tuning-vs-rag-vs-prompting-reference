# Fine-Tuning vs RAG vs Prompting Reference

When a language model's default output is not good enough, there are three ways to shape it: change the prompt, give the model the right information to read at request time (retrieval-augmented generation, or RAG), or change the model's weights through fine-tuning. They solve different problems. Prompting changes instructions, RAG changes what the model knows in the moment, and fine-tuning changes how the model behaves by default. Most teams should try them in that order, because the effort and cost rise sharply from one to the next, and the cheaper option often already solves the problem.

## What is inside

- [01-three-ways-to-shape-output.md](01-three-ways-to-shape-output.md) the three levers and what each changes
- [02-prompting.md](02-prompting.md) the cheapest lever, and how far it goes
- [03-rag.md](03-rag.md) giving the model the right facts at request time
- [04-fine-tuning.md](04-fine-tuning.md) changing the model's default behavior
- [05-choosing-and-combining.md](05-choosing-and-combining.md) which to reach for, and using them together

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT. Copyright (c) 2026 RBL Industries LLC.
