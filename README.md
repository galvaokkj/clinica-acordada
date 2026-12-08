# Clínica Acordada

**SaaS por assinatura para clínicas de estética e salões.** Um atendente automático responde o WhatsApp da clínica,
mostra preços, marca o horário direto na agenda e lembra o cliente um dia antes — enquanto a equipe continua
atendendo. Tudo acompanhado por uma assistente de IA, a **Aurora**, que resume o mês e responde sobre agenda e
clientes em linguagem natural.

> **Produto comercial, em produção. Código-fonte fechado.** Este repositório é uma **vitrine** do projeto
> (o que é, como funciona e as telas). Demonstração ao vivo sob consulta.
> © José Fabiano Ribeiro Galvão — Todos os direitos reservados.

<p align="center">
  <img src="docs/landing-hero.png" alt="Clínica Acordada — página inicial" width="800">
</p>

## O problema

Clínica pequena perde cliente por não responder o WhatsApp na hora, erra horário em conversa solta e toma falta
porque ninguém confirma. Contratar recepcionista full-time nem sempre cabe no caixa.

## Como funciona

1. **O atendente responde sozinho no WhatsApp** — na hora, no número oficial da própria clínica. Mostra serviços e
   preços, entende o que o cliente quer e **marca o horário na agenda**. Quando não sabe responder, não inventa: a
   pergunta vai para a equipe, que responde e pode **salvar como resposta pronta** — da próxima vez o atendente já
   responde sozinho.
2. **A agenda é o coração** — horários livres, bloqueios, link de agendamento para mandar ao cliente, controle de
   presença e faltas.
3. **Lembretes automáticos** reduzem faltas: o cliente confirma pelo próprio WhatsApp.
4. **Aurora, a assistente de IA**, responde em linguagem natural: "resumo do mês", "quem vem amanhã de manhã",
   "clientes sumidos" — e devolve números prontos.
5. **Relatório** mostra faturamento, ticket médio, de onde vieram os agendamentos e quanto de falta foi evitado.

## Telas

| Mensagens do dia | Atendimento (com aprendizado) |
|---|---|
| ![Mensagens do dia](docs/mensagens.jpg) | ![Atendimento](docs/atendimento.jpg) |

| Relatório do mês | Aurora (assistente de IA) |
|---|---|
| ![Relatório](docs/relatorio.jpg) | ![Aurora](docs/aurora.jpg) |

![Agenda](docs/agenda.jpg)

## Destaques técnicos

- **Multi-tenant por assinatura**: cada clínica tem seus dados, seu número de WhatsApp e seu painel isolados.
- **Modular**: a clínica liga e desliga recursos (caixa, presença em redes, etc.) conforme o plano.
- **IA aplicada**: atendente de WhatsApp e assistente Aurora construídos sobre modelos de linguagem (LLM),
  conectados aos dados reais da agenda e do mês, com transcrição dos áudios recebidos.
- **Integrações**: WhatsApp Cloud API (número oficial), pagamento da assinatura e avaliações de Instagram/Google.
- **PWA**: instala como app no celular, com notificações e funcionamento offline-first no painel.
- **Segurança**: autenticação com verificação em duas etapas, isolamento por clínica, proteção CSRF e rotinas via
  cron com chave.

## Tecnologias

PHP · MySQL · JavaScript · **Python** (serviços de IA/áudio) · WhatsApp Cloud API · LLM via API · PWA · Service Worker

---

Desenvolvido por **José Fabiano Ribeiro Galvão**, estudante de Análise e Desenvolvimento de Sistemas.
[LinkedIn](https://www.linkedin.com/in/josefabianogalvao) · [GitHub](https://github.com/galvaokkj)
