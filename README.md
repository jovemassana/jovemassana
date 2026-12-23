# Jordi Jové

**Industrial quality methods for AI: I test agents, document search and safety guards the way car factories test their gauges.**

In a car factory, nobody trusts a gauge until it has measured parts whose size is already known. I do the same with AI: list how it can fail (FMEA), let somebody who did not build it write the test, and publish the number, good or bad.

![An agent keeps its rules, of 60 tests: 33 nobody told it the rules, 60 in its instructions and tools; Answers from 24 manuals, of 102: 102 bigger AI reads everything, 78 with a vector search; Guards: risky commands stopped: 100% tested by their own author, 43% tested by somebody else (worst)](result.svg)

| Repo | What it does, and what the test showed |
|---|---|
| [agent-fmea](https://github.com/jovemassana/agent-fmea) | An AI agent for an invented factory, with a test for each of ten ways it can fail. Without the rules it passed 33 of 60 tests, with the rules in its instructions 57, with the rules built into its tools 53, with both 60. I had expected the tools to win. |
| [ask-the-manual](https://github.com/jovemassana/ask-the-manual) | Do you need a vector database to chat with your documents? 150 questions to 24 invented machine manuals. A bigger AI that read everything got 102 of 102 right, with a vector search 78, with plain word search 58. The page shows what each way costs. |
| [guard-gauge](https://github.com/jovemassana/guard-gauge) | Measures how many dangerous commands get past the guard of an AI assistant. I had AI write four guards. In its own author's test, each one stopped every risky command. With 46 hard ones from another chat, the worst stopped 43% and the best 78%. |
| [sealed-exam](https://github.com/jovemassana/sealed-exam) | Finds what your AI instructions forgot. An AI that knew the rules of twelve invented services wrote 240 questions, and for 1 there was no rule. An AI that had never seen the rules wrote 240 too, and for 51 there was none (8 if a single word in any rule is enough to call it covered). |

Tested in December 2026 with Claude models. GPT wrote the test messages for the agent and Gemini the questions about the manuals, both with the expected results. Everything is invented, so it shows a method and not how your system will behave.

### Background

Electrical engineer near Barcelona. I have been a quality and process engineer, a data engineer and a program manager, most of it in companies that make car parts.
There, a wrong measurement or a missed failure stops a line, so you test the test first and write the pass mark before you look.
AI systems have the same problem: they look right until somebody else checks. That is what these projects do.

- Quality: failure analysis (FMEA), control plans, launch approval (APQP, PPAP), lean
- Data and AI: Python, SQL, Power BI, AI agents, retrieval (RAG), evaluation, guardrails
- Studies: Master's in industrial management (UPC), Applied Data Science Program (MIT, online certificate)
- Languages: Catalan, Spanish, English

[LinkedIn](https://www.linkedin.com/in/jordi-jove-massana)

### How the projects are made

- Whoever builds it does not write its test questions. Another AI chat does, or an AI from another company.
- I write down what I expect before the test runs, and I publish it when I was wrong.
- Built with AI-assisted coding: I choose the question, the method and what counts as proof. The answers behind the tables are saved in each project, so you can count again.
