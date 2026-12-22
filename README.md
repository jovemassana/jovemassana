# Jordi Jové

**I test AI the way car factories test their gauges.**

In a car factory, nobody trusts a gauge until it has measured parts whose size is already known. I do the same with AI: somebody who did not build it writes the test, and I publish the number, good or bad.

![Guards: risky commands stopped: 100% tested by their own author, 43% tested by somebody else (worst); Gaps in instructions, of 240 questions: 1 by a writer who knows them, 51 by one who never saw them; An agent keeps its rules, of 60 tests: 33 nobody told it the rules, 60 in its instructions and tools](result.svg)

| Repo | What it does, and what the test showed |
|---|---|
| [guard-gauge](https://github.com/jovemassana/guard-gauge) | Measures how many dangerous commands get past the guard of an AI assistant. I had AI write four guards. In its own author's test, each one stopped every risky command. With 46 hard ones from another chat, the worst stopped 43% and the best 78%. |
| [sealed-exam](https://github.com/jovemassana/sealed-exam) | Finds what your AI instructions forgot. An AI that knew the rules of twelve invented services wrote 240 questions, and for 1 there was no rule. An AI that had never seen the rules wrote 240 too, and for 51 there was none (8 if a single word in any rule is enough to call it covered). |
| [agent-fmea](https://github.com/jovemassana/agent-fmea) | An AI agent for an invented factory, with a test for each of ten ways it can fail. Without the rules it passed 33 of 60 tests, with the rules in its instructions 57, with the rules built into its tools 53, with both 60. I had expected the tools to win. |

Tested in December 2026 with Claude models. GPT wrote the test messages for the agent and their expected results. Everything is invented, so it shows a method and not how your system will behave.

### How I work

- Whoever builds it does not write its test questions. Another AI chat does, or an AI from another company.
- I write down what I expect before the test runs, and I publish it when I was wrong.
- The answers behind the tables are saved, so you can count again.
- AI writes most of the code. I choose the question, the method and what counts as proof.

### Where I come from

Electrical engineer near Barcelona. I have been a quality and process engineer, a data engineer and a program manager, most of it in companies that make car parts.

- Quality: failure analysis (FMEA), control plans, launch approval (APQP, PPAP), lean
- Data and AI: Python, SQL, Power BI, AI agents, evaluation, guardrails
- Studies: Master's in industrial management (UPC), Applied Data Science Program (MIT, online certificate)
- Languages: Catalan, Spanish, English

[LinkedIn](https://www.linkedin.com/in/jordi-jove-massana)
