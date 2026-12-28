<img src="assets/banner-en.svg" width="100%" alt="Marcus Ferreira. I build software with AI, and I measure whether it really works. Below, a dot plot of 300 resamples from a real experiment: a few dots on worse, some on no change, most on better.">

[Português](README.pt-BR.md)

I'm a software engineer and AI researcher from Brazil. I work on AI agents that use tools (MCP), on evaluating language models, and on the web and mobile apps around them.

<sub>The dots are real data from toolverdict, my first project below. Most fall on "better", but too many don't, so the verdict was "inconclusive".</sub>

## Projects

### [toolverdict](https://github.com/Zeroum2345/mcp-tester)

Tells you whether new tool descriptions really help an AI model, or only cost more. It runs a controlled A/B experiment and answers "improved", "got worse" or "inconclusive".

In the first study, 960 answers from two local models, an official rewrite used about 53% more tokens and the test could not show that it helped.

Python, MCP SDK, SQLite, React, TypeScript. **[See the results](https://zeroum2345.github.io/mcp-tester/)**

### [invoicegate](https://github.com/Zeroum2345/invoicegate) (in development)

It will read Brazilian invoices from a PDF or a photo with a local vision model, check the fields in code and send only the doubtful ones to a person. It will also measure how many errors get past the checks.

Python, Ollama, Qwen3-VL.

## How I work with AI

I set the question, the rules and the limits, and I approve what matters. Claude Code researches, writes code and tests, and proposes options. Both projects publish a decision log with the alternatives and who decided what: [toolverdict](https://github.com/Zeroum2345/mcp-tester/blob/main/docs/decisions.md), [invoicegate](https://github.com/Zeroum2345/invoicegate/blob/main/docs/decisions.md).

## Experience

- **AI and 5G research, SPLab x IBM** (since 2025). I work on an MCP-based system in which AI agents manage 5G networks. I compared combinations of models and prompts: the best reached 98% accuracy, the weakest 78%. Co-author of *An MCP-based Solution for Managing Slices in Private 5G Networks* (WGRS 2026).
- **AI quality analyst, Outlier** (since 2026). I evaluate code written by AI models and explain where the reasoning fails.
- **Freelance full-stack developer** (2023 to 2025). Web and mobile apps for clients in several industries.
- **Co-founder and tech lead, Pirraio Tech** (2021 to 2023). I led a team of three and delivered production software for three clients.

**Education:** Computer Science, Federal University of Campina Grande (UFCG), 2023 to 2026.

**Award:** in 2021 I won the Brazilian Technology Olympiad (OBT) with an app for sustainable technology, and the prize included a visit to the MIT campus.

## Tools I use

- **AI:** MCP, LLM evaluation, RAG, fine-tuning, PyTorch, scikit-learn, LangChain
- **Backend:** Python, FastAPI, Java, Spring Boot, Node.js, NestJS
- **Frontend and mobile:** TypeScript, React, Next.js, React Native
- **Data and infrastructure:** PostgreSQL, MySQL, Firebase, AWS, Docker

## Contact

[LinkedIn](https://www.linkedin.com/in/marcus-mpsf) or [marcuspsferreira@gmail.com](mailto:marcuspsferreira@gmail.com)
