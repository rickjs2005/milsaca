# Convenção de migrations — Milsaca

> Regras de autoria e revisão: unicidade de timestamps e proteção de operações destrutivas.

As migrations vivem em `supabase/migrations/` e são aplicadas em ordem
**alfabética do nome do arquivo** pelo Supabase CLI. Por isso o prefixo de
14 dígitos (`YYYYMMDDHHMMSS`) define a ordem de execução.

## 1. Timestamp único

**Regra:** cada migration tem um prefixo de 14 chars **único**. Nunca
reusar uma data já usada.

### Por quê

Quando duas migrations têm o mesmo prefixo, a ordem entre elas passa a
depender do **sufixo** (o texto depois do `_`), não da intenção. Hoje
nenhum dos pares duplicados tem dependência cruzada, então não há bug —
mas é frágil: no dia em que uma depender da outra, quem decide a ordem é o
nome do arquivo, não o autor.

### Lint no CI

O job `validate` em `.github/workflows/ci.yml` roda:

```bash
ls supabase/migrations/*.sql | cut -c1-14 | sort | uniq -d
```

Se houver um prefixo duplicado **fora da allowlist**, o job **falha**
(`exit 1`).

### Allowlist de compatibilidade

Mantenha a lista de exceções legadas versionada nos checks do repositório. Não renomeie arquivos existentes sem revisar dependências e histórico de cada ambiente autorizado: renomear migrations aplicadas pode provocar reaplicação ou divergências. Novos prefixos devem ser únicos.

## 2. Idempotência

Toda migration deve poder rodar mais de uma vez sem erro:

- `create table if not exists`, `create index if not exists`
- `create or replace function/view`
- `drop ... if exists` antes de recriar policy/trigger
- `insert ... on conflict (...) do nothing` para seeds/settings
- `do $$ ... if not exists ... $$` para tipos enum

## 3. Destrutivos atrás de guarda

O Supabase **não tem `down` migrations**. Comandos destrutivos
(`delete from`, `drop column`, `truncate`, `drop table`) são
irreversíveis em produção. Convenção:

- **Evitar destrutivo em migration versionada.** Se for inevitável (ex.:
  limpar dados de teste), envolver numa **guarda** que só dispara fora de
  produção ou sob uma flag explícita. Exemplo:

  ```sql
  do $$
  begin
    if current_setting('app.allow_destructive', true) = 'on' then
      delete from public.cotacoes;  -- só com a flag ligada
    else
      raise notice 'destrutivo pulado (app.allow_destructive != on)';
    end if;
  end $$;
  ```

- Evite operações genéricas que removam dados sem filtros e validações explícitos. Use ambientes de teste descartáveis para testar mudanças destrutivas.
- Mudanças de coluna seguem **expand/contract** (ver abaixo): adicione o
  novo, migre os dados, só remova o antigo numa migration **posterior**,
  depois que nenhum cliente usa mais.

## 4. Expand / contract (versionamento de API)

O app **mobile publicado na loja** consome o banco direto (PostgREST) e
tem lag de atualização (App Store/Play). Renomear/remover coluna, FK ou
enum quebra o app já instalado. Por isso:

### Contrato estável via RPCs `v1_*`

Os fluxos mais acoplados do mobile passam por RPCs `v1_*` (SECURITY
DEFINER, shape de retorno estável), criadas em
`20260654000000_mobile_v1_rpcs.sql`:

- `v1_listar_propostas_produtor(p_only_pending)` — propostas dos leads do
  produtor logado.
- `v1_responder_proposta(p_proposta_id, p_resposta)` — aceita/rejeita
  (compare-and-set server-side).
- `v1_criar_oferta_produtor(...)` — cria lead origem=vitrine; monta
  `coffee_type` no banco.

`apps/mobile/src/lib/queries.ts` já usa essas RPCs (cast localizado, sem
mexer em `packages/types/src/database.ts`).

### Compatibilidade dos consumidores

Revise consultas diretas e chamadas versionadas antes de modificar o schema. Preserve as colunas, FKs e retornos esperados por clientes antigos até que a migração esteja concluída. Detalhes de compatibilidade e histórico específicos de ambientes reais devem ser tratados em documentação restrita.

### Regra de expand/contract para colunas

1. **Expand:** adicione a nova coluna/RPC, mantenha a antiga.
2. **Migre:** backfill + apps novos passam a usar o novo.
3. **Contract:** só remova o antigo numa migration posterior, quando
   nenhum cliente (incluindo versões antigas do app na loja) o usa mais.
