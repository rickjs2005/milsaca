# WhatsApp Cloud API — Registro de templates na Meta e ativação da mensageria (F0)

**Data:** 2026-07-02 · **Par de código:** migrations `20261470` (meta_template_name) e `20261480` (contrato_sufixo), worker `supabase/functions/send-dispatch/index.ts`

## Por que templates (HSM)

A Cloud API só aceita mensagem de texto livre (`type:"text"`) dentro da **janela de 24h** aberta por mensagem do usuário. Toda notificação iniciada pela plataforma (nudges, alertas, digests — o nosso caso) **exige template pré-aprovado pela Meta**; texto livre fora da janela retorna erro `131047` e o dispatch morre.

## Como o worker decide (contrato técnico)

- `notification_templates.meta_template_name` **preenchido** → envia `type:"template"` com parâmetros **posicionais na ordem do array `variables`** (`{{1}}` = `variables[0]`, `{{2}}` = `variables[1]`…).
- `meta_template_name` **NULL** → fallback `type:"text"` (só janela 24h).
- **A ordem de `variables` é contrato com o template registrado na Meta.** Não reordenar sem re-registrar o template lá.
- O **corpo no banco NÃO é enviado** no modo template — ele fica como documentação/fallback. O corpo que vale é o registrado na Meta. Eles podem divergir de propósito (ver ajustes abaixo).
- Sanitização de parâmetros (a Meta rejeita): quebras de linha/tabs viram `" | "`, 4+ espaços viram 3, e o valor é `trim()`ado. Parâmetro **vazio → falha permanente** (mesma regra do render de texto).
- Idioma: `WHATSAPP_TEMPLATE_LANG` (default `pt_BR`).

## Fonte da verdade antes de registrar

Valide a ordem dos parâmetros e os nomes dos templates conforme o contrato técnico e as migrations aplicadas em seu ambiente autorizado. Não reutilize registros de produção ou dados pessoais como exemplos.

## Os 18 templates

Convenção de nome: `milsaca_<kind>` (a migration `20261470` já seeda essa coluna). Categoria: a Meta pode reclassificar na revisão — aceite a reclassificação, não tente burlar.

| # | Nome Meta | Categoria | Parâmetros (ordem = `variables`) |
|---|---|---|---|
| 1 | `milsaca_lead_novo` | UTILITY | corretora_nome, produtor_nome, cidade, uf, sacas |
| 2 | `milsaca_lead_parado_3d` ⚠️ | UTILITY | corretora_nome, produtor_nome |
| 3 | `milsaca_entrega_atrasada` ⚠️ | UTILITY | corretora_nome, sequencia, contrato_code, produtor_nome, data_prevista |
| 4 | `milsaca_alvo_preco_atingido_whatsapp` ⚠️ | UTILITY | nome, produto, condicao, alvo, preco_atual, praca, corretora |
| 5 | `milsaca_alvo_dinamico_whatsapp` | UTILITY | nome, detalhe, produto, praca, corretora |
| 6 | `milsaca_repasse_criado` | UTILITY | produtor, valor, contrato, corretora |
| 7 | `milsaca_repasse_pago` | UTILITY | produtor, valor, contrato, corretora |
| 8 | `milsaca_notificacao` | UTILITY | mensagem |
| 9 | `milsaca_proposta_vencendo` | UTILITY | produtor_nome, corretora_nome, preco_saca, validade |
| 10 | `milsaca_pagamento_pendente` | UTILITY | corretora_nome, valor_liquido, produtor_nome, contrato_sufixo, data_prevista |
| 11 | `milsaca_resumo_cotacoes` | MARKETING* | nome, resumo |
| 12 | `milsaca_cotacao_movimento` | MARKETING* | nome, detalhe |
| 13 | `milsaca_proposta_recebida` | UTILITY | produtor_nome, corretora_nome, preco_saca |
| 14 | `milsaca_pagamento_confirmado` | UTILITY | produtor_nome, valor_liquido, contrato_sufixo |
| 15 | `milsaca_pos_entrega_avaliacao` | UTILITY/MKT* | produtor_nome, corretora_nome |
| 16 | `milsaca_digest_corretora` | MARKETING* | corretora_nome, resumo |
| 17 | `milsaca_reengajamento_produtor` | MARKETING | nome |
| 18 | `milsaca_onboarding_incompleto` | UTILITY/MKT* | nome |

\* Provável reclassificação pela Meta. Templates MARKETING custam mais por conversa e exigem opt-in — confirmar que esses nudges respeitam a preferência do usuário antes do go-live.

### Corpos para registrar (numerados)

Regras da Meta respeitadas aqui: corpo não pode ser só variável; **duas variáveis não podem ficar adjacentes** (`{{3}}{{4}}`); parâmetro não pode ter quebra de linha (o corpo pode). Onde o corpo do banco violaria isso, o corpo Meta abaixo foi **ajustado de propósito** (o worker trima os parâmetros, então `" (contrato X)"` vira `"(contrato X)"` e encaixa após espaço).

1. **milsaca_lead_novo**
   `Olá {{1}}, há um novo produtor interessado: {{2}} de {{3}}/{{4}}. Sacas: {{5}}. Responda dentro de 2h pra aumentar chance de fechamento.`
