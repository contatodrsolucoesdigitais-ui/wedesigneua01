# Metodologia de validação de ofertas — DR Agency (proposta, 2026-12-12)

## 1. Diagnóstico desta conversa (out–dez/2026)

### O que funcionou
- Skills criadas (`analise-de-oferta`, `simulador-de-oferta`) e registro de resultados reais (`references/resultados-reais.md`).
- Leitura de dados reais via Porter (La Vera, DR, Torres) → diagnósticos concretos.
- Honestidade sobre simulação ≠ prova.

### O que falhou (processo)
| Falha | Exemplo | Consequência |
|---|---|---|
| Troca de oferta sem critério de parada | Site R$ 497 → Estrutura → Planos R$ 397 → InstaContábil | Nenhuma oferta testada até o fim |
| Recomendação com "lógica de venda", sem evidência | Anúncio do InstaContábil | Plano bonito, base fraca |
| Teste sem meta e sem regra de decisão escritas antes | R$ 50 por lado no A×B | Amostra pequena demais para decidir |
| Funil medido só até "conversa" | Torres: Meta 17 × dona 4 | Não se sabe custo por cliente |
| Problema operacional confundido com oferta | Limite de gasto, data de término, conta bloqueada, link do WhatsApp sem número | Oferta "falhou" sem nem rodar |
| Vendas reais não investigadas | Psicóloga R$ 600, InstaContábil R$ 900 | Não sabemos o argumento que fechou |
| Simulação usada cedo demais e com peso alto | MiroFish / personas | Falsa confiança |
| Concorrência olhada de forma solta | Daco (anúncio com 23 h) | Sem prova de mercado |

## 2. Metodologia proposta: "Escada de Evidência" (5 portões)

Hierarquia de evidência: **pagamento > comportamento (pediu preço, mandou logo, marcou call) > declaração ("gostei") > simulação > opinião.**
Nenhuma oferta sobe de portão sem passar pelo anterior. Meta e regra de decisão são escritas **antes** do teste.

| Portão | Pergunta | Teste mais barato | Passa se [ajustar por nicho] | Base |
|---|---|---|---|---|
| **0. Mercado** | Alguém já paga por isso? | Biblioteca de Anúncios (anúncios >60 dias), volume de busca (Keyword Planner), preços de concorrentes | ≥3 concorrentes anunciando há meses ou busca relevante | Prova de mercado / Ad Library |
| **1. Problema** | A dor existe e é prioridade? | 5–10 conversas no estilo *The Mom Test* (passado, não opinião) | ≥5 de 10 contam o problema sem você sugerir | Mom Test (Fitzpatrick) / JTBD |
| **2. Mensagem** | Esse ângulo faz o cliente responder? | 30 abordagens 1 a 1 com a mesma mensagem | ≥15% respondem · ≥5% pedem preço | Seus dados: vendas vieram da prospecção |
| **3. Oferta e preço** | Pagam este preço por este pacote? | Proposta real com preço e sinal | ≥1–2 pagamentos (ou sinal) | Hormozi (equação de valor), Van Westendorp |
| **4. Canal** | O anúncio repete o que a prospecção provou? | Anúncio com o argumento vencedor, verba fixa, 7 dias | Custo por **cliente** < margem da 1ª venda | Seus dados de Meta |
| **5. Escala** | Dá para repetir com lucro? | Aumentar verba 20–30% / novos criativos | Custo por cliente estável | Princípios V4 (controle × teste) |

**Construção da oferta** (entre portões 1 e 3): Hormozi (sonho × probabilidade ÷ tempo × esforço), Schwartz (consciência/sofisticação), escada de valor (entrada → principal → recorrência), objeções mapeadas a partir das conversas reais.

**Simulação** (personas/MiroFish): opcional, só para preparar o portão 1–2 (roteiro, objeções prováveis). Nunca substitui portão.

## 3. Rituais obrigatórios
1. **Ficha de teste antes de gastar:** hipótese · portão · métrica · meta · regra "se X → Y" · verba e prazo máximos.
2. **Checklist operacional antes de julgar:** link/número do WhatsApp, pagamento/limite de gasto, data de término, conta liberada, anúncio aprovado, rastreio do funil.
3. **Funil completo por campanha:** conversa → qualificada → preço enviado → sinal → venda (etiquetas no WhatsApp Business + planilha).
4. **Win/loss em toda venda e perda:** o que a pessoa disse, por que comprou ou não, objeção, concorrente.
5. **Registro em `resultados-reais.md`** ao fim de cada teste.
6. **Regra anti-dispersão:** no máximo 1 oferta própria em teste por vez; só troca ao bater a regra de parada.

## 4. O que falta (ferramentas)
| Lacuna | Solução |
|---|---|
| Skills separadas, sem fluxo único | Skill orquestradora `validador-de-oferta` (portões + ficha + registro) chamando análise e simulador |
| Voz do cliente / entrevistas | Skill de entrevistas (Mom Test) e win/loss — ou plugin Founder OS (customer-interviews, validate-idea, pricing-strategy, pivot-decision) |
| Prova de mercado automática | Porter `facebook-public-data` (anúncios públicos de concorrentes) e Supermetrics Keyword Planner (volume de busca) |
| Medir funil até a venda | Planilha/rastreador de leads por campanha (etiquetas WhatsApp Business) — pode virar artifact com banco de dados |
| Checagem ética de preço/urgência (CDC) | Plugin Marketing Psychology Kit (price-framing, dark-pattern-check) |
| Análise de concorrência estruturada | Plugin Competitive Skills (win/loss, pricing review) ou Marketing (competitive-brief) |
