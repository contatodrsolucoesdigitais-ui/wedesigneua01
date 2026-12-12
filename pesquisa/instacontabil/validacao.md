# InstaContábil — validação pela Escada de Evidência (início: 2026-12-12)

## Onde está hoje
| Portão | Status | Evidência |
|---|---|---|
| 0. Mercado | **Não testado** | Falta: concorrentes (Ad Library/Porter) e volume de busca (Keyword Planner) |
| 1. Problema | Não testado | Nenhuma entrevista Mom Test com contador |
| 2. Mensagem | Parcial | 1 venda por prospecção fria [dado], mas **a mensagem que vendeu não está registrada** |
| 3. Oferta e preço | 1 pagamento [dado] | R$ 900 / 3 meses (R$ 300/mês). Motivo da compra desconhecido |
| 4. Canal | Plano existe (`plano-trafego.md`), **bloqueado** | Portões 0 e 2 não passaram; página com 6 falhas |

**Portão atual: 0** (evidência de mercado ausente). A venda de R$ 900 é um bom sinal [dado], mas é n=1.

## Passo 1 — Win/loss da venda de R$ 900 (responder primeiro)
Ver `.claude/skills/validador-de-oferta/references/win-loss.md`. Perguntas ao Douglas:
1. Qual foi **exatamente** a 1ª mensagem que você mandou (colar)? Em que dia e por qual canal (WhatsApp, Instagram, e-mail)?
2. O contador já postava em redes? Quem fazia? O que ele disse sobre isso?
3. Você mostrou uma amostra/arte antes de falar preço? Em que momento falou R$ 300/mês?
4. O que ele disse que o fez fechar? Houve objeção (preço, contrato de 3 meses, "e se eu não gostar")?
5. Ele usava ou considerou outro fornecedor? Pagou como (Pix, sinal, tudo)? Em quantos dias?

## Passo 2 — Portão 0 (mercado)
- Concorrentes que vendem conteúdo/marketing para contadores: Porter `facebook-public-data` ou Biblioteca de
  Anúncios (Chrome). Registrar: nome, oferta, preço, há quantos dias anuncia, link.
- Demanda: Keyword Planner (Supermetrics) — "marketing contábil", "posts para contador", "marketing para
  escritório de contabilidade", "social media para contabilidade", "conteúdo para contadores".
- Passa se ≥3 concorrentes anunciam há >60 dias **ou** há busca relevante.
- Pré-requisito: conectores Porter e Supermetrics autorizados nesta sessão (não verificado ainda).

## Passo 3 — Corrigir a página (antes de qualquer tráfego)
| # | Problema | Correção |
|---|---|---|
| 1 | WhatsApp sem número (`wa.me/?text=`) | `wa.me/55DDDNUMERO?text=...` (Douglas informa o número) |
| 2 | Sem preço | "a partir de R$ 300/mês" (contrato de 3 meses) — só se o preço se confirmar no win/loss |
| 3 | Data fixa "11 de novembro" | Data dinâmica do dia ou remover |
| 4 | Sem empresa | DR Agency, contato; CNPJ se houver |
| 5 | Sem prova | Depoimento/print do 1º cliente **com autorização**; sem isso, nada inventado |
| 6 | Sem condições | Contrato de 3 meses, cancelamento, preço do adicional (publicação automática) |
O código da página não está neste repositório: preciso do projeto/arquivo (Cloudflare Workers) para editar.

## Passo 4 — Ficha de teste do portão 2 (rascunho — mensagem pendente do win/loss)
| Campo | Preenchimento |
|---|---|
| Hipótese | Se eu abordar 30 escritórios de contabilidade com a mesma mensagem que vendeu, ≥15% respondem e ≥5% pedem preço |
| Portão | 2 |
| Métrica | Respostas · pedidos de preço · logos enviados · vendas/sinal |
| Meta | ≥15% respondem (5 de 30) · ≥5% pedem preço (2 de 30) [estimativa do método] |
| Amostra | 30 abordagens 1 a 1, mesma mensagem, em até 7 dias |
| Verba · prazo | R$ 0 · 7 dias |
| Regra | ≥meta → portão 3 (proposta com preço e sinal). 50–100% → ajustar 1 variável e repetir 1×. <50% → parar e voltar ao portão 1 (entrevistas) |
| Mensagem | **pendente** (texto que vendeu, do win/loss) |
| Checklist operacional | pendente (número do WhatsApp, página corrigida) |

## Só depois, se passar: anúncio
`plano-trafego.md` fica congelado até: portão 0 ok + portão 2 ok + página corrigida + checklist liberado.
Anúncio sempre criado **pausado**; ativação só com "sim" do Douglas.