2. **milsaca_lead_parado_3d** ⚠️ conferir banco
   `Oi {{1}}, o lead com {{2}} está sem mensagem há 3 dias. Vale dar um toque ou marcar como perdido.`
3. **milsaca_entrega_atrasada** ⚠️ conferir banco
   `Oi {{1}}, a entrega #{{2}} do contrato {{3}} ({{4}}) era pra {{5}} mas ainda não foi confirmada. Vale conferir status.`
4. **milsaca_alvo_preco_atingido_whatsapp** ⚠️ conferir banco
   `Oi {{1}}, sua cotação alvo de {{2}} {{3}} R$ {{4}}/saca foi atingida agora. Preço atual: R$ {{5}}. Praça: {{6}}. Corretora: {{7}}.`
5. **milsaca_alvo_dinamico_whatsapp**
   `Oi {{1}}, {{2}} — {{3}} em {{4}}. Corretora: {{5}}. Veja no Milsaca.`
6. **milsaca_repasse_criado** *(ordem dos params ≠ ordem na frase; conferir com a coluna `variables`: produtor, valor, contrato, corretora)*
   `Olá {{1}}! 🌱☕` ⏎⏎ `A {{4}} registrou um repasse de R$ {{2}} a receber (contrato {{3}}). Você acompanha o status no app da Milsaca.` ⏎⏎ `Qualquer dúvida, é só chamar aqui.`
7. **milsaca_repasse_pago**
   `Olá {{1}}! 🌱☕` ⏎⏎ `Seu repasse de R$ {{2}} (contrato {{3}}) foi confirmado pela {{4}}.` ⏎⏎ `Qualquer dúvida, é só chamar aqui. — Milsaca`
8. **milsaca_notificacao** *(ajustado: corpo do banco é só a variável, a Meta rejeita)*
   `Milsaca: {{1}}` ⏎⏎ `Acompanhe os detalhes no app.`
9. **milsaca_proposta_vencendo**
   `Oi {{1}}, a {{2}} te ofereceu R$ {{3}}/saca e a proposta vence em {{4}}. Abra o app do Milsaca e responda antes de vencer.`
10. **milsaca_pagamento_pendente** *(ajustado: `{{3}}{{4}}` adjacentes viram `{{3}} {{4}}`; o trim do worker fecha o espaçamento)*
    `Oi {{1}}, o pagamento de R$ {{2}} pro produtor {{3}} {{4}} estava previsto pra {{5}} e segue pendente. Vale acertar/registrar.`
11. **milsaca_resumo_cotacoes** *(o `resumo` chega multilinha e o worker converte pra `" | "`)*
    `Bom dia, {{1}}! Café hoje: {{2}}` ⏎⏎ `Acompanhe tudo no Milsaca.`
12. **milsaca_cotacao_movimento**
    `Atenção, {{1}}! Movimento forte no café: {{2}}. Veja no Milsaca.`
13. **milsaca_proposta_recebida**
    `Oi {{1}}, a {{2}} te enviou uma proposta de R$ {{3}}/saca. Abra o Milsaca pra responder.`
14. **milsaca_pagamento_confirmado** *(ajustado: espaço antes de `{{3}}`; migration `20261480` garante que o sufixo nunca é vazio)*
    `Oi {{1}}, seu pagamento de R$ {{2}} {{3}} foi confirmado pela corretora. ✅`
15. **milsaca_pos_entrega_avaliacao**
    `Oi {{1}}, sua entrega com a {{2}} foi concluída! Que tal avaliar a corretora no Milsaca? Leva 1 minuto. ⭐`
16. **milsaca_digest_corretora** *(ajustado: corpo do banco termina na variável; fechamos a frase)*
    `Bom dia, {{1}}! Seu dia no Milsaca: {{2}}. Bom trabalho! ☕`
17. **milsaca_reengajamento_produtor**
    `Oi {{1}}, faz um tempo que você não dá uma olhada no Milsaca. As cotações do café mudaram — vale conferir os preços e suas negociações. ☕`
18. **milsaca_onboarding_incompleto**
    `Oi {{1}}, vi que você começou seu cadastro no Milsaca mas ainda falta um passo pra começar a vender seu café. Leva 2 minutos — qualquer dúvida, é só chamar!`

### Adicionados na F5 (migration `20261530`) — registrar junto

19. **milsaca_documento_vencendo** (UTILITY) — vars: nome, titulo, categoria, quando
    `Oi {{1}}, atenção: o documento {{2}} ({{3}}) vence {{4}}. Atualize no Milsaca pra não travar contratos e dossiês.`
20. **milsaca_eudr_incompleto** (UTILITY) — vars: corretora_nome, lote_codigo, pendencias
    `Oi {{1}}, o lote {{2}} está em negociação mas o dossiê EUDR tem pendências: {{3}}. Resolva no painel pra não travar a venda pra exportação.`

Amostras para validação devem usar dados sintéticos, sem nomes, identificadores ou contatos reais.

## Configuração e testes

A criação de contas, registro e aprovação de templates, credenciais, ativação de envios e rollout devem ser conduzidos por mantenedores autorizados, em conformidade com as regras do provedor, privacidade e consentimento. Use destinos de teste exclusivamente sob sua autorização. Não exponha tokens, números de contas ou detalhes de infraestrutura nas issues e PRs.
