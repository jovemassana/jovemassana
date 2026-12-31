# Jordi Jové

**I check whether AI really did the job. In one test I made some changes fail on purpose: of 61 unfinished jobs, the AI reported 43 as done.**

**Start here:** [says-done](https://github.com/jovemassana/says-done) looks for what the AI left out. You can see its saved results in one minute, without an AI account. To check your own list it needs an AI.

In a car factory, nobody trusts a gauge until it has measured parts whose size is already known. I do the same with AI: list how it can fail (FMEA), have another AI that did not build it write the test where I can, and publish the number, good or bad.

![An agent keeps its rules, of 60 runs: 33 nobody told it the rules, 60 in its instructions and tools; Answers from 24 manuals, of 102: 102 bigger AI reads everything, 78 with a vector search; Guards: risky commands stopped: 100% tested by their own author, 43% tested by somebody else (worst)](result.svg)

| Project | What it tells you |
|---|---|
| [small-but-right](https://github.com/jovemassana/small-but-right) | **Will your system break with a cheaper AI?** Not in this test, where the AI only reads and a program decides. 100 new expense claims, wrong amounts: small AIs just asked 8 and 3, a bigger one 1. With a form and a program behind it: 0, 0 and 0. |
| [says-done](https://github.com/jovemassana/says-done) | **The AI says it is done. Is it?** Of 61 jobs left unfinished, most because I made changes fail on purpose, 43 were reported as done; in about half of these the tool had wrongly told the AI that the change was made. This compares your list before and after: of 72 mistakes that a program had hidden it found 70 and was not sure about 2. Just asking an AI to compare both lists found 67. |
| [will-it-delete](https://github.com/jovemassana/will-it-delete) | **Will your AI delete your files?** Counts the dangerous commands that get past its guard. Four guards written by AI stopped everything risky in their own author's test. With 46 hard commands from another AI chat, the best stopped 78% and the worst 43%. |
| [rag-or-not](https://github.com/jovemassana/rag-or-not) | **Do you need RAG to chat with your documents?** For 24 manuals, no. A bigger AI that read everything got 102 of 102 right, vector search 78. The page shows what each way costs. |
| [how-agents-fail](https://github.com/jovemassana/how-agents-fail) | **How does an AI agent go wrong?** Ten ways, two messages for each, three runs per message. Without the rules 33 of 60 runs were right, with the rules in its instructions 57, built into its tools 53, both 60. For four of the ten, the tests were too easy to show anything. I had expected the tools to win; one missing word cost them. |
| [forgot-to-say](https://github.com/jovemassana/forgot-to-say) | **What did you forget to tell your AI?** An AI that knew the rules asked 240 questions, and for 1 there was no rule. One that had never seen them: 51 (8 on the strictest count). |

One more, for everybody and not about AI: [outsiders-in-my-computer](https://github.com/jovemassana/outsiders-in-my-computer). **Can somebody else get into your computer?** An experiment that looks for signs of it, one file for Windows and one for Mac. In a test with 112 invented lines it pointed out 53 of the 56 that deserved a look, and asked a needless question about 8 of the 56 harmless ones. It can still call something fine that is not.

Tested in December 2026 with Claude Haiku 4.5 and 5.5, Sonnet 5.5 and 5.6, and Opus 5.5 and 5.6. GPT-6.3 wrote the test messages for the agent and Gemini 4 the questions about the manuals, both with the expected results. The companies, claims and manuals are invented, so this shows a method and not how your system will behave.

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

- In most projects, another AI that did not build it writes the test questions: a separate chat, or an AI from another company.
- I write down what I expect before the test runs, and I publish it when I was wrong.
- Built with AI-assisted coding: I choose the question, the method and what counts as proof. Most answers behind the tables are saved, so you can count again. Where they are not, you have only my word.
