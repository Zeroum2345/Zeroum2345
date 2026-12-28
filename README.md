<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.svg">
  <img src="assets/banner-en-light.svg" width="100%" alt="Marcus Ferreira. I build software with AI, and I measure whether it really works. Bar chart of a real experiment: a few results are worse, some are the same and most are better.">
</picture>

I build AI agents and tools, then run experiments to find out where they fail. The chart above comes from one of those experiments.

**[See the live results](https://zeroum2345.github.io/mcp-tester/)**, [LinkedIn](https://www.linkedin.com/in/marcus-mpsf), [email](mailto:marcuspsferreira@gmail.com), [Português](README.pt-BR.md)

## How I build with AI

In my current projects, Claude Code writes most of the code. My job is to choose the problem, set the rules and make sure the result can be trusted. This is how I do it.

1. **The AI questions my plan before it writes code.** I use a skill that interviews me about scope, risks and alternatives. In toolverdict, its questions doubled the minimum number of test tasks, from 20 to 40.

2. **The pass mark comes before the test.** In invoicegate, the model had to get at least 7 of 10 item tables right. It got 5. We changed how it reads the page and tested again on 10 new invoices: 7 of 10, a pass with no margin, and the log says so.

3. **Each job gets the right tool.** I use separate skills for planning, for interface design and for keeping the code small. I also set up an agent that does simple searches on a cheaper model, so the strong one is left for decisions.

4. **The checks can say no.** Automated tests click through the page in a real browser. One of them found an invisible box, left by the AI, that covered the buttons.

5. **Every decision is on the record.** Each project has a public log with the alternatives, who decided, and where the AI got it wrong. Read the one for [toolverdict](https://github.com/Zeroum2345/mcp-tester/blob/main/docs/decisions.md) or [invoicegate](https://github.com/Zeroum2345/invoicegate/blob/main/docs/decisions.md).

## What I'm building

**[toolverdict](https://github.com/Zeroum2345/mcp-tester)** tells you whether new tool descriptions really help an AI model, or only cost more. I tested an official rewrite with 960 answers from two small local models: about 53% more tokens, and no proof that it helped. [Live results](https://zeroum2345.github.io/mcp-tester/)<br>
Python, MCP, SQLite, React, TypeScript

**[invoicegate](https://github.com/Zeroum2345/invoicegate)** is in development. It will read Brazilian invoices with a model that runs on your own computer, check the fields in code, and send only the doubtful ones to a person.<br>
Python, Ollama, Qwen3-VL

## Beyond these projects

I research AI agents that manage 5G networks, at SPLab with IBM, and co-authored *An MCP-based Solution for Managing Slices in Private 5G Networks* (WGRS 2026). Before that I co-founded a startup and built web and mobile apps with TypeScript, React, Next.js, Java and Spring Boot.
