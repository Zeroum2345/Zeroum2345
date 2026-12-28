<img src="assets/banner-pt.svg" width="100%" alt="Marcus Ferreira. Crio software com IA e meço se ele funciona de verdade. Abaixo, um gráfico com 300 reamostragens de um experimento real: poucos pontos em piorou, alguns em igual, a maioria em melhorou.">

Crio agentes e ferramentas de IA e faço experimentos para descobrir onde eles falham. Os pontos acima vêm de um desses experimentos.

**[Veja os resultados no ar](https://zeroum2345.github.io/mcp-tester/)**, [LinkedIn](https://www.linkedin.com/in/marcus-mpsf), [email](mailto:marcuspsferreira@gmail.com), [English](README.md)

## Descrições melhores ajudam os modelos de IA?

<a href="https://zeroum2345.github.io/mcp-tester/"><img src="https://raw.githubusercontent.com/Zeroum2345/mcp-tester/main/docs/images/before-after.png" width="100%" alt="Resultado do toolverdict: inconclusivo. As novas descrições usaram 54% mais tokens, e a margem de erro inclui o zero."></a>

O **[toolverdict](https://github.com/Zeroum2345/mcp-tester/blob/main/README.pt-BR.md)** dá as mesmas tarefas ao mesmo modelo com as descrições antigas e as novas das ferramentas, e diz se a mudança fez mesmo diferença. Testei uma reescrita oficial com 960 respostas de dois modelos locais pequenos: cerca de 53% mais tokens e nenhuma prova de que ajudou.

Python, MCP, SQLite, React, TypeScript. [Resultados no ar](https://zeroum2345.github.io/mcp-tester/) (em inglês), [código](https://github.com/Zeroum2345/mcp-tester)

## Dá para confiar em uma IA que lê notas fiscais?

<a href="https://github.com/Zeroum2345/invoicegate"><img src="assets/invoicegate-pt.png" width="100%" alt="invoicegate: o modelo deu o CNPJ de quem comprou como o de quem vendeu em 3 de 10 notas de teste. A chave de acesso contém o CNPJ de quem vendeu, então comparar os dois pegaria os três erros."></a>

O **[invoicegate](https://github.com/Zeroum2345/invoicegate)** é o que estou construindo agora. Ele vai ler notas fiscais com um modelo que roda no próprio computador, conferir em código todos os campos possíveis e mandar só as notas duvidosas para uma pessoa.

Python, Ollama, Qwen3-VL. [Código](https://github.com/Zeroum2345/invoicegate), [primeiro teste](https://github.com/Zeroum2345/invoicegate/blob/main/docs/decisions.md#stage-0-short-test-result-2026-12-27) (em inglês)

## Como construo com IA

Eu defino a pergunta e as regras, e o Claude Code escreve a maior parte do código. Cada projeto tem um registro público de quem decidiu o quê e de onde a IA errou (em inglês): [toolverdict](https://github.com/Zeroum2345/mcp-tester/blob/main/docs/decisions.md), [invoicegate](https://github.com/Zeroum2345/invoicegate/blob/main/docs/decisions.md).

## Além desses projetos

Pesquiso agentes de IA que gerenciam redes 5G, no SPLab com a IBM, e sou coautor de *An MCP-based Solution for Managing Slices in Private 5G Networks* (WGRS 2026). Antes disso, cofundei uma startup e criei apps web e mobile com TypeScript, React, Next.js, Java e Spring Boot.
