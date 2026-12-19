<div align="center">

<img src="assets/project-bit.svg" width="100%" alt="Bit: comunidade no WhatsApp com PWA de jogos. 1 milhão de lançamentos na economia, 324 mil itens colecionados, mais de mil usuários ativos, 367 comandos, 49 grupos, 6 mil commits." />

</div>

# Bit · estudo de caso

O Bit é uma comunidade que vive em grupos de WhatsApp e continua num site. Começou em 2022 como bot, ganhou o site (um PWA) em 2024 e hoje também atende no Discord. Os membros colecionam cards e itens, cumprem missões, entram em raids, disputam leilões e jogam dezenas de minigames. A moeda, o inventário e a reputação são os mesmos no grupo e no site.

Eu criei e opero o Bit sozinho. Este repositório conta como ele é construído. O código é privado; aqui ficam a arquitetura, as decisões e os números.

## Em números

| | |
|---|---|
| **1 milhão** | lançamentos na economia virtual |
| **324 mil** | itens colecionados |
| **+1 mil** | usuários ativos |
| **367** | comandos no ar |
| **49** | grupos de WhatsApp |
| **4.288** | sugestões da comunidade (desde junho de 2025) |
| **6 mil** | commits nos quatro serviços |
| **4,3 mil** | arquivos de teste |

## Arquitetura

<img src="assets/bit-3d.svg" width="100%" alt="Arquitetura do Bit em 3D: WhatsApp e Discord entram pelo gateway, que entrega cada mensagem direto à API NestJS. A API usa MongoDB, pede imagens ao serviço de media, atualiza o PWA ao vivo e manda as respostas de volta ao gateway por filas do RabbitMQ." />

Uma mensagem no grupo atravessa quatro serviços:

| Serviço | O que faz | Pilha |
|---|---|---|
| **gateway** | Mantém as sessões do WhatsApp e do Discord, entrega cada mensagem à API e executa o que a API manda de volta pelo RabbitMQ | NestJS, Baileys, RabbitMQ |
| **API** | Domínio, economia, jogos e os 367 comandos do bot; atende o site por REST e WebSocket | NestJS 12, MongoDB |
| **media** | Gera as imagens que o bot manda (cards, rankings, perfis) | NestJS, node-canvas |
| **PWA** | O site: jogos, coleção, loja, leilões, raids e perfil | Angular 22 zoneless, Ionic |

Os dados ficam em três bancos MongoDB: o principal, um de runtime e um só para sessões de jogo.

Para operar, uso um agente com mais de 150 ferramentas sobre a API (MCP), com permissão por papel: ler o estado de produção, mexer em sugestões, publicar changelog, criar eventos. O mesmo agente atende por voz numa skill pessoal da Alexa.

## Engenharia

O que mais cuido no Bit não aparece para o membro:

- **Arquitetura.** Camadas que só importam para baixo, com uma catraca que barra qualquer import novo na direção errada. Os quatro repositórios estão com zero ciclo de import, e outra catraca impede que volte a ter.
- **Resiliência.** Filas duráveis no RabbitMQ, fila de mensagens mortas com reprocessamento e trava durável nos prêmios, para que um clique duplo ou uma queda no meio não pague duas vezes. A economia tem um livro-razão imutável: cada lançamento guarda o valor, o motivo e a origem, e nenhum é apagado.
- **Observabilidade.** Os quatro serviços mandam telemetria para o Application Insights. Todo log de aviso ou erro diz o que falhou, onde (comando, grupo, usuário pseudonimizado) e por quê, sem precisar abrir o código.
- **CI/CD.** Deploy automatizado, sempre o backend antes do site. Os testes que rodam numa mudança são calculados pelo grafo de dependências, inclusive entre repositórios.
- **Performance.** Listagens paginadas no servidor, jogos desenhados em canvas e um PWA sem Zone.js.
- **UX.** Mobile-first de verdade: nenhuma tela é dada como pronta antes de ser conferida no navegador a 390 px. Os componentes vêm de um design system próprio.
- **Segurança e privacidade.** Login com JWT e refresh token, papéis checados no servidor, dados pessoais pseudonimizados e exclusão de conta que respeita o que precisa ficar (rankings e o razão da economia).

## Feito com a comunidade

<img src="assets/bit-sugestoes.svg" width="100%" alt="Sugestões do Bit: a comunidade sugere pelo grupo ou pelo site, a IA avalia e acha duplicatas, as viáveis são priorizadas, o workflow de agentes entrega e o autor é avisado." />

Quem decide boa parte do que entra no Bit são os membros. Uma sugestão pode vir do grupo ou do site, com texto e print. A IA lê, acha duplicatas e avalia a viabilidade; as viáveis entram numa fila por impacto; a entrega sai no changelog e o autor é avisado. Desde junho de 2025 foram 4.288 sugestões: 1.330 viraram correção e 740 viraram novidade.

## Como o Bit evolui hoje

O bot e o site nasceram escritos à mão. Com o projeto grande, montei um workflow de agentes sobre o Claude Code para continuar evoluindo sozinho com qualidade: um `AGENTS.md` como fonte única de regras, hooks que transformam erro recorrente em bloqueio de máquina, skills por domínio e subagentes que implementam, revisam e conferem a tela. Nenhuma entrega é dada como pronta sem a saída do teste ou a prova no navegador.

## Linha do tempo

| Ano | |
|---|---|
| **2022** | Nasce o bot, em grupos de WhatsApp |
| **2024** | Nasce o site (PWA), com a mesma economia do bot |
| **2025** | Sugestões da comunidade passam a ser avaliadas e priorizadas com IA |
| **2026** | Chega ao Discord; o Bit passa a evoluir e ser operado com agentes de IA |

## Por que o código é privado

O Bit é um produto vivo, com comunidade e economia própria. O código fica fechado; a arquitetura e as decisões ficam aqui.

---

<div align="center">

Diego Mello · [diegomello.me](https://diegomello.me) · [LinkedIn](https://www.linkedin.com/in/diegofemello/) · [GitHub](https://github.com/diegofemello)

</div>
