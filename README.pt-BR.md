<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.svg">
  <img src="assets/banner-pt-light.svg" width="100%" alt="Marcus Ferreira. Crio software com IA e meço se ele funciona de verdade. Gráfico de barras de um experimento real: poucos resultados pioraram, alguns ficaram iguais e a maioria melhorou.">
</picture>

Crio agentes e ferramentas de IA e faço experimentos para descobrir onde eles falham. O gráfico acima vem de um desses experimentos.

**[Veja os resultados no ar](https://zeroum2345.github.io/mcp-tester/)**, [LinkedIn](https://www.linkedin.com/in/marcus-mpsf), [email](mailto:marcuspsferreira@gmail.com), [English](README.md)

## Como construo com IA

Nos meus projetos atuais, o Claude Code escreve a maior parte do código. Meu trabalho é escolher o problema, definir as regras e garantir que dá para confiar no resultado. Faço assim:

1. **A IA questiona meu plano antes de escrever código.** Uso uma skill que me entrevista sobre escopo, riscos e alternativas. No toolverdict, as perguntas dela dobraram o mínimo de tarefas de teste, de 20 para 40.

2. **A nota de corte vem antes do teste.** No invoicegate, o modelo precisava acertar pelo menos 7 de 10 tabelas de itens. Acertou 5. Mudamos a forma como ele lê a página e testamos de novo com 10 notas novas: 7 de 10, aprovado sem folga, e o registro diz isso.

3. **Cada trabalho tem a ferramenta certa.** Uso skills separadas para planejar, para desenhar a interface e para manter o código pequeno. Também configurei um agente que faz as buscas simples em um modelo mais barato, e o mais forte fica para as decisões.

4. **A conferência pode reprovar.** Testes automáticos clicam na página em um navegador de verdade. Um deles achou uma caixa invisível, deixada pela IA, que cobria os botões.

5. **Toda decisão fica registrada.** Cada projeto tem um registro público com as alternativas, quem decidiu e onde a IA errou. Leia o do [toolverdict](https://github.com/Zeroum2345/mcp-tester/blob/main/docs/decisions.md) ou o do [invoicegate](https://github.com/Zeroum2345/invoicegate/blob/main/docs/decisions.md) (em inglês).

## O que estou construindo

**[toolverdict](https://github.com/Zeroum2345/mcp-tester/blob/main/README.pt-BR.md)** diz se as novas descrições das ferramentas ajudam mesmo um modelo de IA ou só custam mais. Testei uma reescrita oficial com 960 respostas de dois modelos locais pequenos: cerca de 53% mais tokens e nenhuma prova de que ajudou. [Resultados no ar](https://zeroum2345.github.io/mcp-tester/) (em inglês)<br>
Python, MCP, SQLite, React, TypeScript

**[invoicegate](https://github.com/Zeroum2345/invoicegate)** está em desenvolvimento. Vai ler notas fiscais com um modelo que roda no próprio computador, conferir os campos em código e mandar só as duvidosas para uma pessoa.<br>
Python, Ollama, Qwen3-VL

## Além desses projetos

Pesquiso agentes de IA que gerenciam redes 5G, no SPLab com a IBM, e sou coautor de *An MCP-based Solution for Managing Slices in Private 5G Networks* (WGRS 2026). Antes disso, cofundei uma startup e criei apps web e mobile com TypeScript, React, Next.js, Java e Spring Boot.
