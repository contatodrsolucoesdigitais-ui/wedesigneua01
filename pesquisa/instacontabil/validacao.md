# InstaContábil — validação pela Escada de Evidência (início: 2026-12-12)

## Onde está hoje
| Portão | Status | Evidência |
|---|---|---|
| 0. Mercado | **Parcial (12/12/2026)** | Anúncios: 1 confirmado >60 dias, 2 limítrofes; volume de busca não medido. Ver Passo 2 |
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

## Passo 2 — Portão 0 (mercado) — coletado em 12/12/2026
Fonte: Biblioteca de Anúncios da Meta (Brasil, anúncios ativos), buscas "marketing para contadores" (~81 resultados)
e "marketing contábil" (~300; 38 lidos). [dado] Limite: a data é do **anúncio**, não do anunciante (pode anunciar há mais
tempo com outro criativo) e não vi preço em nenhum.

| Anunciante | Anúncio (início) | Dias no ar | O que vende (pelo texto) |
|---|---|---|---|
| Contador (página) | 15/09/2026 | **88** | "Quantas agências de marketing você já contratou pra sua contabilidade?" — marketing para contabilidade |
| Grupo Studio | 08/10 e 20/10 | 65 / 53 | "Advogados, contadores e empresários:" — oferta não verificada |
| Anderson Hernandes | 15/10 | 58 | "Depender quase só de indicação..." — captação para contabilidade |
| Meu Marketing Contábil | 31/10 | 42 | "Contador, não basta ter uma fachada bonita" — concorrente direto no nome |
| Grupo DPG / Marta Giove (mesmo texto, 7 anúncios) | 16/11 a 09/12 | 26–34 | "Análise de especialistas no nicho de contabilidade para o Marketing do seu escritório" |
| Contador Agora | 24/11 | 18 | "Seu próximo cliente pode estar pesquisando no Google" — captação |
| IA Facilita | 16/10 | 57 | IA para escritório (vizinho, não é conteúdo) |

[análise] **Há ≥6 anunciantes ativos vendendo marketing a contadores, mas só 1 confirmado há >60 dias.** Critério do
portão (≥3 há meses) **não confirmado**. Leitura: mercado ativo e recente (sinal de que há quem pague), sem prova
de longevidade. Concorrentes vendem "marketing/captação", não "posts diários prontos com notícia" — o
InstaContábil pode ter nicho próprio, mas isso é [hipótese].
- **Pendente:** abrir os 3 anúncios mais antigos (Contador, Grupo Studio, Anderson) para ver oferta, preço e página;
  Keyword Planner (não rodou: o Supermetrics pede o ID da conta Google Ads e a descoberta de contas não está
  disponível nesta sessão).
- Porter `facebook-public-data` só busca Páginas, não anúncios; a coleta foi pelo navegador do app.


### Busca de anúncios parecidos (12/12/2026, Biblioteca de Anúncios, Brasil, ativos)
Termos: "posts prontos contabilidade" (~700 resultados, 47 lidos), "instagram para contadores" (~300, 65 lidos). [dado]
- **Nenhum anúncio vendendo posts/notícias prontas com a marca do escritório.** O mais próximo é a HubStrom
  (27/11): app com a logo do escritório para o cliente recalcular guia (outro produto, mesmo público).
- Quem anuncia para contador: software (Olist, Emitte, Ottimizza, Makro, Ledware), cursos/pós em reforma tributária
  (BSSP, Ebpós, Fellipe Guerra), certificadoras, seguros e mentorias. [análise] Público muito disputado por anunciantes
  que vendem ferramenta e curso; ninguém no formato do InstaContábil.
- Leitura: sem concorrente direto em anúncio = nicho aberto **ou** categoria que não compensa anunciar. Só teste real separa. [hipótese]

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

## Ficha do portão 4 (teste de anúncio) — rascunho 2026-12-12
Teto de custo por cliente fechado: **R$ 150 a R$ 270** (definido pelo Douglas, = lucro que o cliente deixa) [dado do dono].
| Campo | Preenchimento |
|---|---|
| Hipótese | A mensagem que vende na prospecção (~1 venda em ≤30 abordagens) gera cliente no Meta a ≤ R$ 270 |
| Verba máxima | **R$ 270 no total** (= o teto). Gastou R$ 270 sem venda → parar |
| Ritmo | R$ 25/dia, até 7 dias ou até R$ 270 |
| Contas [estimativa] | Para CAC ≤ R$ 270 com 3% de conversa→venda: custo/conversa ≤ ~R$ 8. Para CAC ≤ R$ 150: ≤ ~R$ 4,50 |
| Métricas | custo/conversa · logo enviado · pediu preço · sinal · venda |
| Regra | 1 venda com gasto ≤ R$ 270 → repetir 7 dias. 0 venda e custo/conversa > R$ 8 → parar (canal/público). 0 venda mas custo ok e logos enviados → ajustar conversa/preço 1× |
| Pendente | número do WhatsApp, página com 3 planos (Modelo 1), mensagem que vendeu, checklist operacional |
