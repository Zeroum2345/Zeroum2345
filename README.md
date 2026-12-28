<img src="assets/banner-en.svg" width="100%" alt="Marcus Ferreira. I build software with AI, and I measure whether it really works. Below, a dot plot of 300 resamples from a real experiment: a few dots on worse, some on no change, most on better.">

I build AI agents and tools, then run experiments to find out where they fail. The dots above come from one of those experiments.

**[See the live results](https://zeroum2345.github.io/mcp-tester/)**, [LinkedIn](https://www.linkedin.com/in/marcus-mpsf), [email](mailto:marcuspsferreira@gmail.com), [Português](README.pt-BR.md)

## Do better tool descriptions help AI models?

<a href="https://zeroum2345.github.io/mcp-tester/"><img src="https://raw.githubusercontent.com/Zeroum2345/mcp-tester/main/docs/images/before-after.png" width="100%" alt="toolverdict's result: inconclusive. The new descriptions used 54% more tokens, and the margin of error includes zero."></a>

**[toolverdict](https://github.com/Zeroum2345/mcp-tester)** gives the same tasks to the same model with the old and the new descriptions, and says whether the change really made a difference. I tested an official rewrite with 960 answers from two small local models: about 53% more tokens, and no proof that it helped.

Python, MCP, SQLite, React, TypeScript. [Live results](https://zeroum2345.github.io/mcp-tester/), [code](https://github.com/Zeroum2345/mcp-tester)

## Can you trust an AI that reads invoices?

<a href="https://github.com/Zeroum2345/invoicegate"><img src="assets/invoicegate-en.png" width="100%" alt="invoicegate: the model gave the buyer's tax number as the seller's in 3 of 10 test invoices. The access key contains the seller's number, so comparing the two would catch all three."></a>

**[invoicegate](https://github.com/Zeroum2345/invoicegate)** is what I'm building now. It will read Brazilian invoices with a model that runs on your own computer, check every field it can in code, and send only the doubtful ones to a person.

Python, Ollama, Qwen3-VL. [Code](https://github.com/Zeroum2345/invoicegate), [first test](https://github.com/Zeroum2345/invoicegate/blob/main/docs/decisions.md#stage-0-short-test-result-2026-12-27)

## How I build with AI

I set the question and the rules, and Claude Code writes most of the code. Each project has a public log of who decided what and where the AI got it wrong: [toolverdict](https://github.com/Zeroum2345/mcp-tester/blob/main/docs/decisions.md), [invoicegate](https://github.com/Zeroum2345/invoicegate/blob/main/docs/decisions.md).

## Beyond these projects

I research AI agents that manage 5G networks, at SPLab with IBM, and co-authored *An MCP-based Solution for Managing Slices in Private 5G Networks* (WGRS 2026). Before that I co-founded a startup and built web and mobile apps with TypeScript, React, Next.js, Java and Spring Boot.
